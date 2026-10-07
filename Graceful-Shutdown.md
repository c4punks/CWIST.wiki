# Graceful Shutdown

*Header:* `<cwist/sys/app/shutdown.h>`

`cwist_app_listen()` installs SIGTERM and SIGINT handlers for as long as it
runs. A signal, or a call to `cwist_shutdown_request()`, starts a graceful
stop:

1. The process-wide running flag is cleared and the listening sockets (TCP,
   and UDP for HTTP/3) are shut down, so no new connections are accepted.
2. HTTP/1.1, HTTP/2 and HTTP/3 server loops see the flag and stop.
3. In-flight connections drain for up to `CWIST_DRAIN_TIMEOUT` seconds
   (default 5, range 0 to 3600). The reactor path ends the drain early once no
   connection is left.
4. `cwist_app_listen()` restores the signal handlers that were installed
   before it and returns `0`.

With more than one worker process, each worker performs its own drain.

```c
#include <cwist/app.h>
#include <cwist/sys/app/shutdown.h>

static void stop(cwist_http_request *req, cwist_http_response *res) {
    (void)req;
    cwist_sstring_assign(res->body, "bye");
    cwist_shutdown_request();          /* safe from any thread, including handlers */
}

int main(void) {
    cwist_app *app = cwist_app_create();
    cwist_app_post(app, "/admin/stop", stop);
    cwist_app_listen(app, 8080);       /* returns after the drain */
    cwist_app_destroy(app);            /* now safe: no handler is running */
    return 0;
}
```

## API

| Symbol | Description |
|---|---|
| `void cwist_shutdown_request(void)` | Request a graceful stop as SIGTERM would. Safe from any thread, a handler or a signal handler; repeated calls are harmless. A request made while no server runs applies to the next `cwist_app_listen()`, which then returns at once. |
| `void cwist_shutdown_install_handlers(void)` | Install the SIGTERM/SIGINT handlers (done by `cwist_app_listen()`). The previous handlers are saved. |
| `void cwist_shutdown_restore_handlers(void)` | Put the saved handlers back (done by `cwist_app_listen_ex()` before it returns). |
| `void cwist_shutdown_reset(void)` | Reset the shutdown state, for test suites that start several servers in one process. |
| `atomic_int g_cwist_running` | The running flag every server loop checks. |
| `int g_cwist_drain_timeout_sec` | Drain timeout, initialized from `CWIST_DRAIN_TIMEOUT`. |

On WASI targets there are no signals, so signal handling is compiled out;
`cwist_shutdown_request()` still works.

## Starting another server in the same process

The running flag stays cleared after a shutdown, and `cwist_app_listen()` does
not reset it. Call `cwist_shutdown_reset()` before starting another server in
the same process, or that `cwist_app_listen()` returns immediately. The Zig
binding does this after every `listen`.

## Lifetimes after shutdown

With the reactor and one worker (`cwist_app_listen_ex(app, port, 1, 1)`),
every handler thread has been joined when the call returns, so the app and
its route contexts can be destroyed immediately. Language bindings rely on
this.

Things that are not stopped automatically:

* Background work you started yourself (threads, timers, NATS dispatch
  loops). Stop it before `cwist_app_destroy()`.
* Nuke DB installs its own SIGINT/SIGTERM handlers to force a final sync; see
  [Database](Database#nuke-db).

## Full GC as a safety net

With `cwist_full_gc(true)`, connections a worker thread or the process still
owns at exit are closed by an exit sweep, and forgotten `cwist_alloc()` blocks
are reclaimed. Tutorial 30 combines both. See [Full GC](Full-GC).
