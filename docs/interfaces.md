# Lakeshore Interfaces

This document defines the architectural boundaries for `@dashkite/lakeshore`, a mock resource provider integrating URL-template request handlers and local `@dashkite/storage` persistence into the `@dashkite/belmont` reactive resource model.
For complete method signatures, response conventions, and examples, read [Reference](reference.md) and the package [README](../README.md).

## Public Interface

The public interface exposes the `Lakeshore` provider class as the default export of `@dashkite/lakeshore` (`src/index.coffee`), together with the custom route-handler extension protocol registered via `Lakeshore.register`.
Callers at this boundary are untrusted.
Public entry points MUST validate preconditions upon invocation and fail fast on contract violations.
Because external callers register custom mock handler functions (`get`, `put`, `post`, `delete`), values returned by custom route handlers are untrusted external outputs and MUST be validated by a contract-enforcing proxy at the caller boundary (allowing the built-in `Lakeshore.defaults` handlers to rely on verified inputs without duplicating response checks).

- **[`Lakeshore`](reference.md#lakeshore)** (default export, extending `@dashkite/belmont/provider`): Reactive Belmont resource provider routing resource URLs to registered mock handlers or `@dashkite/storage`-backed defaults:
  - [`Lakeshore.register`](reference.md#register): Static configuration entry point registering a `{ get, put, post, delete }` handler map against a URL `template` in the provider's `@dashkite/url-router` table.
  - [`Lakeshore.defaults`](reference.md#defaults): Built-in fallback handler map (`get`, `put`, `delete`) backed by `@dashkite/storage` when no registered URL template matches the requested `@url`.
  - [`match`](reference.md#match): Memoized instance getter resolving `@url` against registered URL templates into `{ bindings, methods }` or falling back to `{ methods: Lakeshore.defaults }`.
  - [`methods`](reference.md#methods): Instance getter returning the resolved `{ get, put, post, delete }` handler table for the active resource.
  - [`bindings`](reference.md#bindings): Instance getter returning the extracted URL-template parameter bindings for the active resource.
  - [`get`](reference.md#get): Asynchronous Belmont provider action invoking `methods.get({ url, bindings })` and publishing `"value"` on `"ok"` responses (or normalized response status and `"failure"` events, or `"method-not-allowed"` when `get` is undefined).
  - [`put`](reference.md#put): Asynchronous Belmont provider action invoking `methods.put({ url, bindings }, value)` and publishing `"value"` on `"ok"`, `"created"` on new resource creation, or normalized failure and `"method-not-allowed"` events.
  - [`post`](reference.md#post): Asynchronous Belmont provider action invoking `methods.post({ url, bindings }, value)` and publishing `"value"` on `"ok"` or `"no content"`, `"created"` (with optional `locator`) on `"created"`, or normalized failure and `"method-not-allowed"` events.
  - [`delete`](reference.md#delete): Asynchronous Belmont provider action invoking `methods.delete({ url, bindings })` and publishing `"deleted"` on `"ok"` responses or normalized failure and `"method-not-allowed"` events.
- **Custom Mock Handler Extension Protocol** (registered via [`Lakeshore.register`](reference.md#register)):
  - External route handlers receive `{ url, bindings }` (and `value` for `put` and `post`) and return a response descriptor `{ description, content, locator }` (synchronously or via a `Promise`) that drives Belmont resource and response event publication.

## Boundary Evolution

Boundaries remain fluid during active development.
Developers and agents MAY refine public exports, extension protocols, or internal helper modules provided they update the Contract Triad in lockstep:

1. **Update Code**: Enforce strict boundary precondition and protocol-return validation at public boundaries, and avoid duplicate defensive checks across trusted internal modules.
2. **Update Tests**: Add or update boundary precondition rejection tests, protocol-return checks, and postcondition assertions in the corresponding test module while keeping `test/index.coffee` as a concise coordinator.
3. **Update Documentation**: Update both `docs/interfaces.md` and `docs/reference.md` to keep documented contracts aligned with code and tests.
