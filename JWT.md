# JWT

*Header:* `<cwist/security/jwt/jwt.h>`

HS256 (HMAC-SHA256) JSON Web Tokens: signing, verification, claim access, and
splitting tokens into sequenced chunks for transports with small frames. Only
HS256 is supported.

```c
#include <cwist/security/jwt/jwt.h>
#include <cwist/core/mem/alloc.h>

static const char *SECRET = "change-me";            /* load from configuration */

char *token CWIST_DEFER_FREE = cwist_jwt_sign("{\"sub\":\"42\",\"role\":\"admin\"}", SECRET, 3600);

cwist_jwt_claims *claims = cwist_jwt_verify(token, SECRET);
if (claims) {
    const char *sub = cwist_jwt_claims_get(claims, "sub");   /* "42" */
    cwist_jwt_claims_destroy(claims);
}
```

| Function | Description |
|---|---|
| `char *cwist_jwt_sign(const char *payload_json, const char *secret, long exp_seconds)` | Sign a payload. With `exp_seconds > 0`, `iat` and `exp` are added; with `0`, include `exp` yourself. Free the token with `cwist_free()`. `NULL` on error. |
| `cwist_jwt_claims *cwist_jwt_verify(const char *token, const char *secret)` | Check structure, signature and `exp` (when present). Returns claims or `NULL`; free with `cwist_jwt_claims_destroy()`. |
| `const char *cwist_jwt_claims_get(const cwist_jwt_claims *claims, const char *key)` | Claim value as a string, or `NULL`; valid until the claims are destroyed. |
| `void cwist_jwt_claims_destroy(cwist_jwt_claims *claims)` | Free claims (`NULL` is fine). |

## Middleware

`cwist_mw_jwt_auth(secret)` protects routes with Bearer tokens and exposes the
claims through `cwist_mw_jwt_get_claims(req)`; see
[Middleware](Middleware#jwt-claims).

## Sequenced chunks

A JWT can be too large for one UDP datagram, WebSocket frame or HTTP/2 DATA
frame. These helpers split it into [sequenced](Sequenced-Messages) chunks that
can arrive out of order:

| Function | Description |
|---|---|
| `cwist_jwt_chunk_t *cwist_jwt_split_chunks(const char *token, uint16_t chunk_payload_size, size_t *out_count)` | Split a token; free with `cwist_jwt_chunks_free()`. |
| `char *cwist_jwt_join_chunks(const cwist_jwt_chunk_t *chunks, size_t count)` | Reassemble (any order, duplicates ignored); free with `cwist_free()`. |
| `cwist_jwt_chunk_t *cwist_jwt_sign_chunks(payload_json, secret, exp_seconds, chunk_payload_size, &count)` | Sign and split in one call. |
| `cwist_jwt_claims *cwist_jwt_verify_chunks(chunks, count, secret)` | Reassemble and verify. |
| `void cwist_jwt_chunks_free(cwist_jwt_chunk_t *chunks, size_t count)` | Free chunks. |

Each chunk's `data` holds the 8-byte sequence header followed by part of the
token. The chunk header is not authenticated on its own; the token signature
is checked after reassembly. For authenticated fragments use
[`seq_auth`](Sequenced-Messages#authenticated-envelope).

Tutorial 7 and [`example/jwt`](https://github.com/c4punks/CWIST/tree/dev/example/jwt)
show complete programs.
