# Versioning and Stability

## Before v4.0

The 3.x line is stabilization work toward v4.0. Minor releases may still
adjust public APIs, so pin an exact tag in production. Features under
evaluation can appear on `dev` and change between tags.

## From v4.0

v4.0 starts the API stability guarantee:

* Existing public API is not changed: public symbols, signatures, documented
  behavior and public struct layouts stay as they are.
* New features keep being added as new API in any minor release (patch
  releases stay hotfix-only). A new API marked experimental is outside the
  guarantee until it is promoted.
* When an existing API needs different behavior, a new API is added next to
  it and the existing one stays as it is.

The v4.0 cycle focuses on correctness, soak testing, documentation and the
remaining promotion decisions; expansion continues in v4.1, starting with
WebTransport. The open items before the v4.0 cut are listed in the
[ROADMAP](https://github.com/c4punks/CWIST/blob/dev/ROADMAP.md) under
"CWIST v4.0 Readiness".

## Experimental features

| Feature | Status |
|---|---|
| WebTransport (server and client) | experimental until v4.1 |
| WASM component pipeline (WASI 0.3) | experimental; v4.0 decision pending |
| Rust and Zig bindings | 0.x crate/package versions, outside the C API guarantee |
| Full GC and malloc interception | supported opt-in (default off) |
| GraphQL subscriptions, durable job queue, Redis reply tree, NATS connection borrow | supported since v3.8 |

## Version numbers

* `vX.Y`: a feature release with one coherent theme, cut when the theme is
  complete rather than on a calendar.
* `vX.Y.Z`: hotfixes only.
* Major versions are rare generational milestones.

Starting with v4.0, releases also get codenames; see
[Release Codenames](Release-Codenames).

## Conformance gates

Every push runs the test suite under ASan and UBSan with `-Werror`, an h2spec
HTTP/2 conformance diff against a pinned baseline, interop tests, HTTPS
performance gates and the raw-allocator gate. Regressions fail the build.
