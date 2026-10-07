# NATS

*Header:* `<cwist/net/nats/cwist_nats.h>`

A thin wrapper over the bundled [cnats](https://github.com/nats-io/nats.c)
client (linked as `libnats_static`).

```c
#include <cwist/net/nats/cwist_nats.h>

static void on_msg(const char *subject, const char *data, size_t len, void *ctx) {
    (void)ctx;
    printf("%s: %.*s\n", subject, (int)len, data);
}

cwist_nats_t *nats = NULL;
cwist_error_t err = cwist_nats_connect(&nats, "nats://127.0.0.1:4222");
if (cwist_error_is_ok(&err)) {
    cwist_nats_subscribe(nats, "orders.created", on_msg, NULL);
    cwist_nats_publish_string(nats, "orders.created", "{\"id\":7}");
    cwist_nats_dispatch(nats);           /* deliver pending messages */
    cwist_nats_destroy(nats);
}
```

| Function | Description |
|---|---|
| `cwist_error_t cwist_nats_connect(cwist_nats_t **nats, const char *url)` | Connect. |
| `cwist_error_t cwist_nats_subscribe(cwist_nats_t *nats, const char *subject, cwist_nats_msg_cb cb, void *ctx)` | Subscribe; `cb(subject, data, len, ctx)` per message. |
| `cwist_error_t cwist_nats_publish_string(cwist_nats_t *nats, const char *subject, const char *data)` | Publish a string. |
| `void cwist_nats_dispatch(cwist_nats_t *nats)` | Deliver received messages to the callbacks. |
| `void cwist_nats_destroy(cwist_nats_t *nats)` | Disconnect and free. |
| `natsConnection *cwist_nats_native(cwist_nats_t *nats)` | Borrow the underlying cnats connection for cnats features the wrapper does not cover (JetStream, request/reply, headers). Ownership stays with the handle. Supported since v3.8. |

A message callback that needs to answer an HTTP request completes it through
an [async handler](Async-Handlers). The
[NATS integration guide](Guide-NATS-Integration) shows messaging from
handlers, and the [Durable Job Queue](Durable-Job-Queue) has a JetStream
backend.
