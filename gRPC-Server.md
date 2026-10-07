# gRPC Server

*Header:* `<cwist/net/grpc/grpc.h>`

CWIST serves gRPC over its own HTTP/2 implementation. Unary and streaming
methods are registered on the app like routes; payloads are serialized
Protobuf bytes, which you encode and decode with the
[Protobuf helpers or generated code](Protobuf-and-Codegen).

```c
#include <cwist/app.h>
#include <cwist/net/grpc/grpc.h>

static void say_hello(cwist_http_request *req, cwist_http_response *res,
                      const cwist_grpc_message *msg, void *user_ctx) {
    (void)req; (void)user_ctx;
    /* decode msg->data / msg->len, build the reply payload ... */
    cwist_grpc_set_response(res, CWIST_GRPC_OK, NULL, reply_bytes, reply_len);
}

int main(void) {
    cwist_app *app = cwist_app_create();
    cwist_app_use_http2(app, true);                 /* h2c; or HTTPS + cwist_app_use_https2 */
    cwist_app_grpc_unary(app, "helloworld.Greeter", "SayHello", say_hello, NULL);
    cwist_app_grpc_health(app);                     /* grpc.health.v1.Health */
    cwist_app_grpc_reflection(app);                 /* grpc.reflection.v1alpha */
    cwist_app_listen(app, 50051);
    cwist_app_destroy(app);
}
```

## Registering methods

| Function | Description |
|---|---|
| `int cwist_app_grpc_unary(cwist_app *app, const char *service, const char *method, cwist_grpc_unary_handler_func handler, void *user_ctx)` | Register `POST /service/method` as a unary method. |
| `int cwist_app_grpc_stream(cwist_app *app, const char *service, const char *method, cwist_grpc_stream_handler_func handler, void *user_ctx)` | Register a streaming method (client, server or bidirectional). |
| `int cwist_app_grpc_health(cwist_app *app)` | Register `grpc.health.v1.Health` `Check` and `Watch`. |
| `int cwist_app_grpc_health_set_status(cwist_app *app, const char *service, int serving)` | Set a service's health status (`Watch` streams the change). |
| `int cwist_app_grpc_health_watchers(cwist_app *app)` | Active `Watch` calls; `-1` when health is not registered. |
| `int cwist_app_grpc_reflection(cwist_app *app)` | Register the `grpc.reflection.v1alpha.ServerReflection` service. |

```c
typedef void (*cwist_grpc_unary_handler_func)(cwist_http_request *req, cwist_http_response *res,
                                              const cwist_grpc_message *message, void *user_ctx);
typedef void (*cwist_grpc_stream_handler_func)(cwist_grpc_stream *stream, void *user_ctx);
```

## Unary responses

| Function | Description |
|---|---|
| `void cwist_grpc_set_response(cwist_http_response *res, cwist_grpc_status_t status, const char *message, const void *payload, size_t payload_len)` | Set an `application/grpc` response with one message and the final status. |
| `void cwist_grpc_set_error(cwist_http_response *res, cwist_grpc_status_t status, const char *message)` | Set an error status with no message. |

`grpc-status` and `grpc-message` are sent in a trailer HEADERS frame. Error
responses are sent Trailers-Only (a single HEADERS frame with END_STREAM), so
conforming clients can retry them. To ask a client to back off before a retry
(gRFC A6 pushback), add a `grpc-retry-pushback-ms` header to the response.

Status codes are `cwist_grpc_status_t`: `CWIST_GRPC_OK` (0) through
`CWIST_GRPC_UNAUTHENTICATED` (16), matching the gRPC status code numbers.

## Streaming handlers

```c
static void chat(cwist_grpc_stream *s, void *user_ctx) {
    (void)user_ctx;
    cwist_grpc_message m;
    int r;
    while ((r = cwist_grpc_stream_recv(s, &m)) == 1) {      /* blocks for the next message */
        if (cwist_grpc_stream_send(s, m.data, m.len) != 0) break;   /* echo */
    }
    if (r < 0) return;                                       /* cancelled or deadline passed */
    cwist_grpc_stream_close(s, CWIST_GRPC_OK, NULL);
}

cwist_app_grpc_stream(app, "chat.Chat", "Talk", chat, NULL);
```

