# Big Dumb Reply Cache

*Header:* `<cwist/sys/app/big_dumb_reply.h>`

Big Dumb Reply (BDR) is a cache of complete serialized HTTP responses
(status line, headers and body) keyed by method and path. It is "dumb" on
purpose: it does not look at headers, cookies or authorization, so it is only
correct for responses that are the same for every client.

The read and learn paths are lock-free: entries are published with
compare-and-swap, blobs are swapped atomically, and replaced blobs are
reclaimed with libttak epoch-based reclamation, so a reader never sees freed
memory. A mutex only serializes the janitor (expiry, trimming, disk spill).

## Using a BDR context directly

```c
cwist_bdr_t *bdr = cwist_bdr_create();
cwist_bdr_set_limits(bdr, 16 * 1024 * 1024, 60, 0);   /* 16 MiB, 60 s TTL */

cwist_bdr_put_fixed(bdr, "GET", "/hello", wire, wire_len);   /* stable immediately */

size_t len;
bdr_blob_t *pin;
const void *hit = cwist_bdr_get_pinned(bdr, "GET", "/hello", &len, &pin);
if (hit) {
    /* write hit[0..len) to the socket */
    cwist_bdr_unpin(pin);
}
cwist_bdr_destroy(bdr);
```

| Function | Description |
|---|---|
| `cwist_bdr_t *cwist_bdr_create(void)` / `void cwist_bdr_destroy(cwist_bdr_t *bdr)` | Lifecycle. |
| `void cwist_bdr_put(bdr, method, path, data, len)` | Learn a response; it is served once it proves stable. |
| `void cwist_bdr_put_fixed(bdr, method, path, data, len)` | Cache a response that is stable from the first request. |
| `void cwist_bdr_put_revalidatable(bdr, method, path, data, len, fn, arg)` | Like `put_fixed`, plus a hook run on every hit. When it reports a change, the new buffer it returns is published with one pointer swap (no copy) and the old blob is retired. |
| `const void *cwist_bdr_get_pinned(bdr, method, path, &len, &pin)` | Look up and pin the blob until `cwist_bdr_unpin(pin)`. Only `GET` is cached. |
| `const void *cwist_bdr_get_pinned_cursor(bdr, method, path, path_len, &len, &pin, &cursor)` | Same, with a per-connection cursor that skips hashing when a keep-alive client repeats the last path. |
| `void *cwist_bdr_copy_get(bdr, method, path, &len)` | Copy of a stable response (free with `cwist_free()`). |
| `const void *cwist_bdr_get(bdr, method, path, &len)` | Unpinned lookup kept for compatibility; the pointer is not protected against replacement. Prefer `get_pinned`. |
| `void cwist_bdr_set_limits(bdr, max_bytes, max_entry_age_sec, revalidate_hits)` | Byte cap (default 32 MiB), entry TTL, and forced relearn after N hits (`0` / `<= 0` keep the defaults). |

```c
typedef bool (*cwist_bdr_revalidate_fn)(void *arg, void **out_data, size_t *out_len,
                                        void (**out_free)(void *));
```

Return `false` to keep the cached blob, or `true` with a new buffer, its
length, and its releaser (`NULL` means `cwist_free`).

When the system runs low on memory, the cache can fall back to a SQLite file
on disk.

## The app's BDR context

Each `cwist_app` has a BDR context; `cwist_app_configure_bdr(app, max_bytes,
max_entry_age_sec, revalidate_hits)` sets its guard rails. Deferred responses
are never cached. On `dev`, HTTP dispatch does not replay app-level cached
responses for `CWIST_ENDPOINT_FIXED` routes; the release adds a restricted
public cache behind `CWIST_ENDPOINT_PUBLIC_FIXED`. See
[FIXED Endpoint Cache](FIXED-Endpoint-Cache) and
[ADR-0001](ADR-0001-Public-Fixed-Response-Cache).

Tutorial 25 and [`example/rps-showcase`](https://github.com/c4punks/CWIST/tree/dev/example/rps-showcase)
use BDR directly.
