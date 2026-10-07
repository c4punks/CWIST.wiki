# gRPC Client

*Headers:* `<cwist/net/grpc/grpc_channel.h>` (channels: resolution, load
balancing, retries), `<cwist/net/grpc/grpc_client.h>` (single connection)

## Channels

A channel resolves a target into backend addresses, keeps one lazily connected
subchannel per address, picks one per call with a load-balancing policy, and
retries failed calls according to gRFC A6.

```c
#include <cwist/net/grpc/grpc_channel.h>

cwist_grpc_retry_policy retry = {
    .max_attempts = 4,
    .initial_backoff_ms = 100,
    .max_backoff_ms = 2000,
    .backoff_multiplier = 2.0,
    .retryable_status_mask = CWIST_GRPC_STATUS_BIT(CWIST_GRPC_UNAVAILABLE),
};
cwist_grpc_channel_options opts = {
    .lb_policy = CWIST_GRPC_LB_ROUND_ROBIN,
    .retry_policy = &retry,
};
cwist_grpc_channel *ch = cwist_grpc_channel_connect("dns:///greeter.internal:50051", &opts);

uint8_t *reply = NULL; size_t reply_len = 0; char *msg = NULL;
cwist_grpc_status_t st = cwist_grpc_channel_unary(ch, "/helloworld.Greeter/SayHello",
                                                  req_bytes, req_len, 2000,
                                                  &reply, &reply_len, &msg);
/* use reply ... then free reply and msg (cwist_free) */
cwist_grpc_channel_close(ch);
```

### Targets

| Form | Meaning |
|---|---|
| `dns:[//authority/]host[:port]` | default scheme; every resolved address is used; default port 443 |
| `ipv4:addr[:port][,addr[:port]...]` | literal IPv4 list |
| `ipv6:addr[:port][,...]` | literal IPv6 list (`[]` around an address with a port) |
| `host[:port]` | same as `dns:` |

`unix:`, `vsock:` and other schemes are not implemented; `connect` returns
`NULL` for them, for invalid targets and when nothing resolves.

### Options (`cwist_grpc_channel_options`)

| Field | Default | Meaning |
|---|---|---|
| `authority` | target host:port | `:authority` header |
| `use_tls`, `verify_peer` | `0`, `1` | TLS with ALPN `h2` and certificate verification |
| `connect_timeout_ms` | 10000 | per-subchannel connect timeout |
| `lb_policy` | `CWIST_GRPC_LB_PICK_FIRST` | `pick_first` sticks to the connected address and fails over in resolver order; `round_robin` connects every address and rotates READY subchannels per call |
| `retry_policy` | `NULL` (no retries) | gRFC A6 retry policy |
| `retry_throttle` | `NULL` | token bucket (`max_tokens`, `token_ratio`) |
| `per_rpc_buffer_limit` | 256 KiB | larger requests are sent but never retried |
| `wait_for_ready` | `0` | `0` fails fast with `UNAVAILABLE` while no subchannel is READY; `1` waits until the deadline |

Subchannel reconnects back off per the gRPC connection-backoff spec: 1 s
initial, x1.6, 120 s cap, +/-0.2 jitter, reset after a completed SETTINGS
handshake. `cwist_grpc_channel_get_state()` reports the aggregate state
(`IDLE`, `CONNECTING`, `READY`, `TRANSIENT_FAILURE`, `SHUTDOWN`).

### Retries (gRFC A6)

* `max_attempts` counts the original call and is capped at 5. The n-th retry
  waits `min(initial * multiplier^(n-1), max) * random(0.8, 1.2)`.
* The call deadline (`timeout_ms`) covers all attempts; each attempt sends the
  remaining time as `grpc-timeout` and retries carry
  `grpc-previous-rpc-attempts`.
* Response headers commit the call: no retry after the server started
  answering. Trailers-Only failures stay retryable.
* Transparent retries (not counted against `max_attempts` or the throttle):
  calls that never left the client, and calls the server refused before
  application logic (`RST_STREAM REFUSED_STREAM`, or GOAWAY with a lower
  last-stream-id).
* Server pushback `grpc-retry-pushback-ms >= 0` delays the retry by exactly
  that much; a negative or invalid value stops retrying.
* Throttling: retries need `token_count > max_tokens / 2`; failures cost one
  token, successes refund `token_ratio`.

### Service config

`cwist_grpc_channel_apply_service_config_json(ch, json)` applies a JSON
service config subset: `loadBalancingConfig` (first supported policy wins),
the older `loadBalancingPolicy` string, `methodConfig` (`name`, `retryPolicy`,
`waitForReady`, `timeout`) and `retryThrottling`, validated by the gRFC A6
rules. Returns `-1` and leaves the channel unchanged on invalid input.

### Calls

| Function | Description |
|---|---|
| `cwist_grpc_channel_call *cwist_grpc_channel_call_start(ch, method, request, request_len, timeout_ms)` | Start a call (unary or server-streaming). The returned call is committed or final. |
| `int cwist_grpc_channel_call_recv(call, &msg)` | Next response message: `1`, `0` at end, `-1` on error. |
| `cwist_grpc_status_t cwist_grpc_channel_call_finish(call, &message)` | Wait for the trailers and return the status. |
| `void cwist_grpc_channel_call_cancel(call)` / `_destroy(call)` | Cancel and free. |
| `uint32_t cwist_grpc_channel_call_attempts(call)` | Attempts made (transparent retries excluded). |
| `cwist_grpc_status_t cwist_grpc_channel_unary(ch, method, request, len, timeout_ms, &response, &response_len, &status_message)` | Unary convenience wrapper; `response` and `status_message` are owned copies for the caller to free. |

## Single-connection client

`cwist_grpc_client` is the underlying HTTP/2 client: one connection (h2c or
TLS with ALPN `h2`), one active call at a time.

```c
cwist_grpc_client_options o = {.use_tls = 0};
cwist_grpc_client *c = cwist_grpc_client_connect("127.0.0.1", 50051, &o);
cwist_grpc_call *call = cwist_grpc_call_start(c, "/helloworld.Greeter/SayHello", req, req_len, 1000);
cwist_grpc_message m;
while (cwist_grpc_call_recv(call, &m) == 1) { /* m.data, m.len */ }
const char *message = NULL;
cwist_grpc_status_t st = cwist_grpc_call_finish(call, &message);
cwist_grpc_call_destroy(call);
cwist_grpc_client_close(c);
```

| Function | Description |
|---|---|
| `cwist_grpc_client_connect(host, port, options)` | Connect and complete the HTTP/2 handshake; `NULL` on failure. Options: `authority`, `use_tls`, `verify_peer`, `connect_timeout_ms`, `tls_server_name`. |
| `cwist_grpc_call_start(client, method, request, len, timeout_ms)` | Send one request message with END_STREAM (unary and server streaming). Fails while another call is open. The timeout is sent as `grpc-timeout` and enforced locally (`DEADLINE_EXCEEDED`). |
| `cwist_grpc_call_recv`, `_finish`, `_cancel`, `_destroy` | As for channel calls. |
| `cwist_grpc_call_status(call)` | Last known status without waiting. |
| `cwist_grpc_call_await_headers`, `_committed`, `_refused`, `_retry_pushback_ms`, `cwist_grpc_client_dead` | Primitives the channel's retry engine uses. |

Tests: `tests/test_grpc_channel.c` (load balancing, retries, pushback,
throttling, deadlines, service config, GOAWAY transparent retries) and
`tests/test_grpc_client.c`.
