# API Reference

Every public header, the wiki page that documents it, and its prefix. Include
the canonical path shown here (see [Linking](Linking#which-headers-to-include)).
The generated Doxygen reference is at <https://c4punks.github.io/CWIST/>, and
[API Quick Reference](API-Quick-Reference) is a flat list of common calls.

## Application

| Header | Page | Prefix |
|---|---|---|
| `cwist/app.h` -> `cwist/sys/app/app.h` | [Application](Application), [Routing](Routing), [Multiport](Multiport), [Streaming Responses](Streaming-Responses) | `cwist_app_`, `cwist_multiport_`, `cwist_stream_req_` |
| `cwist/sys/app/middleware.h` | [Middleware](Middleware) | `cwist_mw_` |
| `cwist/sys/app/endpoint_opts.h` | [Routing](Routing#endpoint-flags-_opt) | `CWIST_ENDPOINT_` |
| `cwist/sys/app/config.h` | [Configuration and Environment](Configuration-and-Environment#the-configuration-loader) | `cwist_config_` |
| `cwist/sys/app/logger.h`, `cwist/core/log.h` | [Logging](Logging) | `cwist_logger_`, `CWIST_LOG_` |
| `cwist/sys/app/shutdown.h` | [Graceful Shutdown](Graceful-Shutdown) | `cwist_shutdown_` |
| `cwist/sys/app/test_client.h` | [Testing](Testing) | `cwist_test_client_` |
| `cwist/sys/app/assets.h` | [Static Files and Assets](Static-Files-and-Assets) | `cwist_app_asset_` |
| `cwist/sys/app/big_dumb_reply.h` | [Big Dumb Reply Cache](Big-Dumb-Reply-Cache) | `cwist_bdr_` |
| `cwist/sys/app/compress.h` | [Compression](Compression) | `cwist_compress_` |
| `cwist/sys/app/csrf.h`, `cwist/sys/app/waf.h` | [CSRF and WAF](CSRF-and-WAF) | `cwist_csrf_`, `cwist_waf_` |
| `cwist/openapi.h` | [OpenAPI](OpenAPI) | `CWIST_OPENAPI_` |
| `cwist/sys/err/cwist_err.h` | [Error Handling](Error-Handling) | `cwist_error_` |
| `cwist/core/macros.h` | [Error Handling](Error-Handling#unused-parameters) | `CWIST_KIB`, `CWIST_MIB`, `CWIST_UNUSED` |

## HTTP and protocols

| Header | Page | Prefix |
|---|---|---|
| `cwist/net/http/http.h` | [Requests and Responses](Requests-and-Responses) | `cwist_http_` |
| `cwist/net/http/async.h` | [Async Handlers](Async-Handlers) | `cwist_async_` |
| `cwist/net/http/https.h` | [HTTPS and TLS](HTTPS-and-TLS) | `cwist_https_` |
| `cwist/security/tls/ech.h` | [HTTPS and TLS](HTTPS-and-TLS#encrypted-client-hello) | `cwist_app_use_ech` |
| `cwist/net/http/http2.h`, `http2_flow_control.h` | [HTTP/2](HTTP2) | `cwist_http2_`, `h2_` |
| `cwist/net/http/http3.h` | [HTTP/3 and QUIC](HTTP3-and-QUIC), [WebTransport](WebTransport) | `cwist_http3_`, `cwist_webtransport_` |
| `cwist/net/http/http3_client.h` | [HTTP/3 and QUIC](HTTP3-and-QUIC#http3-client), [WebTransport](WebTransport#client-dev-only) | `cwist_http3_client_`, `cwist_webtransport_client_` |
| `cwist/net/http/http_client.h` | [HTTP Clients](HTTP-Clients) | `cwist_http_client_` |
| `cwist/net/websocket/websocket.h`, `websocket_async.h` | [WebSocket](WebSocket) | `cwist_websocket_`, `cwist_ws_` |
| `cwist/net/http/sse.h` (`cwist/sse.h`) | [Server-Sent Events](Server-Sent-Events) | `cwist_sse_` |
| `cwist/net/http/cookie.h` | [Cookies](Cookies) | `cwist_cookie_` |
| `cwist/net/http/session.h`, `cwist/sys/session/flash.h`, `session_manager.h` | [Sessions and Flash](Sessions-and-Flash) | `cwist_session_`, `cwist_flash_`, `session_` |
| `cwist/net/http/query.h` | [Query Maps](Query-Maps) | `cwist_query_map_` |
| `cwist/net/http/multipart.h` | [Multipart Uploads](Multipart-Uploads) | `cwist_multipart_` |
| `cwist/net/http/mux.h` | [Routing](Routing#the-standalone-mux-router) | `cwist_mux_` |
| `cwist/net/http/html_response.h` | [HTML Components](HTML-Components) | `cwist_http_response_set_view` and friends |
| `cwist/net/grpc/grpc.h` | [gRPC Server](gRPC-Server) | `cwist_grpc_`, `cwist_app_grpc_` |
| `cwist/net/grpc/grpc_client.h`, `grpc_channel.h` | [gRPC Client](gRPC-Client) | `cwist_grpc_client_`, `cwist_grpc_call_`, `cwist_grpc_channel_` |
| `cwist/net/grpc/protobuf.h` | [Protobuf and Codegen](Protobuf-and-Codegen) | `cwist_pb_` |
| `cwist/net/graphql/graphql.h`, `graphql_ws.h` | [GraphQL](GraphQL) | `cwist_graphql_` |
| `cwist/net/webrtc.h` | [WebRTC DataChannels](WebRTC-DataChannels) | `cwist_webrtc_` |

## Data

| Header | Page | Prefix |
|---|---|---|
| `cwist/core/db/sql.h`, `pool.h`, `migrate.h`, `nuke_db.h` | [Database](Database) | `cwist_db_`, `cwist_db_pool_`, `cwist_migrate_`, `cwist_nuke_` |
| `cwist/security/db_crypt/db_crypt.h`, `cwist/net/db_sync/db_sync.h` | [Database](Database#encryption-and-replication) | `cwist_db_crypt_`, `cwist_db_sync_` |
| `cwist/core/orm/orm.h`, `orm_socket.h` | [ORM](ORM) | `cwist_orm_` |
| `cwist/net/redis/cwist_redis.h` (`cwist/redis.h`) | [Redis](Redis) | `cwist_redis_` |
| `cwist/net/nats/cwist_nats.h` | [NATS](NATS) | `cwist_nats_` |
| `cwist/sys/job/durable_queue.h` | [Durable Job Queue](Durable-Job-Queue) | `cwist_job_` |
| `cwist/sys/job/scheduler.h`, `cwist/sys/io/cwist_io.h` | [Scheduler](Scheduler) | `cwist_scheduler_`, `cwist_io_queue_` |

## Content

| Header | Page | Prefix |
|---|---|---|
| `cwist/core/html/builder.h`, `component.h`, `css_composer.h` | [HTML Components](HTML-Components) | `cwist_html_`, `cwist_css_` |
| `cwist/core/template/template.h` | [Templates](Templates) | `cwist_template_` |
| `cwist/core/utils/json_builder.h`, `json_heal.h` | [JSON](JSON) | `cwist_json_`, `cwist_heal_` |
| `cwist/core/utils/zod.h`, `cwist/core/validation/bind.h` | [Validation](Validation) | `cwist_zod_`, `cwist_bind_`, `CWIST_BIND_`, `CWIST_RULE_` |
| `cwist/security/jwt/jwt.h` | [JWT](JWT) | `cwist_jwt_` |
| `cwist/core/seq/seq.h`, `seq_auth.h` | [Sequenced Messages](Sequenced-Messages) | `cwist_seq_`, `cwist_seq_auth_` |

## Runtime

| Header | Page | Prefix |
|---|---|---|
| `cwist/core/mem/alloc.h`, `arena.h` | [Memory Management](Memory-Management) | `cwist_alloc`, `cwist_free`, `cwist_arena_`, `CWIST_DEFER_FREE` |
| `cwist/core/mem/gc.h`, `intercept.h` | [Full GC](Full-GC), [Async GC Ownership](Async-GC-Ownership) | `cwist_full_gc`, `cwist_gc_` |
| `cwist/core/sstring/sstring.h` | [SString](SString) | `cwist_sstring_` |
| `cwist/core/siphash/siphash.h`, `cwist/core/crypto/sha256.h` | [Query Maps](Query-Maps), [Sessions and Flash](Sessions-and-Flash) | `siphash24`, `cwist_sha256_` |
| `cwist/sys/io/reactor.h`, `cwist/sys/sys_info.h` | [Reactor and I/O](Reactor-and-IO) | `cwist_reactor_`, `cwist_get_available_ram` |
| `cwist/sys/metrics/metrics.h`, `cwist/sys/health/healthz.h` | [Metrics and Health](Metrics-and-Health) | `cwist_metric_`, `cwist_metrics_`, `cwist_healthz_` |
| `cwist/sys/wasi.h`, `cwist/wasm/*.h` | [WASI](WASI), [WASM Browser Builds](WASM-Browser-Builds), [WASM Component Model](WASM-Component-Model) | `CWIST_WASI_`, `cwist_wasm_` |
