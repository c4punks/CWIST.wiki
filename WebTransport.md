# WebTransport

*Headers:* `<cwist/app.h>`, `<cwist/net/http/http3.h>`,
`<cwist/net/http/http3_client.h>`

> **Experimental.** WebTransport stays experimental until v4.1 and is outside
> the API stability guarantee. The server API is in the release; the native C
> client exists only on `dev`, because it needs the lsquic API proposed in
> litespeedtech/lsquic#629, which `dev` pins and `main` does not. Build with
> `CWIST_WEBTRANSPORT=0` to leave the client out. See
> [Branches and Releases](Branches-and-Releases).

WebTransport gives a browser reliable bidirectional and unidirectional streams
plus unreliable datagrams over one HTTP/3 connection.

## Server

```c
#include <cwist/app.h>
#include <cwist/net/http/http3.h>

static void on_session(cwist_http_request *req, cwist_http_response *res, void *session) {
    if (strcmp(req->path->data, "/wt") != 0) {
        res->status_code = CWIST_HTTP_NOT_FOUND;      /* reject unknown paths */
        return;
    }
    res->status_code = CWIST_HTTP_OK;                 /* accept the CONNECT */
    cwist_webtransport_open_bidi_stream(session);     /* delivered to the new-stream handler */
}

static void on_stream(void *stream, void *user_ctx) {
    (void)user_ctx;
    char buf[1024];
    ssize_t n = cwist_webtransport_read(stream, buf, sizeof buf);   /* non-blocking */
    if (n > 0) {
        cwist_webtransport_write(stream, buf, (size_t)n);
        cwist_webtransport_flush(stream);
    }
}

int main(void) {
    cwist_app *app = cwist_app_create();
    cwist_app_use_https(app, "cert.pem", "key.pem");
    cwist_app_use_https3(app, true);
    cwist_app_use_webtransport(app, on_session);
    cwist_webtransport_set_new_stream_handler(app->h3_ctx, on_stream, NULL);
    int rc = cwist_app_listen(app, 4433);
    cwist_app_destroy(app);
    return rc;
}
```

* `cwist_app_use_webtransport()` registers the session handler. HTTP/3 must
  be enabled too, and `cwist_app_use_https3()` only creates the QUIC context
  when a certificate was configured with `cwist_app_use_https()` first
  (`cwist_app_use_http3()` uses an ephemeral certificate instead, which
  browsers do not trust).
* An Extended CONNECT with `:protocol = webtransport` bypasses the router and
  calls the session handler. Set `200` to accept; anything else rejects.

### Server functions

| Function | Description |
|---|---|
| `void cwist_app_use_webtransport(cwist_app *app, cwist_webtransport_handler_func handler)` | Session handler for the app. |
| `void cwist_http3_set_webtransport_handler(cwist_http3_context *ctx, cwist_webtransport_handler_func handler)` | Same, on a context you manage. |
| `void cwist_webtransport_set_new_stream_handler(cwist_http3_context *ctx, void (*handler)(void *stream, void *user_ctx), void *user_ctx)` | Called for every new data stream, client- or server-initiated. |
| `int cwist_webtransport_open_bidi_stream(void *session)` / `open_uni_stream` | Request a server-initiated stream; it arrives through the new-stream handler. |
| `ssize_t cwist_webtransport_read(void *stream, void *buf, size_t len)` | Non-blocking read: bytes read, `0` if nothing is available, `-1` on error. |
| `ssize_t cwist_webtransport_write(void *stream, const void *data, size_t len)` | Buffer data; returns bytes accepted or `-1`. |
| `int cwist_webtransport_flush(void *stream)` | Flush buffered data. |
| `int cwist_webtransport_close_stream(void *stream)` | Close a stream. |
| `ssize_t cwist_webtransport_send_datagram(void *session, const void *data, size_t len)` | Send an unreliable datagram. |
| `size_t cwist_webtransport_max_datagram_size(void *session)` | Current maximum datagram payload. |
| `int cwist_webtransport_close_session(void *session, uint64_t code, const char *reason)` | Close the session with an application error code. |

## Client (`dev` only)

```c
cwist_http3_client *c = cwist_http3_client_create();
cwist_http3_client_set_server(c, "localhost", 4433);
cwist_http3_client_set_insecure(c, 1);                /* self-signed dev certificate */

cwist_webtransport_client_session *s = NULL;
cwist_error_t err = cwist_http3_client_webtransport_connect(c, "/wt", NULL, &s);
if (cwist_error_is_ok(&err)) {
    void *stream = cwist_webtransport_client_open_bidi(s);
    cwist_webtransport_client_stream_write(stream, "ping", 4);
    cwist_webtransport_client_stream_flush(stream);
    while (cwist_webtransport_client_is_open(s)) {
        cwist_webtransport_client_poll(c, 50);         /* drive QUIC I/O */
        char buf[64];
        ssize_t n = cwist_webtransport_client_stream_read(stream, buf, sizeof buf);
        if (n > 0) break;
    }
    cwist_webtransport_client_close(s, 0, "done");
}
cwist_http3_client_destroy(c);
```

| Function | Description |
|---|---|
| `cwist_error_t cwist_http3_client_webtransport_connect(client, path, origin, &session)` | Open an Extended CONNECT session (configure the server first). The session belongs to the client. |
| `int cwist_webtransport_client_poll(client, timeout_ms)` | Progress UDP and QUIC state; call it while the session is active. |
| `int cwist_webtransport_client_is_open(session)` | Nonzero until the peer closes. |
| `void *cwist_webtransport_client_open_bidi(session)` / `open_uni(session)` | Open a client-initiated stream. |
| `cwist_webtransport_client_stream_read`, `_write`, `_flush`, `_close` | Non-blocking stream I/O. |
| `ssize_t cwist_webtransport_client_send_datagram(session, data, len)` | Send a datagram. |
| `int cwist_webtransport_client_close(session, code, reason)` | Close; storage is released with the client. |

## Designing a session protocol

The [WebTransport server guide](Guide-WebTransport-Server) covers message
envelopes, datagram ordering and operational limits. Example code:
[`example/webtransport`](https://github.com/c4punks/CWIST/tree/dev/example/webtransport);
tests: `tests/test_webtransport.c`.

## Roadmap

v4.1 removes the experimental flag after lsquic ships WebTransport client
support upstream and CWIST re-pins to that release, followed by a soak against
another peer (aioquic or Chromium). See the repository
[ROADMAP](https://github.com/c4punks/CWIST/blob/dev/ROADMAP.md).
