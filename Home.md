# CWIST Wiki

**CWIST** (C Web development Is Still Trustworthy) is a C17 web framework and
application server. It ships HTTP/1.1, HTTP/2, HTTP/3 (QUIC), WebSocket,
Server-Sent Events, gRPC, GraphQL, WebRTC DataChannels and WebTransport in one
statically linked library, together with TLS 1.3 with hybrid post-quantum key
exchange, an embedded SQLite layer with an ORM, a reactor built on io_uring,
epoll or kqueue, and an optional epoch-based garbage collector.

This wiki is the library reference: how to install and link CWIST, how each
module works, and what every public call does. It is written against the
`dev` branch; where a release differs, the page says so (see
[Branches and Releases](Branches-and-Releases)).

## Start here

| If you want to... | Read |
|---|---|
| Install CWIST and build a first server | [Installation](Installation), then [Quick Start](Quick-Start) |
| Link an application against `libcwist.a` | [Linking](Linking) |
| Pick between the reactor and the classic thread pool | [Server Modes](Server-Modes) |
| Tune CWIST with environment variables | [Configuration and Environment](Configuration-and-Environment) |
| Learn by building | [Tutorial](Tutorial) ([Korean](Tutorial-Korean)), [Examples and Tutorials](Examples-and-Tutorials) |
| Look up a function | [API Reference](API-Reference), [API Quick Reference](API-Quick-Reference) |

## Library map

**Core application**
[Application](Application) |
[Routing](Routing) |
[Middleware](Middleware) |
[Requests and Responses](Requests-and-Responses) |
[Async Handlers](Async-Handlers) |
[Streaming Responses](Streaming-Responses) |
[Error Handling](Error-Handling) |
[Graceful Shutdown](Graceful-Shutdown) |
[Multiport](Multiport)

**Protocols**
[HTTPS and TLS](HTTPS-and-TLS) |
[HTTP/2](HTTP2) |
[HTTP/3 and QUIC](HTTP3-and-QUIC) |
[WebTransport](WebTransport) |
[WebSocket](WebSocket) |
[Server-Sent Events](Server-Sent-Events) |
[gRPC Server](gRPC-Server) |
[gRPC Client](gRPC-Client) |
[Protobuf and Codegen](Protobuf-and-Codegen) |
[GraphQL](GraphQL) |
[WebRTC DataChannels](WebRTC-DataChannels) |
[HTTP Clients](HTTP-Clients)

**Web features**
[Static Files and Assets](Static-Files-and-Assets) |
[Big Dumb Reply Cache](Big-Dumb-Reply-Cache) |
[Compression](Compression) |
[Cookies](Cookies) |
[Sessions and Flash](Sessions-and-Flash) |
[Query Maps](Query-Maps) |
[Multipart Uploads](Multipart-Uploads) |
[HTML Components](HTML-Components) |
[Templates](Templates) |
[JSON](JSON) |
[Validation](Validation) |
[OpenAPI](OpenAPI)

**Security**
[Security Overview](Security) |
[JWT](JWT) |
[CSRF and WAF](CSRF-and-WAF) |
[Sequenced Messages](Sequenced-Messages)

**Data**
[Database](Database) |
[ORM](ORM) |
[Redis](Redis) |
[NATS](NATS) |
[Durable Job Queue](Durable-Job-Queue) |
[Scheduler](Scheduler)

**Runtime**
[Memory Management](Memory-Management) |
[Full GC](Full-GC) |
[Async GC Ownership](Async-GC-Ownership) |
[SString](SString) |
[Reactor and I/O](Reactor-and-IO) |
[Metrics and Health](Metrics-and-Health) |
[Logging](Logging) |
[Testing](Testing)

**Platforms and bindings**
[WASM Browser Builds](WASM-Browser-Builds) |
[WASI](WASI) |
[WASM Component Model](WASM-Component-Model) |
[Deployment: Wasmtime Appliance](Deployment-Wasmtime-Appliance) |
[Language Bindings](Language-Bindings) |
[Platform Support](Platform-Support)

**Performance and design notes**
[Benchmark Methodology](Benchmark-Methodology) |
[C1M File Limits](C1M-File-Limits) |
[HTTP Reactor Fairness](Perf-HTTP-Reactor-Fairness) |
[Cooperative Queuing](Perf-Cooperative-Queuing) |
[Classic Pool Starvation](Perf-Classic-Pool-Starvation) |
[Reactor Wakeup Regression](Perf-Reactor-Wakeup-Regression) |
[wrk Dual Histogram](Perf-wrk-Dual-Histogram) |
[FIXED Endpoint Cache](FIXED-Endpoint-Cache) |
[ADR-0001](ADR-0001-Public-Fixed-Response-Cache) |
[Durable Queue CI Gate](Durable-Queue-CI-Gate) |
[Mux Algorithm References](Mux-Algorithm-References)

**Project**
[Branches and Releases](Branches-and-Releases) |
[Versioning and Stability](Versioning-and-Stability) |
[Release Codenames](Release-Codenames) |
[Contributing](Contributing)

## A minimal server

```c
#include <cwist/app.h>

static void hello(cwist_http_request *req, cwist_http_response *res) {
    (void)req;
    cwist_sstring_assign(res->body, "Hello from CWIST!");
}

int main(void) {
    cwist_app *app = cwist_app_create();
    cwist_app_get(app, "/", hello);
    cwist_app_listen(app, 8080);   /* blocks until SIGTERM/SIGINT */
    cwist_app_destroy(app);
    return 0;
}
```

```sh
cc -o server main.c $(pkg-config --cflags --libs --static cwist)
./server
```

## Community

* Source: <https://github.com/c4punks/CWIST>
* Generated API docs (Doxygen): <https://c4punks.github.io/CWIST/>
* Discord: <https://discord.gg/6F8HDmNAPg>
* A production deployment built on CWIST: [fly.board](https://github.com/gg582/fly.board)
