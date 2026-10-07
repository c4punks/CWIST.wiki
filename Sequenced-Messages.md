# Sequenced Messages

*Headers:* `<cwist/core/seq/seq.h>`, `<cwist/core/seq/seq_auth.h>`

`seq` splits a payload into numbered chunks and reassembles them even when
they arrive out of order or duplicated, and reports exactly which chunks are
missing so a transport can ask for retransmission. The WebSocket
(`cwist_websocket_send_sequenced`) and JWT chunk helpers use it.

## Wire format

Every chunk starts with an 8-byte big-endian header:

| Field | Type | Meaning |
|---|---|---|
| `seq` | `uint16` | 1-based chunk number |
| `total` | `uint16` | number of chunks |
| `payload_len` | `uint16` | bytes in this chunk |
| `chunk_size` | `uint16` | payload bytes in a full chunk |

## Splitting and reassembling

```c
#include <cwist/core/seq/seq.h>

cwist_seq_message_t msg;
if (cwist_seq_split(data, len, CWIST_SEQ_DEFAULT_CHUNK_PAYLOAD, &msg)) {
    for (size_t i = 0; i < msg.count; i++) send_somehow(msg.chunks[i], msg.chunk_lens[i]);
    cwist_seq_message_free(&msg);
}

/* receiver */
cwist_seq_assembler_t *a = cwist_seq_assembler_create_limited(1 << 20);   /* 1 MiB cap */
cwist_seq_chunk_t c;
if (cwist_seq_chunk_parse(buf, n, &c)) cwist_seq_assembler_feed(a, &c);
if (cwist_seq_assembler_is_complete(a)) {
    const uint8_t *out; size_t out_len;
    cwist_seq_assembler_get_data(a, &out, &out_len);      /* borrowed until reset/destroy */
} else {
    uint16_t missing[32];
    size_t n_missing = cwist_seq_assembler_recovery_targets(a, missing, 32);
    /* request retransmission of missing[0..min(n_missing, 32)) */
}
cwist_seq_assembler_destroy(a);
```

| Function | Description |
|---|---|
| `bool cwist_seq_split(const uint8_t *data, size_t len, uint16_t chunk_payload_size, cwist_seq_message_t *out)` | Split; free with `cwist_seq_message_free()`. |
| `bool cwist_seq_chunk_parse(const uint8_t *data, size_t len, cwist_seq_chunk_t *out)` | Parse one chunk (payload is borrowed). |
| `void cwist_seq_chunk_build_header(uint8_t out[8], seq, total, payload_len, chunk_size)` | Write a header. |
| `cwist_seq_assembler_create()` / `_create_limited(max_data_len)` | Assembler; use the limited form for network input (rejects layouts larger than the limit before allocating). |
| `bool cwist_seq_assembler_feed(a, &chunk)` | Add a chunk; duplicates are accepted and ignored, invalid sequence pairs rejected. |
| `bool cwist_seq_assembler_is_complete(a)` | All chunks present. |
| `size_t cwist_seq_assembler_recovery_targets(a, out, cap)` | Missing chunk numbers (returns the total count even when `out` is small). |
| `bool cwist_seq_assembler_get_data(a, &data, &len)` | Borrow the reassembled payload. |
| `cwist_seq_assembler_reset(a)` / `_destroy(a)` | Reuse or free. |

Hard limits for network-facing reassembly: `CWIST_SEQ_MAX_CHUNKS` (8192) and
`CWIST_SEQ_MAX_REASSEMBLED_SIZE` (64 MiB), applied even to assemblers created
without an explicit limit.

## Authenticated envelope

The 8-byte header has no cryptographic protection. `seq_auth` is an opt-in v2
envelope that authenticates every fragment with HMAC-SHA-256, binds it to a
session, and rejects replays with bounded nonce and message-id windows.

```c
#include <cwist/core/seq/seq_auth.h>

cwist_seq_auth_context_t *ctx = cwist_seq_auth_context_create(key32, session_id16, 1024);

uint8_t msg_id[16], nonce[12];
cwist_seq_auth_random(msg_id, sizeof msg_id);
cwist_seq_auth_random(nonce, sizeof nonce);          /* fresh nonce per (re)transmission */
uint8_t *wire; size_t wire_len;
cwist_seq_auth_wrap(ctx, msg_id, nonce, chunk, chunk_len, &wire, &wire_len);

/* receiver */
cwist_seq_auth_metadata_t meta; cwist_seq_chunk_t c;
if (cwist_seq_auth_unwrap(ctx, wire, wire_len, &meta, &c)) { /* feed c to an assembler */ }
/* once the whole message was handled: */
cwist_seq_auth_mark_complete(ctx, meta.message_id);
cwist_seq_auth_context_destroy(ctx);
```

| Function | Description |
|---|---|
| `cwist_seq_auth_context_create(key[32], session_id[16], replay_window)` / `_destroy` | Context with a per-session key. |
| `bool cwist_seq_auth_random(uint8_t *out, size_t len)` | Random message ids and nonces. |
| `bool cwist_seq_auth_wrap(ctx, message_id, nonce, chunk, chunk_len, &out, &out_len)` | Wrap a `cwist_seq_split()` chunk; you own `*out`. |
| `bool cwist_seq_auth_unwrap(ctx, data, len, &metadata, &chunk)` | Verify, parse and consume an envelope; a reused nonce or a completed message id is rejected. |
| `void cwist_seq_auth_mark_complete(ctx, message_id)` | Mark a message id as handled so it cannot be replayed. |

Header size: `CWIST_SEQ_AUTH_HEADER_SIZE` (8 + 16 message id + 12 nonce + 16
tag = 52 bytes).
