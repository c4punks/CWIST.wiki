# Requests and Responses

*Header:* `<cwist/net/http/http.h>` (included by `<cwist/app.h>`)

Every handler receives a parsed `cwist_http_request` and a
`cwist_http_response` to fill. Both belong to the framework: do not destroy
them in a handler.

```c
static void handler(cwist_http_request *req, cwist_http_response *res) {
    const char *ua = cwist_http_header_get(req->headers, "User-Agent");
    res->status_code = CWIST_HTTP_CREATED;
    cwist_http_header_add(&res->headers, "Content-Type", "text/plain");
    cwist_sstring_assign(res->body, ua ? ua : "unknown");
}
```

## The request

| Field | Type | Meaning |
|---|---|---|
| `method` | `cwist_http_method_t` | `CWIST_HTTP_GET`, `_POST`, `_PUT`, `_DELETE`, `_PATCH`, `_HEAD`, `_OPTIONS`, `_CONNECT`, `_UNKNOWN` |
| `path` | `cwist_sstring *` | path without the query, e.g. `/users/1` |
| `query` | `cwist_sstring *` | raw query string, e.g. `active=true` |
| `query_params` | `cwist_query_map *` | parsed query parameters, or `NULL` when the request has no query string ([Query Maps](Query-Maps)); `cwist_query_map_get()` accepts `NULL` and returns `NULL` |
| `path_params` | `cwist_query_map *` | `:param` captures, or `NULL` for routes without parameters |
| `version` | `cwist_sstring *` | e.g. `HTTP/1.1` |
| `headers` | `cwist_http_header_node *` | header list; read with `cwist_http_header_get()` |
| `body` | `cwist_sstring *` | request body (binary-safe; use `body->size`) |
| `content_length` | `size_t` | declared body length |
| `keep_alive` | `bool` | whether the connection stays open |
| `client_fd` | `int` | client socket (`-1` for in-memory dispatch) |
| `app`, `db` | `cwist_app *`, `cwist_db *` | owning app and its database |
| `stream_id` | `uint32_t` | HTTP/2 or HTTP/3 stream id, `0` for HTTP/1.1 |
| `endpoint_opts` | `cwist_endpoint_opt_t` | flags of the matched route |
| `flash`, `session`, `csrf_token` | | set by the flash, session and CSRF features |
| `upgraded` | `bool` | the handler took over the socket (WebSocket, SSE stream) |

Other fields (`private_data`, `arena`, `async_conn`, `https_conn`,
`h2_queue`, ...) are internal.

The client address is available as a string with
`cwist_get_client_ip_from_fd(req->client_fd)`, which returns a new
`cwist_sstring` (destroy it).

## The response

| Field | Default | Meaning |
|---|---|---|
| `status_code` | `200` | any integer is sent; unknown codes get no reason phrase |
| `headers` | empty | add with `cwist_http_header_add(&res->headers, ...)` |
| `body` | empty `cwist_sstring` | response body |
| `keep_alive` | from the request | set `false` to close after this response |

`Content-Length` and `Date` are added on send. Write the body with the
[SString](SString) functions, for example `cwist_sstring_assign()`,
`cwist_sstring_assign_len()` (binary-safe) and `cwist_sstring_append_len()`.

### Zero-copy bodies

```c
void cwist_http_response_set_body_ptr(cwist_http_response *res, const void *ptr, size_t len);
void cwist_http_response_set_body_ptr_managed(cwist_http_response *res, const void *ptr, size_t len,
                                              cwist_http_body_cleanup_fn cleanup, void *ctx);
```

The response points at your buffer instead of copying it. With the plain form
the buffer must stay valid until the response is sent; the managed form calls
`cleanup(ptr, len, ctx)` when the response is done with it.

### Files

```c
cwist_error_t cwist_http_response_send_file(cwist_http_response *res, const char *file_path,
                                            const char *content_type_hint, size_t *out_size);
```

Loads a file into the response and sets `Content-Type` from the extension
(the table includes modern types such as `.wasm` and `.mjs`), or from
`content_type_hint`. Files larger than `CWIST_HTTP_MAX_BODY_SIZE` are refused
with `-EFBIG` unless the route has `CWIST_ENDPOINT_FILE`, in which case
Linux, macOS and FreeBSD stream them with `sendfile(2)`. Returns `0` or a
negative errno (`-ENOENT`, `-EISDIR`, ...). `out_size`, when given, receives
the file size, which is enough to answer `HEAD`.

### Security headers

| Function | Description |
|---|---|
| `void cwist_http_response_add_security_headers(cwist_http_response *res)` | Adds hardening headers that are not already set: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, a restrictive `Content-Security-Policy`, `Cross-Origin-Resource-Policy: same-origin`, `Permissions-Policy` (camera, microphone, geolocation, payment, usb, interest-cohort denied) and `Cross-Origin-Opener-Policy: same-origin`. |
| `void cwist_http_response_add_hsts(cwist_http_response *res)` | Adds `Strict-Transport-Security: max-age=31536000; includeSubDomains`. Call it only on HTTPS responses (RFC 6797 section 7.2). |

