# Streaming Responses

CWIST has three ways to send a body over time:

| Mechanism | Works on | Use for |
|---|---|---|
| [Server-Sent Events](Server-Sent-Events) stream mode (`cwist_sse_stream_*`) | socket servers (HTTP/1.1) | events pushed to a browser while the handler runs |
| Chunked streaming producer (`cwist_http_response_stream_*`) | `cwist_app_dispatch_stream()` and `cwist_app_dispatch_memory()` (WASM and embedded hosts) | chunked bodies across an embedding boundary |
| WebSocket, WebTransport, gRPC streaming | their own transports | bidirectional or message streams |

## Chunked streaming producer

*Header:* `<cwist/net/http/http.h>`

```c
int cwist_http_response_stream_begin(cwist_http_response *res);
int cwist_http_response_stream_write(cwist_http_response *res, const char *data, size_t len);
int cwist_http_response_stream_end(cwist_http_response *res);
```

```c
static void report(cwist_http_request *req, cwist_http_response *res) {
    (void)req;
    cwist_http_response_stream_begin(res);
    for (int i = 0; i < 3; i++) {
        char line[16];
        int n = snprintf(line, sizeof line, "chunk %d\n", i);
        cwist_http_response_stream_write(res, line, (size_t)n);
    }
    cwist_http_response_stream_end(res);
}
```

* `stream_begin` switches the response to `Transfer-Encoding: chunked`. A body
  assigned before it is discarded.
* Each `stream_write` appends one chunk. Writes after `stream_end` fail.
* If the handler returns without `stream_end`, dispatch finalizes the stream.
* Under `cwist_app_dispatch_stream()` the head is pushed to the sink on the
  first write and every chunk is pushed as soon as it is written, so the host
  receives data while the handler runs. Under `cwist_app_dispatch_memory()`
  the chunks are buffered and serialized with the rest of the response.

**Limitation on socket servers.** On `cwist_app_listen()` servers the
producer is not wired to the connection: measured on the current build, a
route that calls `cwist_http_response_stream_begin()` sent no bytes within 5
seconds in both the reactor and the classic pool, although the handler had
returned. Use SSE stream mode (or another transport) for live streaming over
sockets.

## Streaming across an embedding boundary

*Header:* `<cwist/app.h>`

These functions let a host (a WASM runtime, a Service Worker, a custom
transport) feed a request incrementally and consume the response
incrementally, without one large contiguous buffer on either side.

```c
typedef int (*cwist_stream_write_fn)(void *ctx, const char *data, size_t len);
#define CWIST_STREAM_CHUNK (64 * 1024)

int cwist_app_dispatch_stream(cwist_app *app, const char *req_buf, size_t req_len,
                              cwist_stream_write_fn write_fn, void *write_ctx);
```

The sink receives the serialized response in order: the status line and
headers first, then the body in slices of at most `CWIST_STREAM_CHUNK` bytes.
Returning nonzero from the sink aborts the dispatch. The function returns `0`
when the whole response was delivered, `-1` on a dispatch or serialization
failure, and `-2` when the sink aborted.

```c
static int to_stdout(void *ctx, const char *data, size_t len) {
    (void)ctx;
    return fwrite(data, 1, len, stdout) == len ? 0 : 1;
}

const char *raw = "GET /report HTTP/1.1\r\nHost: x\r\n\r\n";
cwist_app_dispatch_stream(app, raw, strlen(raw), to_stdout, NULL);
```

### Incremental requests

```c
typedef struct cwist_stream_req cwist_stream_req_t;

cwist_stream_req_t *cwist_stream_req_begin(const char *head, size_t head_len);
int cwist_stream_req_feed(cwist_stream_req_t *req, const char *chunk, size_t len);
int cwist_stream_req_end(cwist_stream_req_t *req);
int cwist_stream_req_dispatch(cwist_stream_req_t *req, cwist_app *app,
                              cwist_stream_write_fn write_fn, void *write_ctx);
```

1. `begin` takes the request line and headers, up to and including the blank
   line. The body length comes from `Content-Length`; chunked request bodies
   are not reassembled here.
2. `feed` adds body chunks of any size; feeding more than `Content-Length`
   bytes fails.
3. `end` checks that the fed length equals `Content-Length`.
4. `dispatch` runs the request with a streaming response and always takes
   ownership of `req`; it returns `-1` if `end` did not succeed.

The chunks are copied once into the assembled request, which dispatch uses
without another copy. See [WASM Browser Builds](WASM-Browser-Builds) and
[WASM Component Model](WASM-Component-Model) for the hosts that use this.
