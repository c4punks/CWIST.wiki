# Scheduler

*Headers:* `<cwist/sys/job/scheduler.h>`, `<cwist/sys/io/cwist_io.h>`

An in-process pool of background worker threads that runs jobs immediately or
after a delay. Jobs are not persisted; use the
[Durable Job Queue](Durable-Job-Queue) for work that must survive a restart.

```c
#include <cwist/sys/job/scheduler.h>

static void cleanup(void *arg) { (void)arg; /* ... */ }

cwist_app_use_scheduler(app, 4, 1024);              /* 4 workers */
cwist_scheduler_t *s = cwist_app_get_scheduler(app);

cwist_scheduler_submit(s, cleanup, NULL);           /* as soon as a worker is free */
cwist_scheduler_schedule(s, cleanup, NULL, 60000);  /* in one minute */
```

| Function | Description |
|---|---|
| `cwist_scheduler_t *cwist_scheduler_create(size_t worker_count, size_t queue_capacity)` | Scheduler with `worker_count` (>= 1) threads; `queue_capacity` sizes the underlying lock-free queue. `NULL` on failure. |
| `void cwist_scheduler_destroy(cwist_scheduler_t *s)` | Stop the workers. Pending immediate jobs are drained first; delayed jobs that have not fired are dropped. |
| `bool cwist_scheduler_submit(cwist_scheduler_t *s, cwist_job_func func, void *arg)` | Run `func(arg)` on a worker. `false` when stopping or out of memory. |
| `bool cwist_scheduler_schedule(cwist_scheduler_t *s, cwist_job_func func, void *arg, uint64_t delay_ms)` | Run after `delay_ms`. |
| `size_t cwist_scheduler_pending_count(cwist_scheduler_t *s)` | Delayed jobs not yet fired. |

`typedef void (*cwist_job_func)(void *arg);`

`cwist_app_use_scheduler()` / `cwist_app_get_scheduler()` attach one to an app;
the app destroys it. With more than one worker process, each process has its
own scheduler. Combine it with [async handlers](Async-Handlers) to move slow
work off request threads (the example on that page does exactly this).

## The job queue underneath

`<cwist/sys/io/cwist_io.h>` is the lock-free queue the scheduler uses:
producers push with a single atomic swap and node memory is reclaimed with
epoch-based reclamation.

| Function | Description |
|---|---|
| `cwist_io_queue *cwist_io_queue_create(size_t capacity)` | Create a queue. |
| `bool cwist_io_queue_submit(cwist_io_queue *q, cwist_job_func func, void *arg)` | Enqueue a job. |
| `void cwist_io_queue_run(cwist_io_queue *q)` | Run jobs on the calling thread until stopped. |
| `void cwist_io_queue_stop(cwist_io_queue *q)` | Stop every runner without freeing (join your threads afterwards). |
| `void cwist_io_queue_destroy(cwist_io_queue *q)` | Free it. |

Under [full GC](Full-GC), allocations made by a job are flushed when the job
completes.