| Function | Description |
|---|---|
| `int cwist_grpc_stream_recv(cwist_grpc_stream *s, cwist_grpc_message *out)` | `1` with a message, `0` when the client half-closed, `-1` when the call was cancelled (RST_STREAM, deadline, transport error). `out->data` is valid until the next `recv`. |
| `int cwist_grpc_stream_send(cwist_grpc_stream *s, const void *payload, size_t len)` | Send one message immediately as DATA frames. If the peer has given no flow-control credit, the handler thread waits for WINDOW_UPDATE. |
| `void cwist_grpc_stream_close(cwist_grpc_stream *s, cwist_grpc_status_t status, const char *message)` | Finish with a status (sent as trailers). |
| `int cwist_grpc_stream_cancelled(cwist_grpc_stream *s)` | Nonzero after cancellation or deadline expiry. |
| `uint64_t cwist_grpc_stream_deadline_remaining_ms(cwist_grpc_stream *s)` | Time left from `grpc-timeout`; `UINT64_MAX` without a deadline. |
| `void cwist_grpc_stream_set_retry_pushback(cwist_grpc_stream *s, int32_t ms)` | Add `grpc-retry-pushback-ms` to the trailers (negative: do not retry). |

On the HTTP/2 transport, inbound DATA is fed to a streaming handler as it
arrives (the handler runs on its own thread and `recv` blocks), response
headers are delayed until the first message so errors stay Trailers-Only, and
deadlines produce `DEADLINE_EXCEEDED` trailers. The app server wires this with
`cwist_http2_serve_connection_ex()` and `cwist_grpc_http2_hooks()`.

When a streaming method is reached through a buffered path (for example
in-memory dispatch), the request body is decoded up front and `recv` returns
the buffered messages in order. The health `Watch` method then answers with a
single snapshot.

## Metadata, deadlines and compression

| Function | Description |
|---|---|
| `const char *cwist_grpc_metadata_get(cwist_http_request *req, const char *key)` | Case-insensitive metadata lookup. |
| `int cwist_grpc_metadata_get_binary(cwist_http_request *req, const char *key, uint8_t *out, size_t out_cap, size_t *out_len)` | Base64-decode a `*-bin` value; `-1` absent or invalid, `-2` buffer too small (`out_len` holds the size needed). |
| `int cwist_grpc_parse_timeout(const char *value, uint64_t *out_ms)` | Parse a `grpc-timeout` value such as `100m` or `2S`. |

Compression: requests with `grpc-encoding: gzip` are inflated; the server
advertises `grpc-accept-encoding: gzip, identity` and compresses responses
with gzip when the client accepts it. Other encodings are rejected with
`UNIMPLEMENTED`.

## Framing helpers

For custom transports and tests:

| Function | Description |
|---|---|
| `int cwist_grpc_encode_message(const void *payload, size_t len, uint8_t compressed, uint8_t **out, size_t *out_len)` | Add the 5-byte gRPC envelope. |
| `int cwist_grpc_decode_message(const void *frame, size_t len, cwist_grpc_message *out)` | Decode one envelope. |
| `int cwist_grpc_decode_next_message(const void *frames, size_t len, size_t *offset, cwist_grpc_message *out)` | Iterate concatenated envelopes. |
| `cwist_grpc_decoder_init` / `_feed` / `_destroy` | Incremental decoder for envelopes split across arbitrary DATA boundaries; `feed` calls back per complete message. |
| `void cwist_grpc_stream_set_writer(cwist_grpc_stream *s, int (*write_frame)(void *, const uint8_t *, size_t, int), void *ctx)` | Attach a transport writer to a stream. |

## Tests and limits

`test_grpc` covers the buffered path (dispatch, metadata, compression,
timeouts) and `test_grpc_stream` the HTTP/2 wire path (split DATA, trailers,
deadlines, RST cancellation, Trailers-Only forms). Client-side hedging is not
implemented (gRPC C-core does not implement it either).

See also: [gRPC Client](gRPC-Client), [Protobuf and Codegen](Protobuf-and-Codegen).
