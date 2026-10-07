# WebRTC DataChannels

*Header:* `<cwist/net/webrtc.h>` (built unless `CWIST_WEBRTC=0`)

CWIST can act as the server side of a WebRTC DataChannel connection with a
browser: SDP offer/answer, ICE-lite, DTLS (vendored BoringSSL, no SRTP) and
SCTP DataChannels (RFC 8831/8832) through the vendored usrsctp, all running on
a CWIST reactor. Media (audio/video) is not supported.

Verified against headless Chromium (`make test_webrtc_browser`); Firefox has
not been tested.

## Flow

1. The browser creates an `RTCPeerConnection` and a data channel, makes an
   offer and sends it to your server over ordinary HTTP (signaling is yours).
2. A route handler passes the offer to `cwist_webrtc_handle_offer()` and
   returns the answer.
3. The browser applies the answer; ICE, DTLS and SCTP complete on the CWIST
   reactor, and your callbacks receive channel events and messages.

```c
#include <cwist/app.h>
#include <cwist/net/webrtc.h>

static cwist_webrtc_ctx *rtc;

static void on_message(cwist_webrtc_conn *conn, uint16_t channel, const uint8_t *data,
                       size_t len, cwist_webrtc_data_type type, void *user) {
    (void)user;
    cwist_webrtc_conn_send(conn, channel, data, len, type);   /* echo, same type */
}

static void offer(cwist_http_request *req, cwist_http_response *res) {
    char answer[8192];
    if (cwist_webrtc_handle_offer(rtc, req->body->data, answer, sizeof answer) != 0) {
        res->status_code = CWIST_HTTP_BAD_REQUEST;
        return;
    }
    cwist_http_header_add(&res->headers, "Content-Type", "application/sdp");
    cwist_sstring_assign(res->body, answer);
}

int main(void) {
    rtc = cwist_webrtc_ctx_new(0);                 /* UDP port 0 = ephemeral */
    cwist_webrtc_ctx_set_message_handler(rtc, on_message, NULL);

    cwist_app *app = cwist_app_create();
    cwist_app_post(app, "/offer", offer);
    cwist_app_listen_ex(app, 8080, 1, 1);          /* one process: the ctx is per process */
    cwist_app_destroy(app);
    cwist_webrtc_ctx_free(rtc);
}
```

A complete browser example is in
[`example/webrtc`](https://github.com/c4punks/CWIST/tree/dev/example/webrtc).

## Threading and processes

* A context runs on one reactor. `cwist_webrtc_ctx_new(port)` creates a
  private reactor and thread; `cwist_webrtc_ctx_new_on(reactor, port)`
  attaches to a reactor you already run (it must keep running until
  `cwist_webrtc_ctx_free()` returns).
* Every callback runs on that reactor's thread.
  `cwist_webrtc_handle_offer()`, `cwist_webrtc_conn_send()`,
  `cwist_webrtc_conn_close()` and `cwist_webrtc_ctx_free()` are safe from any
  thread.
* A context belongs to the process that created it. A forked worker must
  create its own; on an inherited context `handle_offer` returns `-1` and
  `ctx_free` does nothing. Run with one worker, or create the context in each
  worker.
* A `cwist_webrtc_conn *` passed to a callback is valid during that callback.
  Keep it longer with `cwist_webrtc_conn_retain()` and drop it with
  `cwist_webrtc_conn_release()`. After the close handler ran, sends on a
  retained connection return `-1`.

## API

| Function | Description |
|---|---|
| `cwist_webrtc_ctx *cwist_webrtc_ctx_new(uint16_t port)` | Context with its own reactor thread, bound to a UDP port (`0` = ephemeral). `NULL` on failure. |
| `cwist_webrtc_ctx *cwist_webrtc_ctx_new_on(cwist_reactor_t *reactor, uint16_t port)` | Context on your reactor; no thread is created. |
| `uint16_t cwist_webrtc_ctx_port(const cwist_webrtc_ctx *ctx)` | Bound UDP port. |
| `const char *cwist_webrtc_ctx_fingerprint(const cwist_webrtc_ctx *ctx)` | Local certificate SHA-256 fingerprint. |
| `void cwist_webrtc_ctx_set_message_handler(ctx, cb, user)` | Message callback (set before the first offer). |
| `void cwist_webrtc_ctx_set_channel_handler(ctx, cb, user)` | Called when the peer opens a channel (DCEP), with its label. |
| `void cwist_webrtc_ctx_set_close_handler(ctx, cb, user)` | Called once per connection whose SCTP association came up, when it closes. |
| `int cwist_webrtc_handle_offer(ctx, offer, answer_out, out_len)` | Answer an SDP offer (ICE-lite, `setup:passive`). `0` or `-1`. An answered offer whose peer never connects is dropped after 30 s. |
| `int cwist_webrtc_ctx_connection_count(const cwist_webrtc_ctx *ctx)` | Connections with an established SCTP association. |
| `int cwist_webrtc_conn_send(conn, channel_id, data, len, type)` | Send on a channel; queued while SCTP is not ready or full. `-1` if the connection is closed, `len` exceeds 262144 bytes (the advertised max message size) or 4 MiB are already queued. |
| `size_t cwist_webrtc_conn_buffered_amount(const cwist_webrtc_conn *conn)` | Bytes accepted but not yet handed to SCTP (like `RTCDataChannel.bufferedAmount`, summed over channels). |
| `void cwist_webrtc_conn_retain(conn)` / `void cwist_webrtc_conn_release(conn)` | Reference counting. |
| `void cwist_webrtc_conn_close(conn)` | SCTP abort and DTLS teardown; the close handler runs on the reactor. |
| `void cwist_webrtc_ctx_free(ctx)` | Close every connection and free the context. |

Message types: `CWIST_WEBRTC_DATA_BINARY` (PPID 53, 57 when empty; an
ArrayBuffer or Blob in the browser) and `CWIST_WEBRTC_DATA_STRING` (PPID 51,
56 when empty; a string). Echo with the same type to preserve it.
