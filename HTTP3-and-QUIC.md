# HTTP/3 and QUIC

*Headers:* `<cwist/app.h>`, `<cwist/net/http/http3.h>`,
`<cwist/net/http/http3_client.h>`

HTTP/3 runs on the vendored [lsquic](https://github.com/litespeedtech/lsquic)
with BoringSSL. Requests reach the same router and middleware as HTTP/1.1 and
HTTP/2.

## Enabling it on an app

```c
/* With your TLS certificate: */
cwist_app_use_https(app, "cert.pem", "key.pem");
cwist_app_use_https3(app, true);

/* Or with an ephemeral self-signed certificate (development, tests): */
cwist_app_use_http3(app, true);

cwist_app_listen(app, 8443);   /* TCP 8443 for HTTP/1.1 and h2, UDP 8443 for HTTP/3 */
```

`cwist_app_listen()` binds a UDP socket on the same port number (with
`SO_REUSEPORT` and 2 MiB socket buffers) and runs the QUIC engine next to the
TCP server. Both functions return `-1` on WASM targets, which have no
HTTP/3 transport.

Browsers discover HTTP/3 through `Alt-Svc`. CWIST does not add the header
itself; set it on responses:

```c
cwist_http_response_set_alt_svc(res, "h3=\":8443\"; ma=86400");
```

## Behavior

* Response header names are lowercased and values containing CR or LF are
  rejected, so strict clients (Firefox/neqo) accept login, logout, cookie and
  redirect responses.
* On Linux, runs of equal-size datagrams to one peer are sent with UDP GSO
  (`UDP_SEGMENT`); `CWIST_H3_NO_GSO=1` disables it.
* ECN metadata is used only when the host exposes the socket options, so a
  missing optional API never blocks an HTTP/3 build.
* Header-set objects of streams still open when the engine is destroyed are
  tracked per context and freed on teardown.
* [Multiport](Multiport) creates one UDP context per port and copies the root
  app's HTTP/3 settings to non-detached ports.

## Context API

The app holds a `cwist_http3_context` in `app->h3_ctx` once HTTP/3 is enabled.
The functions below tune it (call them after enabling HTTP/3 and before
`cwist_app_listen()`), or drive a context you create yourself.

### Lifecycle

| Function | Description |
|---|---|
| `cwist_error_t cwist_http3_init_context(cwist_http3_context **ctx, const char *cert_path, const char *key_path)` | Context with a certificate. |
| `cwist_error_t cwist_http3_init_context_ephemeral(cwist_http3_context **ctx)` | Context with a generated self-signed certificate. |
| `void cwist_http3_destroy_context(cwist_http3_context *ctx)` | Free it. |
| `cwist_error_t cwist_http3_server_loop(int udp_fd, cwist_http3_context *ctx, cwist_http3_request_handler_func handler, void *user_ctx)` | Run the engine on a bound UDP socket until `ctx->running` is cleared or shutdown is requested. |

### 0-RTT early data

| Function | Description |
|---|---|
| `void cwist_http3_set_early_data(cwist_http3_context *ctx, bool enabled)` | Accept 0-RTT early data. Off by default: BoringSSL does not suppress replay of QUIC early data. Session resumption is configured (server cache plus a ticket key shared across workers), so tickets and 0-RTT work across prefork workers. |
| `void cwist_http3_set_early_data_guard(cwist_http3_context *ctx, int enabled)` | Replay guard, on by default when early data is on: a request that arrives as early data reaches the handler only if its method is idempotent (GET, HEAD, PUT, DELETE, OPTIONS, TRACE); other methods get `425 Too Early`. |

### Connection tuning

| Function | Default | Description |
|---|---|---|
| `cwist_http3_set_idle_timeout(ctx, ms)` | lsquic (30 s) | close idle connections |
| `cwist_http3_set_handshake_timeout(ctx, ms)` | lsquic (10 s) | drop slow handshakes; raise on high-latency mobile networks |
| `cwist_http3_set_ping_period(ctx, ms)` | off | keep-alive PINGs; 10 to 15 s keeps NAT bindings alive for mobile clients |
| `cwist_http3_set_noprogress_timeout(ctx, ms)` | lsquic (60 s) | close connections that make no progress |

`0` means "use the lsquic default". Connection migration is enabled.

### Server push

`cwist_http3_set_push_enabled(ctx, 1)` enables push (off by default) and
`cwist_http3_push_resource(req, path, content_type)` pushes a resource from a
handler.

### Priority

`cwist_http3_set_stream_priority()` is deprecated and always returns `-1`:
lsquic implements it with a PRIORITY_UPDATE frame on the control stream,
which RFC 9218 forbids for server-initiated updates and which makes
Firefox/neqo abort the connection with `H3_FRAME_UNEXPECTED`. Send a
`Priority` response header instead.

### QUIC datagrams (RFC 9221)

| Function | Description |
|---|---|
| `void cwist_http3_set_datagram_enabled(cwist_http3_context *ctx, int enabled)` | Enable the datagram extension (off by default). |
| `void cwist_http3_set_datagram_callback(cwist_http3_context *ctx, void (*cb)(const void *, size_t, void *), void *user_ctx)` | Receive datagrams. |
| `int cwist_http3_send_datagram(void *conn, const void *data, size_t len)` | Queue a datagram on a QUIC connection (non-blocking). |

### Diagnostics

* `CWIST_H3_DEBUG=1` sends lsquic engine, connection and event logs to
  stderr, which shows CONNECTION_CLOSE error codes.
* `cwist_http3_last_close_error(ctx, &app_error, &code, reason, sizeof reason)`
  returns the last CONNECTION_CLOSE frame any connection of the context
  received: application (H3) or transport class, the error code and the
  peer's reason phrase. Call it after the server loop has stopped. Returns
  `-1` when nothing was recorded. (On `dev`; not in the v3.9 release.)

## WebTransport

WebTransport sessions run over HTTP/3. See [WebTransport](WebTransport).

## HTTP/3 client

*Header:* `<cwist/net/http/http3_client.h>`

A synchronous HTTP/3 client on lsquic:

```c
cwist_http3_client *c = cwist_http3_client_create();
cwist_http3_client_set_server(c, "example.com", 443);
cwist_http3_client_set_timeout_ms(c, 10000);

cwist_http_response *res = NULL;
cwist_error_t err = cwist_http3_client_request(c, "/", CWIST_HTTP_GET, NULL, NULL, 0, &res);
if (cwist_error_is_ok(&err)) {
    printf("%d %s\n", res->status_code, res->body->data);
    cwist_http_response_destroy(res);
}
cwist_http3_client_destroy(c);
```

| Function | Description |
|---|---|
| `int cwist_http3_client_set_server(c, host, port)` | Server for later requests (host is used for SNI and `:authority`). |
| `int cwist_http3_client_set_ca_bundle(c, ca_path)` | CA bundle; `NULL` reloads the system store. Verification stays on. |
| `void cwist_http3_client_set_insecure(c, enabled)` | Disable certificate verification (development only). |
| `void cwist_http3_client_set_timeout_ms(c, ms)` | Request timeout (default 30 s). |
| `void cwist_http3_client_set_conn_timeout_ms(c, ms)` | Handshake and stream creation timeout (default 5 s). |
| `void cwist_http3_client_set_max_retries(c, n)` / `set_retry_delay_ms(c, ms)` | Retries on timeout or connection loss with doubling delay (default: no retries, 1 s base). |
| `void cwist_http3_client_enable_0rtt(c, enabled)` | Use 0-RTT when a ticket is available. |
| `void cwist_http3_client_enable_datagrams(c, enabled)` | Enable datagrams; then `cwist_http3_client_send_datagram()` and non-blocking `cwist_http3_client_recv_datagram()` (`-1` with `EAGAIN` when empty). |
| `cwist_error_t cwist_http3_client_request(c, path, method, headers, body, body_len, &res)` | Blocking request; destroy `res` with `cwist_http_response_destroy()`. |

The WebTransport client functions in the same header are covered on
[WebTransport](WebTransport).
