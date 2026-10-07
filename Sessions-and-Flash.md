# Sessions and Flash

*Headers:* `<cwist/net/http/session.h>`, `<cwist/sys/session/flash.h>`,
`<cwist/net/http/cookie.h>` ([Cookies](Cookies))

## Signed cookie sessions

Sessions are stored client-side in one cookie: the key/value pairs as JSON,
base64-encoded, followed by a base64 HMAC-SHA256 signature
(`payload.signature`). The server keeps no session state, so sessions work
across worker processes without shared storage. The content is **signed, not
encrypted**: clients can read it but cannot change it. Do not store secrets in
it.

```c
#include <cwist/net/http/session.h>

cwist_app_use_session(app, getenv("SESSION_SECRET"));   /* NULL generates a random secret */
cwist_app_set_session_max_age(app, 7 * 24 * 3600);
cwist_app_use(app, cwist_mw_session(app));

static void login(cwist_http_request *req, cwist_http_response *res) {
    cwist_session_t *s = req->session;                   /* set by the middleware */
    cwist_session_set(s, "user_id", "42");
    cwist_sstring_assign(res->body, "logged in");
}

static void logout(cwist_http_request *req, cwist_http_response *res) {
    cwist_session_invalidate(req->session);              /* clears the cookie on commit */
    (void)res;
}
```

| Function | Description |
|---|---|
| `int cwist_app_use_session(cwist_app *app, const char *secret)` | Enable sessions with a signing secret (copied; 32+ bytes recommended). `NULL` generates a random secret, which differs between processes and restarts. Returns `0` or `-1`. |
| `void cwist_app_set_session_name(cwist_app *app, const char *name)` | Cookie name (default `cwist_session`). |
| `void cwist_app_set_session_max_age(cwist_app *app, int seconds)` | Cookie `Max-Age` (default 86400). |
| `cwist_middleware_func cwist_mw_session(cwist_app *app)` | Load the session into `req->session` before the handler and commit it after. |
| `cwist_session_t *cwist_session_start(cwist_app *app, cwist_http_request *req, cwist_http_response *res)` | Load or create a session without the middleware. |
| `const char *cwist_session_get(cwist_session_t *s, const char *key)` | Value or `NULL`. |
| `int cwist_session_set(cwist_session_t *s, const char *key, const char *value)` | Set a value (copied). |
| `void cwist_session_delete(cwist_session_t *s, const char *key)` | Remove a key. |
| `int cwist_session_commit(cwist_session_t *s, cwist_http_response *res)` | Write the cookie (only when the session changed). The middleware does this for you. |
| `void cwist_session_invalidate(cwist_session_t *s)` | Delete the cookie on commit. |
| `void cwist_session_destroy(cwist_session_t *s)` | Free a session you started yourself. |

The cookie is written with `Path=/`, `HttpOnly` and `SameSite=Lax`. It is not
marked `Secure`; serve the app over HTTPS so the cookie is not sent in clear
text. With a generated secret, every worker process signs with a different key,
so set an explicit secret when `CWIST_WORKERS` is above 1.

On WASM builds the signature uses the header-only SHA-256/HMAC in
`<cwist/core/crypto/sha256.h>` instead of BoringSSL.

## Flash messages

```c
#include <cwist/sys/session/flash.h>

cwist_flash_set(req, "notice", "Saved");
const char *n = cwist_flash_get(req, "notice");      /* read and consume */
const char *p = cwist_flash_peek(req, "notice");     /* read without consuming */
char *all = cwist_flash_pop_all_json(req);           /* {"notice":"Saved"}; free with cwist_free() */
```

Flash messages live in `req->flash` for the current request only; nothing is
stored in a cookie or session. To show a message after a redirect, store it
in the session and move it into the flash map on the next request.

| Function | Description |
|---|---|
| `void cwist_flash_set(cwist_http_request *req, const char *key, const char *value)` | Set a message. |
| `const char *cwist_flash_get(cwist_http_request *req, const char *key)` | Read and consume. |
| `const char *cwist_flash_peek(cwist_http_request *req, const char *key)` | Read without consuming. |
| `char *cwist_flash_pop_all_json(cwist_http_request *req)` | All messages as a JSON object, or `NULL` when empty. Free with `cwist_free()`. |

## Request-scoped arenas

`<cwist/sys/session/session_manager.h>` provides a small linear arena
(`session_arena_init`, `_alloc`, `_reset`) over a caller-owned buffer, and
reference-counted shared payloads (`session_shared_alloc`, `_inc`, `_dec`) for
data shared between requests. They are building blocks; the cookie session
above does not need them.
