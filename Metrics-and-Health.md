# Metrics and Health

*Headers:* `<cwist/sys/metrics/metrics.h>`, `<cwist/sys/health/healthz.h>`

## Prometheus metrics

```c
cwist_app_enable_metrics(app);             /* GET /metrics */
cwist_app_use(app, cwist_mw_metrics());    /* count requests and their duration */
```

`/metrics` serves the Prometheus text format (`text/plain; version=0.0.4`).
Every update is a lock-free atomic operation. Metrics are per process: with
several worker processes, each answers with its own counters.

| Metric | Meaning |
|---|---|
| `cwist_requests_total` | requests counted by `cwist_mw_metrics()` |
| `cwist_request_duration_ns` | summed request duration (with the middleware) |
| `cwist_http_continuation_shed_total` | pipelined continuations dropped because a reactor queue was full |
| `cwist_http_header_overflow_total` | HTTP/1.1 connections dropped for oversized headers |
| `cwist_h2_headers_dropped_total` | HTTP/2 header fields dropped (unresolvable HPACK index) |
| `cwist_streams_http2`, `cwist_streams_http3` | active streams |
| `cwist_flow_window_health` | flow-control window health (0 to 100) |
| `cwist_io_uring_sqes_pending`, `cwist_io_uring_buffers_active` | io_uring state |
| `cwist_validation_errors` | validation error count |
| `cwist_tls_*` | TLS handshakes, resumptions, versions, ciphers, active connections ([HTTPS and TLS](HTTPS-and-TLS#observability)) |

### Registry API

| Function | Description |
|---|---|
| `cwist_metrics_registry_t *cwist_metrics_registry(void)` | The process-wide registry (created on first use). |
| `void cwist_metric_inc(reg, id)` / `cwist_metric_add(reg, id, delta)` | Increment a counter. |
| `void cwist_metric_set(reg, id, value)` | Set a gauge (stored scaled by 1000). |
| `void cwist_metric_observe(reg, id, value)` | Record an observation (count and sum). |
| `uintmax_t cwist_metric_load(reg, id)` | Read the raw value. |
| `void cwist_metrics_reset(reg)` | Zero everything. |
| `char *cwist_metrics_render_prometheus(reg)` | Render the exposition text; release it with `free()`. |
| `void cwist_metrics_serve_http(cwist_http_response *res)` | Fill a response with the exposition (what `/metrics` does). |

Metric ids are the `cwist_metric_id_t` values (`CWIST_METRIC_REQUESTS_TOTAL`,
...). The set is fixed; there is no API for custom metrics yet. Tutorial 14
shows the endpoint.

## Health checks

```c
static cwist_health_probe_t db_probe(void *ctx) {
    cwist_db *db = ctx;
    cwist_error_t e = cwist_db_exec(db, "SELECT 1");
    return (cwist_health_probe_t){ "database",
        cwist_error_is_ok(&e) ? CWIST_HEALTH_OK : CWIST_HEALTH_FAIL, NULL };
}

cwist_healthz_register("database", db_probe, cwist_app_get_db(app));
cwist_app_enable_healthz(app);
```

`cwist_app_enable_healthz()` adds:

| Route | Response |
|---|---|
| `GET /live` | always `200 {"status":"alive"}` |
| `GET /healthz`, `GET /ready` | runs every probe: `200` when all are OK, `503` when any is DEGRADED or FAIL, body `{"status":"ok","probes":[{"name":"database","status":"ok"},...]}` |

| Function | Description |
|---|---|
| `bool cwist_healthz_register(const char *name, cwist_health_probe_fn fn, void *ctx)` | Add a probe, or replace the one with that name. `name` must outlive the registration. Probes run in registration order. |
| `void cwist_healthz_unregister(const char *name)` | Deactivate a probe. |
| `void cwist_healthz_run(out_probes, max_probes, &count, &overall)` | Run every probe; `overall` is OK only if all are OK, FAIL if any fails, DEGRADED otherwise. |
| `void cwist_app_healthz(cwist_http_response *res)` | Fill a response with the JSON report. |

A probe returns `cwist_health_probe_t { name, status, message }` with status
`CWIST_HEALTH_OK`, `CWIST_HEALTH_DEGRADED` or `CWIST_HEALTH_FAIL`. The probe
registry is process-wide. Tutorial 18 shows Kubernetes-style probes.
