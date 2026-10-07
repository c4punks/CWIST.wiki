# Async Handlers

*Header:* `<cwist/net/http/async.h>`

A handler that cannot answer right away (it waits for a database, another
service, a NATS reply, a background job) can **defer** the response, return
immediately, and complete the exchange later from any thread. The reactor
thread is never blocked while the work runs.

```c
#include <cwist/app.h>
#include <cwist/net/http/async.h>

static void slow_job(void *arg) {               /* runs on a scheduler thread */
    cwist_async *a = arg;
    const char body[] = "{\"result\":42}";
    cwist_async_respond(a, CWIST_HTTP_OK, "application/json", body, sizeof body - 1);
    cwist_async_release(a);
}

static void handler(cwist_http_request *req, cwist_http_response *res) {
    cwist_async *a = cwist_async_defer(req, res);
    if (!a) return;                              /* allocation failed: res is sent as is */
    cwist_async_set_timeout(a, 5000);            /* 504 if nothing answers in 5 s */
    cwist_async_retain(a);                       /* reference for the producer */
    if (!cwist_scheduler_submit(cwist_app_get_scheduler(req->app), slow_job, a)) {
        cwist_async_abort(a, CWIST_HTTP_SERVICE_UNAVAILABLE);
        cwist_async_release(a);
    }
    /* do not touch req or res after cwist_async_defer() */
}
```

## API

| Function | Description |
|---|---|
| `cwist_async *cwist_async_defer(cwist_http_request *req, cwist_http_response *res)` | Take over the exchange. Ownership of `req` and `res` moves to the handle; the handler must not touch them afterwards. Returns `NULL` on allocation failure, in which case the framework sends whatever the handler wrote. |
| `cwist_async *cwist_async_retain(cwist_async *a)` | Take a reference for a producer that may outlive completion. Call it while you already hold a reference (or before dispatch hands off). Each retain needs one release. |
| `void cwist_async_release(cwist_async *a)` | Drop a reference. Does not complete the exchange. |
| `void cwist_async_set_timeout(cwist_async *a, uint64_t ms)` | Answer `504 Gateway Timeout` if the exchange is still pending after `ms` milliseconds. The timer holds its own reference. Default: no timeout. |
| `bool cwist_async_respond(cwist_async *a, cwist_http_status_t status, const char *content_type, const void *body, size_t len)` | Complete with a status, content type and body (copied). |
| `bool cwist_async_respond_with(cwist_async *a, cwist_http_response *res)` | Complete with a response you built (`cwist_http_response_create()`); on success CWIST owns and destroys it, on `false` you still own it. |
| `bool cwist_async_abort(cwist_async *a, cwist_http_status_t status)` | Complete with an error status and close the connection. |

Completion is thread-safe and one-shot: the first `respond`,
`respond_with` or `abort` (or the timeout) wins, and later calls return
`false`.

## How completion is delivered

| Server path | What happens |
|---|---|
| Reactor (C1M) | The completion is posted to the connection's owner reactor and finished there. While a request is deferred the connection is parked: pipelined bytes stay buffered and are parsed only after the deferred response is sent, so responses stay in order. Keep-alive connections are re-armed afterwards. Unsent bytes for a slow client are parked on a one-shot POLLOUT slot instead of blocking the reactor; a deadline (the keep-alive timeout, refreshed on progress) bounds parked writers. |
| Classic pool | The completing thread writes the response, then re-arms the connection on the pool (keep-alive) or closes it. |
| HTTP/2 | The completing thread queues the finished exchange on the connection's queue and wakes the connection thread, which sends HEADERS and DATA itself, so HPACK and flow-control state stay single-threaded. Other streams on the connection keep being served. |

Deferred responses are never cached by the [Big Dumb Reply](Big-Dumb-Reply-Cache)
cache, are sent uncompressed by `cwist_mw_compress()`, and are logged with
unknown status by the access log.

## Rules

* Middleware may still finish its post-handler work after the handler
  returns. A producer on another thread waits for dispatch to acknowledge the
  handoff before it mutates or sends the exchange. Never join or wait for a
  completing producer from inside the handler or middleware.
* Completing inline (in the handler itself) is allowed, including
  `cwist_async_abort()` when scheduling a producer failed; sending and
  cleanup wait until dispatch and middleware have unwound.
* With `cwist_async_respond_with()`, build the response on the producer
  thread, or explicitly disown GC-tracked allocations on the thread that made
  them before passing the response to another thread. Borrowed data and the
  context of a managed pointer body must stay valid until the response is
  destroyed. See [Async GC Ownership](Async-GC-Ownership).
* `cwist_async_dispatch_ack()` is internal; applications never call it.

## In-memory dispatch

`cwist_app_dispatch_memory()` has no connection to park, so a handler that
defers there cannot complete later. Bindings such as the Zig wrapper refuse to
defer during in-memory dispatch.

## Related

* [Scheduler](Scheduler) runs background jobs.
* [Reactor and I/O](Reactor-and-IO) describes `cwist_reactor_post()`, the
  mechanism behind reactor-side completion.
* [Durable Job Queue](Durable-Job-Queue) persists work across restarts.
