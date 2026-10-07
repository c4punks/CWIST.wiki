# Platform Support

| Platform | Event backend | Notes |
|---|---|---|
| Linux | io_uring (raw syscalls), epoll fallback | Primary target. Hardened build flags (stack protector, `_FORTIFY_SOURCE=2`, full RELRO, PIE). HTTPS handshake shepherds, TLS idle parking, `TCP_CORK` option and UDP GSO are Linux-only. |
| macOS | kqueue | Tested in CI (kqueue tests and benchmarks). HTTPS handshakes use the blocking pool path. |
| FreeBSD | kqueue | Builds with the BSD path (`CWIST_OS_BSD`). |
| WebAssembly (browser) | none (in-memory dispatch) | Emscripten build of the router, middleware, rendering and SQLite; see [WASM Browser Builds](WASM-Browser-Builds). |
| WASI 0.2 (`wasm32-wasip2`) | `wasi:sockets` | Socket server runtime without fork, signals or rlimits; see [WASI](WASI). |
| WASI 0.3 / component model | | Experimental; see [WASM Component Model](WASM-Component-Model). |

Toolchains: a C17 compiler (GCC or Clang) and a C++ compiler for BoringSSL.
TinyCC can compile code that uses the headers, but the scoped-cleanup macros
(`CWIST_DEFER_FREE`) do nothing there.

HTTP/3 and the native client use non-blocking UDP sockets on every platform.
ECN metadata is used only where the socket options exist, so a missing
optional API never blocks an HTTP/3 build.

## Feature availability by platform

| Feature | Linux | macOS/BSD | WASM / WASI |
|---|---|---|---|
| HTTP/1.1, HTTP/2 | yes | yes | in-memory dispatch; WASI 0.2 also serves sockets |
| HTTPS | yes | yes | no |
| HTTP/3, WebTransport | yes | yes | no (`cwist_app_use_http3()` returns `-1`) |
| Static directories | yes | yes | no (use content-hashed assets) |
| Worker processes (`CWIST_WORKERS`) | yes | yes | no |
| Signals for shutdown | yes | yes | no (`cwist_shutdown_request()` works) |
| Full GC | yes | yes | yes (no page protection) |
