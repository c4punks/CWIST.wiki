# Reactor and I/O

*Headers:* `<cwist/sys/io/reactor.h>`, `<cwist/sys/io/cwist_io.h>`,
`<cwist/sys/sys_info.h>`

The reactor is the event loop under the default server mode (see
[Server Modes](Server-Modes)). It is also a public API: WebRTC contexts,
GraphQL subscriptions and the reactor WebSocket path attach to reactors, and
you can run your own.

Backends: io_uring on Linux (raw syscalls, one-shot `POLL_ADD`, optional
`RECV` staging), epoll when io_uring is unavailable or
`CWIST_REACTOR_BACKEND=epoll`, kqueue on macOS and FreeBSD.

## Watching file descriptors

```c
typedef void (*cwist_reactor_cb_t)(int fd, void *ctx);

static void on_readable(int fd, void *payload) {
    struct my_state *st = payload;          /* points at the reactor's copy */
    char buf[512];
    ssize_t n = read(fd, buf, sizeof buf);
    ...
    cwist_reactor_add(st->reactor, fd, on_readable, st, sizeof *st);   /* re-arm (one-shot) */
}

cwist_reactor_t *r = cwist_reactor_create();
struct my_state st = {.reactor = r};
cwist_reactor_add(r, fd, on_readable, &st, sizeof st);
cwist_reactor_run(r);          /* blocks until cwist_reactor_stop() */
cwist_reactor_destroy(r);
```

| Function | Description |
|---|---|
| `cwist_reactor_t *cwist_reactor_create(void)` / `void cwist_reactor_destroy(cwist_reactor_t *r)` | Lifecycle. |
| `bool cwist_reactor_add(r, fd, cb, payload, payload_size)` | One-shot read-readiness watch. The payload (up to `CWIST_REACTOR_PAYLOAD_SIZE` = 64 bytes) is copied into a zeroed slot and passed to `cb`, so it may live on your stack. |
| `bool cwist_reactor_add_out(r, fd, cb, payload, size)` | One-shot write-readiness watch. |
| `bool cwist_reactor_mod(r, fd, cb, payload, size)` / `bool cwist_reactor_del(r, fd)` | Change or remove a watch. |
| `void cwist_reactor_run(r)` / `void cwist_reactor_stop(r)` | Run the loop on the calling thread; stop it. |

Watches are one-shot: re-arm from the callback to keep watching.

## Posting work from other threads

```c
typedef struct cwist_reactor_post {
    struct cwist_reactor_post *next;
    void (*cb)(void *ctx);
    void *ctx;
} cwist_reactor_post_t;

bool cwist_reactor_post(cwist_reactor_t *r, cwist_reactor_post_t *node);
```

Any thread can post a node; the reactor's thread runs `node->cb(node->ctx)`.
Nodes are pushed onto a lock-free stack and the run thread is woken through an
eventfd (Linux) or a pipe. The node is yours (embed it in the object it
belongs to) and can be reused after its callback ran. Deferred HTTP responses
use this to complete on the connection's owner thread.

## Timers

```c
cwist_reactor_timer_t t;
cwist_reactor_timer_init(&t, on_timeout, ctx);
cwist_reactor_timer_arm(r, &t, 500 * 1000);       /* fire once after 500 ms (microseconds) */
cwist_reactor_timer_cancel(r, &t);
bool armed = cwist_reactor_timer_armed(&t);
```

One-shot timers in a min-heap; the poll wait shortens to the earliest
deadline, and a reactor without armed timers never wakes for them. Arm,
cancel and the callback run on the reactor thread (re-arming from the callback
is fine); other threads reach a timer through `cwist_reactor_post()`.

## Job queue

`cwist_io_queue` is the lock-free job queue behind the
[Scheduler](Scheduler#the-job-queue-underneath).

## System information

| Function | Description |
|---|---|
| `uint64_t cwist_get_available_ram(void)` | Free plus reclaimable RAM in bytes (`/proc/meminfo` on Linux, `sysctl` on BSD/macOS), `0` if unknown. |
| `bool cwist_is_ram_critical(uint64_t threshold_bytes)` | Whether available RAM is below the threshold. |

`get_cpu_cores()` and `get_optimal_thread_count()` (in `http.h`) report the
core count and the default handler thread count.

Measurement notes on the reactor: [HTTP Reactor Fairness](Perf-HTTP-Reactor-Fairness),
[Cooperative Queuing](Perf-Cooperative-Queuing),
[Reactor Wakeup Regression](Perf-Reactor-Wakeup-Regression).
