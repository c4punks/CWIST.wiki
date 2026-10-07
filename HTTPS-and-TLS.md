# HTTPS and TLS

*Headers:* `<cwist/app.h>` (app switches), `<cwist/net/http/https.h>`
(low-level TLS API), `<cwist/security/tls/ech.h>`

CWIST uses the vendored BoringSSL, never the system OpenSSL. Application code
does not touch BoringSSL directly.

## Enabling TLS on an app

```c
cwist_app *app = cwist_app_create();
cwist_error_t err = cwist_app_use_https(app, "fullchain.pem", "privkey.pem");
if (!cwist_error_is_ok(&err)) { /* certificate or key could not be loaded */ }

cwist_app_use_pqc_layer(app, true);   /* optional: hybrid post-quantum key exchange */
cwist_app_use_https2(app, true);      /* optional: h2 via ALPN */
cwist_app_use_https3(app, true);      /* optional: HTTP/3 on UDP, same port */
cwist_app_listen(app, 443);
```

### Defaults

| Setting | Value |
|---|---|
| Protocol versions | TLS 1.2 and 1.3 (TLS 1.3 only with the PQC layer) |
| TLS compression | disabled |
| Certificate | PEM chain file (`SSL_CTX_use_certificate_chain_file`) and PEM private key |
| Incomplete chains | missing intermediates are fetched once at startup from the certificate's AIA `caIssuers` URLs over HTTP(S) (libcurl; 2 s connect, 5 s total, at most 8 levels, 1 MiB per response) |
| Session resumption | server session cache plus session tickets |
| Ticket keys | one random key generated before forking, shared by every worker so a ticket resumes on any worker; lives for the process lifetime (no rotation; see issue #98) |
| 0-RTT early data over TCP | not offered |
| ALPN | `http/1.1`, plus `h2` with `cwist_app_use_https2(app, true)` |

### Post-quantum key exchange

```c
void cwist_app_use_pqc_layer(cwist_app *app, bool enabled);
void cwist_app_set_tls_groups(cwist_app *app, const char *groups);
```

With the PQC layer enabled, CWIST sets the group list to
`X25519MLKEM768:X25519:P-256` (ML-KEM-768 hybridized with X25519) and the
minimum version to TLS 1.3, which drops the TLS 1.0 to 1.2 suites.
`cwist_app_set_tls_groups()` sets any colon-separated group list instead;
`NULL` restores the automatic choice. Tutorial 19 shows a full example.

### Encrypted Client Hello

`cwist_app_use_ech(app, ech_key, ech_dir)` exists, but with the bundled
BoringSSL it currently does nothing and returns success: the option it sets is
only compiled for OpenSSL 3.2+ builds, and the key and directory arguments are
not used yet.

## How connections are served

* **Handshakes.** Accepted TLS sockets go through `cwist_https_dispatch()`:
  one non-blocking `SSL_accept` attempt, then incomplete handshakes are parked
  with a handshake shepherd thread (Linux) instead of blocking a worker.
  Shepherds are sharded; the count follows the handler thread count clamped
  to 4..16 and can be set with `CWIST_HTTPS_HS_SHARDS` (1..16). Handshakes
  are reaped after `CWIST_HTTPS_HANDSHAKE_TIMEOUT_MS` (45 s). Other
  platforms use the blocking pool path.
* **Delayed ACK.** `TCP_QUICKACK` is re-armed around the handshake, which
  removed a ~40 ms stall for clients without `TCP_NODELAY` (#307:
  705 to 7,199 connections/s at 32 clients).
* **Idle keep-alive.** A pool thread that has nothing to read parks the
  connection in a per-process epoll set and returns to the pool; the
  connection is resubmitted when bytes arrive. An idle TLS connection costs
  memory but no thread. `CWIST_HTTPS_IDLE_TIMEOUT_MS` (default 30 s) bounds
  idle HTTP/1.1 connections; `CWIST_HTTPS_PARK=0` disables parking (it is also
  disabled under full GC).
* **Writes.** The header block and body are written separately, without an
  intermediate serialized copy; pointer bodies and file streams are supported.

Measured: 1,000,000 TLS connections held and served over HTTP/1.1 and over
HTTP/2 through fly.board on one host with 12 workers, zero failures at
8,000 new connections/s (details in the repository README).

## Observability

`/metrics` ([Metrics and Health](Metrics-and-Health)) exports:

| Metric | Meaning |
|---|---|
| `cwist_tls_handshakes_total` | completed handshakes (full and resumed) |
| `cwist_tls_handshakes_resumed_total` | handshakes resumed from a session or ticket |
| `cwist_tls_connections_active` | currently established TLS connections |
| `cwist_tls_handshakes_tls12_total`, `cwist_tls_handshakes_tls13_total` | negotiated version |
| `cwist_tls_ciphers_aes128_gcm_total`, `_aes256_gcm_total`, `_chacha20_total`, `_other_total` | negotiated cipher |

The same counters are available as functions (`cwist_https_tls_handshakes_total()`
and friends) and `cwist_https_pending_handshakes()` returns the number of
handshakes parked in the shepherds. CI runs HTTPS performance gates (churn,
keep-alive, 1 MiB transfer and a TLS round-trip gate that catches the #307
regression class).

## Security headers

TLS responses should also carry HSTS: call
`cwist_http_response_add_security_headers(res)` and
`cwist_http_response_add_hsts(res)` from HTTPS handlers (or a middleware). See
[Requests and Responses](Requests-and-Responses#security-headers).

## Low-level TLS API

*Header:* `<cwist/net/http/https.h>`

For custom servers outside `cwist_app`:

| Function | Description |
|---|---|
| `cwist_error_t cwist_https_init_context(cwist_https_context **ctx, const char *cert_path, const char *key_path)` | Create a server TLS context. |
| `cwist_error_t cwist_https_init_context_with_options(cwist_https_context **ctx, const char *cert, const char *key, const cwist_https_options *options, cwist_app *app)` | Same, with `enable_http2` / `enable_http3` options and an optional app for the PQC settings. |
| `void cwist_https_destroy_context(cwist_https_context *ctx)` | Free it. |
| `cwist_error_t cwist_https_accept(cwist_https_context *ctx, int client_fd, cwist_https_connection **conn)` | Blocking handshake on an accepted socket. |
| `cwist_https_protocol cwist_https_connection_protocol(const cwist_https_connection *conn)` | Protocol chosen by ALPN (`HTTP11`, `HTTP2`, `HTTP3`); `cwist_https_connection_uses_http2()` tests for h2. |
| `cwist_http_request *cwist_https_receive_request(cwist_https_connection *conn)` | Read and parse one request. |
| `cwist_error_t cwist_https_send_response(cwist_https_connection *conn, cwist_http_response *res)` | Send a response (`cwist_https_send_response_head()` for HEAD). |
| `void cwist_https_close_connection(cwist_https_connection *conn)` | Shut down and free the connection. |
| `cwist_error_t cwist_https_server_loop(int server_fd, cwist_https_context *ctx, void (*handler)(cwist_https_connection *, void *), void *user_ctx)` | A simple accept loop. |
| `void cwist_https_dispatch(int client_fd, cwist_https_context *ctx, void (*handler)(cwist_https_connection *, void *), void *user_ctx)` | Non-blocking accept through the handshake shepherd and the HTTPS pool. |
| `bool cwist_https_park(cwist_https_connection *conn, uint64_t idle_ms, cwist_https_park_class cls)` | Park an idle connection (see above). |

HTTP/2 over a TLS connection is served by `cwist_http2_serve_connection()`;
see [HTTP/2](HTTP2).
