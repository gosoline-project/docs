# metric package

The Gosoline `metric` package exports framework metrics and provides an optional Prometheus scrape endpoint. It also provides a log handler that counts warnings and errors. See the [Metric schema reference](/docs/pr-11/reference/metric-schema/.md) for metric names, units, dimensions, and writer output. If you previously registered metric defaults, see [Migrating from metric defaults](/docs/pr-11/reference/metric-schema/.md#migrating-from-metric-defaults).

## Registering metrics and the Prometheus endpoint[​](#registering-metrics-and-the-prometheus-endpoint "Direct link to Registering metrics and the Prometheus endpoint")

Register `application.WithMetrics` on the application to install the metric daemon and Prometheus metrics-server modules ([source](https://github.com/justtrackio/gosoline/blob/e1a14ac09eab0404cf620e1f3ee8a0fd5db259c0/pkg/application/options.go)). The metric daemon is disabled by default, so set `metric.enabled: true` to export framework metric data. The scrape server starts only when the `prometheus` writer is selected and its API is enabled; API defaults are enabled, port `8092`, and path `/metrics` ([server source](https://github.com/justtrackio/gosoline/blob/e1a14ac09eab0404cf620e1f3ee8a0fd5db259c0/pkg/metric/prometheus_metric_server.go)).

```
metric:

  enabled: true

  writers:

    - prometheus

  writer_settings:

    prometheus:

      api:

        enabled: true

        port: 8092

        path: /metrics
```

The `api.enabled` switch controls the scrape listener separately from `metric.enabled`: disabling the API removes the endpoint, while `metric.enabled` controls the metric daemon. CloudWatch and OTEL writers do not add writer-owned operational metrics to the Gosoline contract. The Prometheus writer also adds no Gosoline-authored operational metric names; the endpoint and its upstream collectors expose the separate library-owned data described below.

To count logger records, also register `application.WithLoggerMetricHandler` ([source](https://github.com/justtrackio/gosoline/blob/e1a14ac09eab0404cf620e1f3ee8a0fd5db259c0/pkg/application/options.go)). This attaches the metric handler to the application logger; it is separate from enabling the metric daemon and selecting an exporter. See the [log package reference](/docs/pr-11/reference/package-log/.md) for logger and handler setup.

## Metrics[​](#metrics "Direct link to Metrics")

### Gosoline-authored metric[​](#gosoline-authored-metric "Direct link to Gosoline-authored metric")

This framework metric is included in the current 80-name inventory in the [Metric schema reference](/docs/pr-11/reference/metric-schema/.md).

| Metric               | Instrument | Authored unit | Dimensions                  | Description                                                                                                                              |
| -------------------- | ---------- | ------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `metric.log.records` | counter    | count         | `level` = `warn` or `error` | Counts only warn- and error-level records delivered to the metric logger handler, separated by level. Other log levels are filtered out. |

The handler writes one Count/Counter increment for each matching record it receives ([released source](https://github.com/justtrackio/gosoline/blob/e1a14ac09eab0404cf620e1f3ee8a0fd5db259c0/pkg/metric/logger_handler.go)). Gosoline versions with metric defaults seed both levels. After metric default removal, each level's series appears only after a matching record.

### Prometheus HTTP-handler metrics (upstream-owned)[​](#prometheus-http-handler-metrics-upstream-owned "Direct link to Prometheus HTTP-handler metrics (upstream-owned)")

When the Prometheus API is enabled, Gosoline wraps the registry handler with `promhttp.InstrumentMetricHandler`. The Prometheus Go client `client_golang` v1.23.2 adds the following two metrics. They describe requests to the metrics endpoint, not application HTTP traffic.

| Metric                                       | Instrument | Upstream unit | Dimensions                | Description                                                                |
| -------------------------------------------- | ---------- | ------------- | ------------------------- | -------------------------------------------------------------------------- |
| `promhttp_metric_handler_requests_total`     | counter    | count         | `code` (HTTP status code) | Requests handled by the metrics endpoint, grouped by response status code. |
| `promhttp_metric_handler_requests_in_flight` | gauge      | count         | None                      | Requests currently being handled by the metrics endpoint.                  |

Gosoline does not register the optional `promhttp_metric_handler_errors_total` metric. See [`promhttp.InstrumentMetricHandler`](https://pkg.go.dev/github.com/prometheus/client_golang@v1.23.2/prometheus/promhttp#InstrumentMetricHandler).

### Upstream Go and process collectors[​](#upstream-go-and-process-collectors "Direct link to Upstream Go and process collectors")

The default Prometheus registry also registers the Go runtime and process collectors. Their metrics depend on the Prometheus Go client, Go runtime, and platform. See [`NewGoCollector`](https://pkg.go.dev/github.com/prometheus/client_golang@v1.23.2/prometheus/collectors#NewGoCollector) and [`NewProcessCollector`](https://pkg.go.dev/github.com/prometheus/client_golang@v1.23.2/prometheus/collectors#NewProcessCollector).

`metric.schema_version` is emitted as schema metadata, not as a metric. Likewise, the two `promhttp` metrics and the Go/process collector exports above are outside the Gosoline-authored 80-name inventory. For canonical writer naming and unit conversion, see [Metric schema](/docs/pr-11/reference/metric-schema/.md); for logger integration, see [Package log](/docs/pr-11/reference/package-log/.md).
