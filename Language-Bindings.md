# Language Bindings

Rust and Zig bindings live in the repository under
[`bindings/`](https://github.com/c4punks/CWIST/tree/dev/bindings). Both link
an installed `libcwist` through `cwist.pc` and translate only the canonical
headers. They are versioned separately from the C library (0.x) and are not
covered by the C API stability guarantee.

Both rely on the same C extension points: route and middleware contexts
(`cwist_app_*_ex`, `cwist_app_use_ex`), `_extern` versions of `static inline`
helpers, in-memory dispatch, and `cwist_app_listen_ex()` with one worker so
that every handler thread has been joined when `listen` returns.

## Rust

Crates: `cwist-sys` (bindgen output) and `cwist` (safe wrapper), both
published on crates.io as 0.1.0.

```rust
let mut app = cwist::App::new()?;
app.get("/users/:id", |req, res| {
    let id = req.param("id").unwrap_or("?");
    let _ = res.set_body(format!("user {id}"));
})?;
app.get("/stop", |_, res| {
    cwist::shutdown();
    let _ = res.set_body("bye");
})?;
app.listen(8080)?;   // blocks until cwist::shutdown() or SIGTERM/SIGINT
```

* Handlers and middleware are `Send + Sync + 'static` closures. CWIST drops
  each exactly once (app drop, route replacement or failed registration).
* A panic in a handler is caught at the C boundary and answered with `500`
  (not with `panic = "abort"`).
* `App::listen` serves in the calling process (one worker, reactor mode,
  `CWIST_WORKERS` ignored); one server per process
  (`Error::AlreadyListening`).
* Middleware: `App::use_middleware` (closure middleware) and
  `App::use_builtin_middleware` (`cwist::middleware` factories).
* Deferred responses: `AsyncResponse` with `respond_with(OwnedResponse)`.
* Rust allocations stay outside `cwist_alloc`; full GC and
  `CWIST_INTERCEPT_MALLOC` do not apply to Rust code.

Building: install CWIST, then
`PKG_CONFIG_PATH=$PREFIX/lib/pkgconfig cargo test --manifest-path bindings/rust/Cargo.toml`.
bindgen needs libclang. Example:
[`example/rust-hello`](https://github.com/c4punks/CWIST/tree/dev/example/rust-hello).
Details: [`bindings/rust/README.md`](https://github.com/c4punks/CWIST/blob/dev/bindings/rust/README.md).

## Zig

Pinned to Zig 0.17.0 (`minimum_zig_version`; CI uses that exact release).

```zig
const cwist = @import("cwist");

fn hello(_: void, _: cwist.Request, res: cwist.Response) void {
    res.setBody("hello from Zig") catch {};
}

pub fn main() !void {
    var app = try cwist.App.init();
    defer app.deinit();
    try app.get("/", {}, hello);
    try app.listen(8080);
}
```

* `App` with `get`, `post`, `put`, `delete`, `patch`; contexts are pointers
  or `{}` and are borrowed until `deinit`.
* Custom middleware (`useMiddleware`, `fn (Context, Request, Response, *Next) void`)
  and built-ins (`useBuiltinMiddleware` with `cwist.middleware.cors()`,
  `requestId`, `accessLog`, `rateLimitIp`, `metrics`, `jwtAuth`, `compress`).
* `OwnedResponse` and deferred responses (`AsyncResponse.defer`, `respond`,
  `respondWith`, `abort`, `setTimeout`); deferring is refused during
  in-memory dispatch.
* `dispatch` (in-memory), `listen`, `shutdown`.
* Not wrapped yet: TLS configuration and WebSocket; the raw C API is
  available as `cwist.c`.

Building: install CWIST, then `cd bindings/zig && zig build test` with
`PKG_CONFIG_PATH` set. On native Linux the build links the system libstdc++
and libgcc_s for BoringSSL's C++ objects. Example:
[`example/zig-hello`](https://github.com/c4punks/CWIST/tree/dev/example/zig-hello).
Details: [`bindings/zig/README.md`](https://github.com/c4punks/CWIST/blob/dev/bindings/zig/README.md).

If `zig build` fails in translate-c with `atomic_int` errors, check for a
stale libttak `stdatomic.h` in `/usr/local/include`; clang's `stdatomic.h`
reaches it through `include_next`.

## Other languages

Any language with a C FFI can use the same entry points. The `_ex` routing and
middleware functions exist for this purpose (a closure plus its destructor),
and `tests/abi_layout.h` pins the struct layouts that bindings mirror.
