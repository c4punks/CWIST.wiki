# Configuration and Environment

CWIST has two kinds of configuration:

* **Runtime tuning variables** (`CWIST_*`) that the framework reads from the
  process environment. They need no code.
* **The configuration loader** (`cwist_config`), a small API for applications
  that want to read `.env` files and prefixed environment variables.

## Runtime tuning variables

Every variable below is read by the library itself. Values are parsed
strictly: a value that is not a valid number in range falls back to the
default. Most values are read once and cached, so set them before
`cwist_app_listen()`.

### Server model and processes

| Variable | Default | Effect |
|---|---|---|
| `CWIST_PROFILE` | `default` | Preset that fills in other variables (`performance`, `lowmem`, `lowlat`, `default`); see [Server Modes](Server-Modes#profiles). |
| `CWIST_C1M_MODE` | `1` | `1`/`true`: reactor (C1M). `0`/`false`: classic thread-per-connection pool. |
| `CWIST_WORKERS` | number of online CPU cores | Worker processes forked by `cwist_app_listen()`. `auto` means one per core; `1` serves without forking. |
| `CWIST_WORKER_THREADS` | derived from the core count | Handler threads per worker process. |
| `CWIST_FD_LIMIT_TARGET` | `1050000` | Open-file soft limit `cwist_app_listen()` tries to raise `RLIMIT_NOFILE` to. See [C1M File Limits](C1M-File-Limits). |
| `CWIST_MALLOC_ARENA_MAX` | unset | glibc only: calls `mallopt(M_ARENA_MAX, n)` before forking, so every worker inherits the cap. `1` was adopted after measurement (PR #35) and is set by the `performance` and `lowmem` profiles. |
| `CWIST_DRAIN_TIMEOUT` | `5` | Seconds to drain in-flight requests after a shutdown request (0 to 3600). |

### HTTP/1.1

| Variable | Default | Effect |
|---|---|---|
| `CWIST_HTTP_BATCH` | `16` | Pipelined requests dispatched per event-loop turn on the reactor (1 to 1024). |
| `CWIST_HTTP_YIELD_BATCH` | value of `CWIST_HTTP_BATCH` | Requests served before a connection yields back to the reactor queue. |
| `CWIST_HTTP_KEEP_ALIVE_TIMEOUT` | `15` | Seconds an idle keep-alive connection is kept. |
| `CWIST_USE_TCP_CORK` | `0` | Linux only: `1` enables `TCP_CORK` coalescing for cleartext HTTP/1.1 responses. |
| `CWIST_TCP_CORK_BURST` | 256 KiB | Cork burst size in bytes (minimum 16384) when `CWIST_USE_TCP_CORK=1`. |
| `CWIST_POOL_PREWARM` | thread count | Classic pool: threads started up front before a connection ramp. |
| `CWIST_POOL_IDLE_TIMEOUT_MS` | `2000` | Classic pool: how long an idle pool thread waits for work. |

### Reactor

| Variable | Default | Effect |
|---|---|---|
| `CWIST_REACTOR_BACKEND` | io_uring | `epoll` forces the epoll backend on Linux (for A/B comparisons). |
| `CWIST_RX_URING` | `1` | `0` restores the POLL_ADD + recv receive path instead of `IORING_OP_RECV`. |
| `CWIST_REACTOR_DRAIN_CHUNK` | `64` (`8` under every profile, including the default) | Completions drained per chunk inside one io_uring batch, so deferred completions interleave with new work. See [Cooperative Queuing](Perf-Cooperative-Queuing). |
| `CWIST_REACTOR_CQ_GRACE_NS` | `20000` | Nanoseconds the reactor spins on its completion ring (userspace, no syscall) before entering the kernel wait, so completions that land during a batch share one wake. `0` disables the spin. |
| `CWIST_REACTOR_ROUND_BUDGET_US` | `2000` | Microseconds after which a long io_uring dispatch round flushes parked re-arms to the kernel early (checked every 64 callbacks) instead of at round end. Bounds the arm-to-dispatch tail; `0` disables it. |
| `CWIST_LATENCY_PROBE` | `0` | `1` records arm-to-dispatch and callback-time histograms per reactor. |
| `CWIST_ASYNC_DEBUG` | unset | Any value logs rare reactor and async-path failures (rearm, submit, SQ full) to stderr. |

### TLS (HTTPS)

| Variable | Default | Effect |
|---|---|---|
| `CWIST_HTTPS_HS_SHARDS` | handler thread count, clamped to 4..16 | Handshake shepherd threads (1 to 16). One shard is a measured bottleneck; four or more saturate. |
| `CWIST_HTTPS_PARK` | `1` | `0` disables parking idle TLS connections in the shared epoll set (parking is also off under full GC). |
| `CWIST_HTTPS_IDLE_TIMEOUT_MS` | `30000` | Idle budget for a parked HTTP/1.1 TLS connection. |

### HTTP/2

| Variable | Default | Effect |
|---|---|---|
| `CWIST_HTTP2_IDLE_TIMEOUT_MS` | `300000` | Idle timeout of an HTTP/2 connection. |
| `CWIST_HTTP2_GOAWAY_GRACE_MS` | `2000` | Grace period after GOAWAY before the connection closes. |
| `CWIST_HTTP2_MAX_RST_BURST` | `100` | Token-bucket burst for client RST_STREAM (rapid-reset defense). |
| `CWIST_HTTP2_MAX_RST_RATE` | `100` | RST_STREAM tokens refilled per second. |
| `CWIST_H2_BATCH_BYTES` | 64 KiB | Output batching threshold in bytes (minimum 4096). |

### HTTP/3 and WebSocket

| Variable | Default | Effect |
|---|---|---|
| `CWIST_H3_DEBUG` | unset | Any value routes lsquic engine/connection logs to stderr, which makes CONNECTION_CLOSE codes visible. |
| `CWIST_H3_NO_GSO` | unset | `1` disables UDP GSO batching on Linux. |
| `CWIST_WS_ASYNC_IDLE_TIMEOUT_SEC` | `300` | Idle timeout of a reactor-driven WebSocket connection; `0` disables it. |

The repository README lists `CWIST_WORKERS` with a default of `1`; the code
defaults to one worker per online core, as shown above.

## The configuration loader

*Header:* `<cwist/sys/app/config.h>`

```c
cwist_config *cfg = cwist_config_create();
cwist_config_load_file(cfg, ".env");      /* KEY=value lines */
cwist_config_load_env(cfg, "MYAPP_");     /* every MYAPP_* environment variable */

const char *db_url = cwist_config_get(cfg, "DATABASE_URL");      /* NULL if unset */
int workers        = cwist_config_get_int(cfg, "WORKERS", 4);    /* default 4 */
bool debug         = cwist_config_get_bool(cfg, "DEBUG", false);
cwist_config_set(cfg, "MODE", "test");

cwist_config_destroy(cfg);
```

| Function | Description |
|---|---|
| `cwist_config *cwist_config_create(void)` | Create an empty configuration. |
| `void cwist_config_destroy(cwist_config *cfg)` | Free it and every stored string. |
| `void cwist_config_load_file(cwist_config *cfg, const char *path)` | Load `KEY=value` lines from a file. |
| `void cwist_config_load_env(cwist_config *cfg, const char *prefix)` | Load every environment variable whose name starts with `prefix`; keys keep the prefix. |
| `const char *cwist_config_get(cwist_config *cfg, const char *key)` | Value or `NULL`; owned by `cfg`. |
| `int cwist_config_get_int(cwist_config *cfg, const char *key, int default_val)` | Integer value or the default. |
| `bool cwist_config_get_bool(cwist_config *cfg, const char *key, bool default_val)` | Boolean value or the default. |
| `void cwist_config_set(cwist_config *cfg, const char *key, const char *value)` | Set or replace a value (copied). |

`.env` format:

```bash
# Lines starting with # are comments
PORT=8080
DATABASE_URL="sqlite3:data.db"
DEBUG=true
```

Keys and values are separated by `=`, values may be double-quoted, and
whitespace around keys and values is trimmed.

Some examples (for instance `example/othello-web`) also read the standard
`PORT` variable when no port is given; that is example code, not a framework
variable.
