# Redis

*Header:* `<cwist/net/redis/cwist_redis.h>` (also `<cwist/redis.h>`)

A small in-tree Redis client speaking RESP2, with a connection pool and
pub/sub. No external hiredis dependency.

```c
#include <cwist/net/redis/cwist_redis.h>
#include <cwist/core/mem/alloc.h>

cwist_redis_t *r = cwist_redis_connect("127.0.0.1", 6379);
cwist_redis_set(r, "greeting", "hello");
char *v = NULL;
cwist_redis_get(r, "greeting", &v);      /* "hello"; free with cwist_free() */
cwist_free(v);
cwist_redis_close(r);
```

## Single connection

| Function | Description |
|---|---|
| `cwist_redis_t *cwist_redis_connect(const char *host, int port)` / `void cwist_redis_close(cwist_redis_t *r)` | Open and close a TCP connection. |
| `cwist_error_t cwist_redis_auth(r, username, password)` | `AUTH` (sent in clear text; see below). |
| `cwist_error_t cwist_redis_select(r, database)` | `SELECT` a logical database. |
| `cwist_redis_get`, `_set`, `_setex`, `_del`, `_expire`, `_publish` | Convenience commands; `get` returns a copy to free with `cwist_free()`. |
| `cwist_error_t cwist_redis_command(r, "GET foo", &out)` | Raw space-separated command; a string reply is copied into `out`. |
| `cwist_error_t cwist_redis_command_argv(r, argc, argv, argv_lens, &out, &out_len)` | Binary-safe command with explicit arguments; the reply may contain NUL bytes. |
| `cwist_error_t cwist_redis_command_argv_reply(r, argc, argv, argv_lens, &reply)` | Full parsed reply tree (needed for array replies such as `XREADGROUP`); free with `cwist_redis_reply_free()`. On a Redis `-ERR` the tree describes the error and the call reports failure. |
| `cwist_error_t cwist_redis_subscribe(r, channels, cb, ctx)` | Subscribe on a dedicated connection; blocks and calls `cb(channel, message, ctx)` per message. Run it on its own thread and stop it by closing the connection from another thread. |

`cwist_redis_reply_t` has `type` (`'+'`, `'-'`, `':'`, `'$'`, `'*'`), `str` and
`len` (always NUL-terminated), `integer`, and `element`/`elements` for arrays.
The reply tree is supported since v3.8.

## Pool

```c
cwist_app_use_redis(app, "127.0.0.1", 6379, 8);
cwist_redis_pool_t *pool = cwist_app_get_redis_pool(app);
cwist_redis_pool_setex(pool, "session:42", "{...}", 3600);
```

| Function | Description |
|---|---|
| `cwist_redis_pool_t *cwist_redis_pool_create(host, port, max_conns)` / `void cwist_redis_pool_destroy(pool)` | Pool lifecycle. |
| `cwist_redis_pool_get`, `_set`, `_setex`, `_del`, `_publish`, `_command_argv` | The same commands on a pooled connection. |

## Security

RESP is not encrypted, so `AUTH` credentials and data cross the network in
clear text. Use loopback, a trusted private network, or a TLS tunnel
(stunnel, spiped, or a TLS-terminating proxy) in front of Redis.

The [Durable Job Queue](Durable-Job-Queue) has a Redis Streams backend built
on this client.
