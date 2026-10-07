# Examples and Tutorials

## Tutorial modules

[`tutorials/`](https://github.com/c4punks/CWIST/tree/dev/tutorials) holds 30
self-contained modules. Each has a runnable `main.c`, a `CMakeLists.txt` and a
README; later modules assume the earlier ones.

```sh
cd tutorials/01-hello-world
mkdir build && cd build
cmake .. && make
./tut01
```

| # | Module | Topic | Wiki page |
|---|---|---|---|
| 01 | [hello-world](https://github.com/c4punks/CWIST/tree/dev/tutorials/01-hello-world) | minimal server, GET routes | [Quick Start](Quick-Start) |
| 02 | [routing-params](https://github.com/c4punks/CWIST/tree/dev/tutorials/02-routing-params) | `/users/:id` path parameters | [Routing](Routing) |
| 03 | [json-api](https://github.com/c4punks/CWIST/tree/dev/tutorials/03-json-api) | JSON APIs with cJSON | [JSON](JSON) |
| 04 | [middleware-pipeline](https://github.com/c4punks/CWIST/tree/dev/tutorials/04-middleware-pipeline) | `cwist_app_use` | [Middleware](Middleware) |
| 05 | [database-sqlite](https://github.com/c4punks/CWIST/tree/dev/tutorials/05-database-sqlite) | embedded SQLite | [Database](Database) |
| 06 | [db-pool](https://github.com/c4punks/CWIST/tree/dev/tutorials/06-db-pool) | SQLite connection pool | [Database](Database#connection-pool) |
| 07 | [jwt-auth](https://github.com/c4punks/CWIST/tree/dev/tutorials/07-jwt-auth) | signing JWTs, `CWIST_DEFER_FREE` | [JWT](JWT) |
| 08 | [sse-realtime](https://github.com/c4punks/CWIST/tree/dev/tutorials/08-sse-realtime) | Server-Sent Events | [Server-Sent Events](Server-Sent-Events) |
| 09 | [websocket-chat](https://github.com/c4punks/CWIST/tree/dev/tutorials/09-websocket-chat) | WebSocket handlers | [WebSocket](WebSocket) |
| 10 | [background-scheduler](https://github.com/c4punks/CWIST/tree/dev/tutorials/10-background-scheduler) | background jobs | [Scheduler](Scheduler) |
| 11 | [csrf-protection](https://github.com/c4punks/CWIST/tree/dev/tutorials/11-csrf-protection) | CSRF tokens | [CSRF and WAF](CSRF-and-WAF) |
| 12 | [cookie-session](https://github.com/c4punks/CWIST/tree/dev/tutorials/12-cookie-session) | cookies and sessions | [Sessions and Flash](Sessions-and-Flash) |
| 13 | [compression-gzip-zstd](https://github.com/c4punks/CWIST/tree/dev/tutorials/13-compression-gzip-zstd) | gzip and zstd | [Compression](Compression) |
| 14 | [metrics-observability](https://github.com/c4punks/CWIST/tree/dev/tutorials/14-metrics-observability) | Prometheus `/metrics` | [Metrics and Health](Metrics-and-Health) |
| 15 | [multipart-upload](https://github.com/c4punks/CWIST/tree/dev/tutorials/15-multipart-upload) | file uploads | [Multipart Uploads](Multipart-Uploads) |
| 16 | [html-builder](https://github.com/c4punks/CWIST/tree/dev/tutorials/16-html-builder) | HTML element trees | [HTML Components](HTML-Components) |
| 17 | [css-composer](https://github.com/c4punks/CWIST/tree/dev/tutorials/17-css-composer) | CSS generation | [HTML Components](HTML-Components) |
| 18 | [healthz-check](https://github.com/c4punks/CWIST/tree/dev/tutorials/18-healthz-check) | `/healthz` probes | [Metrics and Health](Metrics-and-Health) |
| 19 | [post-quantum-tls](https://github.com/c4punks/CWIST/tree/dev/tutorials/19-post-quantum-tls) | X25519MLKEM768 | [HTTPS and TLS](HTTPS-and-TLS) |
| 20 | [http3-quic-server](https://github.com/c4punks/CWIST/tree/dev/tutorials/20-http3-quic-server) | HTTP/3 over QUIC | [HTTP/3 and QUIC](HTTP3-and-QUIC) |
| 21 | [waf-security](https://github.com/c4punks/CWIST/tree/dev/tutorials/21-waf-security) | WAF-lite | [CSRF and WAF](CSRF-and-WAF) |
| 22 | [rate-limiting](https://github.com/c4punks/CWIST/tree/dev/tutorials/22-rate-limiting) | rate limiter | [Middleware](Middleware) |
| 23 | [cors-policy](https://github.com/c4punks/CWIST/tree/dev/tutorials/23-cors-policy) | CORS | [Middleware](Middleware) |
| 24 | [secure-headers](https://github.com/c4punks/CWIST/tree/dev/tutorials/24-secure-headers) | CSP, X-Frame-Options | [Security](Security) |
| 25 | [big-dumb-reply-cache](https://github.com/c4punks/CWIST/tree/dev/tutorials/25-big-dumb-reply-cache) | BDR cache | [Big Dumb Reply Cache](Big-Dumb-Reply-Cache) |
| 26 | [generic-orm](https://github.com/c4punks/CWIST/tree/dev/tutorials/26-generic-orm) | `_Generic` ORM helpers | [ORM](ORM) |
| 27 | [db-migrations](https://github.com/c4punks/CWIST/tree/dev/tutorials/27-db-migrations) | schema migrations | [Database](Database#migrations) |
| 28 | [transparent-column-encryption](https://github.com/c4punks/CWIST/tree/dev/tutorials/28-transparent-column-encryption) | `db_crypt` | [Database](Database#encryption-and-replication) |
| 29 | [test-client-automation](https://github.com/c4punks/CWIST/tree/dev/tutorials/29-test-client-automation) | in-memory tests | [Testing](Testing) |
| 30 | [graceful-shutdown](https://github.com/c4punks/CWIST/tree/dev/tutorials/30-graceful-shutdown) | SIGTERM, `cwist_full_gc(true)` | [Graceful Shutdown](Graceful-Shutdown) |

`make tutorials-check` compiles every tutorial against the current library;
CI runs it in the sanitizer job.

## Guides

* [Tutorial](Tutorial) (single page; also in [Korean](Tutorial-Korean))
* [Build a CRUD blog](Guide-CRUD-Blog)
* [NATS integration](Guide-NATS-Integration)
* [OpenAPI and Swagger UI](Guide-OpenAPI-and-Swagger)
* [WebTransport server](Guide-WebTransport-Server)
* [Wasmtime appliance deployment](Deployment-Wasmtime-Appliance)

## Example applications

Runnable demos under [`example/`](https://github.com/c4punks/CWIST/tree/dev/example):

| Example | Demonstrates |
|---|---|
| [simple-server](https://github.com/c4punks/CWIST/tree/dev/example/simple-server) | minimal HTTP server |
| [http](https://github.com/c4punks/CWIST/tree/dev/example/http) | step-by-step HTTP features |
| [db](https://github.com/c4punks/CWIST/tree/dev/example/db), [db-crypt](https://github.com/c4punks/CWIST/tree/dev/example/db-crypt) | SQLite and encrypted database blobs |
| [jwt](https://github.com/c4punks/CWIST/tree/dev/example/jwt) | issuing and verifying tokens |
| [othello-web](https://github.com/c4punks/CWIST/tree/dev/example/othello-web) | multiplayer WebSocket game over HTTPS |
| [rps-showcase](https://github.com/c4punks/CWIST/tree/dev/example/rps-showcase) | static caching and throughput |
| [json-builder](https://github.com/c4punks/CWIST/tree/dev/example/json-builder), [html](https://github.com/c4punks/CWIST/tree/dev/example/html), [template](https://github.com/c4punks/CWIST/tree/dev/example/template) | rendering helpers |
| [micro](https://github.com/c4punks/CWIST/tree/dev/example/micro), [mem](https://github.com/c4punks/CWIST/tree/dev/example/mem), [siphash](https://github.com/c4punks/CWIST/tree/dev/example/siphash), [sstring](https://github.com/c4punks/CWIST/tree/dev/example/sstring) | core utilities |
| [cde-json-viewer](https://github.com/c4punks/CWIST/tree/dev/example/cde-json-viewer) | JSON viewer app |
| [webtransport](https://github.com/c4punks/CWIST/tree/dev/example/webtransport) | WebTransport (experimental) |
| [webrtc](https://github.com/c4punks/CWIST/tree/dev/example/webrtc) | WebRTC DataChannel echo |
| [wasm-service-worker](https://github.com/c4punks/CWIST/tree/dev/example/wasm-service-worker) | CWIST compiled to WASM in a Service Worker |
| [wasip2-kv](https://github.com/c4punks/CWIST/tree/dev/example/wasip2-kv) | WASI 0.2 key-value service |
| [rust-hello](https://github.com/c4punks/CWIST/tree/dev/example/rust-hello) | Rust bindings |
| [zig-hello](https://github.com/c4punks/CWIST/tree/dev/example/zig-hello) | Zig bindings |

A production deployment built on CWIST:
[fly.board](https://github.com/gg582/fly.board).
