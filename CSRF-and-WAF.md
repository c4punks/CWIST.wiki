# CSRF and WAF

*Headers:* `<cwist/sys/app/csrf.h>`, `<cwist/sys/app/waf.h>`

## CSRF protection

`cwist_mw_csrf(app)` implements the double-submit cookie pattern: a 256-bit
token read from `/dev/urandom` (hex-encoded) and a constant-time comparison.

```c
#include <cwist/sys/app/csrf.h>

cwist_app_use(app, cwist_mw_csrf(app));

static void form(cwist_http_request *req, cwist_http_response *res) {
    char html[256];
    snprintf(html, sizeof html,
             "<form method=post action=/save>"
             "<input type=hidden name=_csrf value=\"%s\"><button>Save</button></form>",
             cwist_csrf_token(req));
    cwist_sstring_assign(res->body, html);
}
```

Behavior:

* Every response to a request without the cookie issues a `csrf_token`
  cookie: `Path=/`, 30 days, `SameSite=Strict`, `Secure` when the app uses
  TLS, and not `HttpOnly` (so scripts can read it for the header).
* Safe methods (`GET`, `HEAD`, `OPTIONS`) pass through.
* Unsafe methods must send the cookie's value in the `X-CSRF-Token` header, or
  as a `_csrf` or `csrf_token` field of a URL-encoded form body. Multipart
  bodies are not searched, so multipart forms must use the header. Query-string
  tokens are not accepted. A missing
  cookie or a mismatch answers `403 Forbidden` (`CSRF token missing` /
  `CSRF token invalid`).
* `const char *cwist_csrf_token(cwist_http_request *req)` returns the current
  token for rendering forms or a `<meta>` tag (`NULL` before the middleware
  ran). It is also in `req->csrf_token`.

For JavaScript clients, read the `csrf_token` cookie and send it as
`X-CSRF-Token`. Tutorial 11 has a complete example.

## WAF-lite

`cwist_mw_waf_lite()` screens the request path, query, body and header values
against a fixed signature set and answers `400 Bad Request`
(`Request rejected by WAF`) on a match. Matching is case-insensitive and runs
as one Aho-Corasick pass per input (O(n); about 10.7 million checks per
second measured).

Signatures: `<script`, `</script`, `javascript:`, `vbscript:`,
`union select`, `drop table`, `insert into`, `delete from`, ` or 1=1`,
` and 1=1`, `--`, `/*`, `*/`.

The list is short and generic, so it is a coarse filter, not a substitute for
parameterized queries and output escaping. Note the false positives: any body,
query or header containing `--`, `/*` or `*/` (CSS, Markdown, code snippets,
some date formats) is rejected. Apply it to routes whose inputs cannot
legitimately contain those sequences, or call `cwist_waf_is_safe()` on
specific fields instead.

| Function | Description |
|---|---|
| `cwist_middleware_func cwist_mw_waf_lite(void)` | The middleware. |
| `bool cwist_waf_is_safe(const char *input, size_t length)` | `true` when `input` matches no signature. |
| `char *cwist_sanitize_html(const char *input)` | HTML-escape a string for output; free with `cwist_free()`. |