A header you set before calling `add_security_headers()` is kept.

### HTTP/3 advertisement

`cwist_http_response_set_alt_svc(res, "h3=\":443\"; ma=86400")` adds an
`Alt-Svc` header so browsers can switch to HTTP/3. CWIST does not add it on
its own.

## Headers

| Function | Description |
|---|---|
| `cwist_error_t cwist_http_header_add(cwist_http_header_node **head, const char *key, const char *value)` | Prepend a header. Returns INT16 `-1` and adds nothing when `head` is `NULL` or the key or value contains CR or LF; check with `cwist_error_is_ok()`. |
| `char *cwist_http_header_get(cwist_http_header_node *head, const char *key)` | Case-insensitive lookup; `NULL` when absent. The string belongs to the list. |
| `size_t cwist_http_header_remove(cwist_http_header_node **head, const char *key)` | Remove every header with that name; returns the count. |
| `void cwist_http_header_free_all(cwist_http_header_node *head)` | Free a list you built yourself. |

## Status codes

`cwist_http_status_t` names every standard code (`CWIST_HTTP_OK`,
`CWIST_HTTP_NOT_FOUND`, `CWIST_HTTP_TOO_MANY_REQUESTS`, ...).
`cwist_http_status_reason(404)` returns `"Not Found"`, or `NULL` for an unknown
code.

## Limits and timeouts

| Constant | Value | Meaning |
|---|---|---|
| `CWIST_HTTP_MAX_HEADER_SIZE` | 8 KiB | header block limit (`431` beyond the read buffer) |
| `CWIST_HTTP_MAX_BODY_SIZE` | 10 MiB | in-memory body limit (`413` beyond it) |
| `CWIST_HTTP_READ_BUFFER_SIZE` | 16 KiB | per-connection read buffer |
| `CWIST_HTTP_TIMEOUT_MS` | 30 s | poll timeout for reads and synchronous sends |
| `CWIST_HTTP_HEADERS_TIMEOUT_MS` | 120 s | total budget to receive a header block |
| `CWIST_HTTP_BODY_IDLE_TIMEOUT_MS` | 60 s | body read aborts after this much silence |
| `CWIST_HTTPS_HANDSHAKE_TIMEOUT_MS` | 45 s | total TLS handshake budget |
| `CWIST_HTTP2_IDLE_TIMEOUT_MS` | 300 s | default HTTP/2 idle budget |
| `CWIST_HTTP_KEEP_ALIVE_TIMEOUT_SEC` | 15 s | default idle keep-alive timeout |

Malformed requests are answered before the connection closes: `400` for a bad
request line, Host or Content-Length/Transfer-Encoding rules, `431` for header
overflow, `413` for an oversized body, `501` for an unsupported transfer
coding and `417` for an unsupported `Expect` value. `Expect: 100-continue` is
supported, and chunked request bodies are decoded.

## Utilities

| Function | Description |
|---|---|
| `const char *cwist_http_method_to_string(cwist_http_method_t m)` | `"GET"`, `"POST"`, ... |
| `cwist_http_method_t cwist_http_string_to_method(const char *s)` | Parse a method name. |
| `void cwist_http_format_date(time_t t, char *buf, size_t len)` | Format an HTTP-date. |
| `time_t cwist_http_parse_date(const char *str)` | Parse an HTTP-date. |
| `cwist_http_request *cwist_http_parse_request_len(const char *buf, size_t len)` | Parse a request held in memory (binary-safe). |
| `int cwist_http_response_serialize(cwist_http_response *res, char **out, size_t *out_len)` | Serialize status line, headers and body into a new buffer (free with `cwist_free()`); fails for file-stream bodies. |
| `cwist_http_request *cwist_http_request_create(void)` / `cwist_http_response *cwist_http_response_create(void)` | Create objects yourself (tests, clients, `cwist_async_respond_with()`); destroy with the matching `_destroy`. |

`cwist_http_stringify_response()` serializes a response into a
`cwist_sstring`. A source comment marks it as deprecated and debug-only; use
`cwist_http_response_serialize()` instead.

## Low-level server pieces

The header also exposes the building blocks the app server is made of: socket
helpers (`cwist_make_socket_ipv4()`, `cwist_accept_socket()`,
`cwist_http_server_loop()`), a blocking framed reader
(`cwist_http_receive_request()`), the connection pool
(`cwist_http_pool_*`) and the reactor connection path
(`cwist_http_async_*`, `cwist_http_coalesce_*`). Applications built on
`cwist_app` do not need them. Two of them are useful for monitoring:

* `long cwist_http_continuation_shed_count(void)`: pipelined continuations
  dropped because a reactor queue was full (also `cwist_http_continuation_shed_total`
  in `/metrics`).
* `long cwist_http_inflight_count(void)`: live reactor connections.
