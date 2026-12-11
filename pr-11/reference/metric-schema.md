# Metric schema

This reference lists the metric names, instrument types, units, and dimensions Gosoline records. Gosoline follows [OpenTelemetry semantic conventions](https://github.com/justtrackio/gosoline/blob/v0.71.0/pkg/metric/SEMCONV.md) where applicable, but uses its own names. For example, the OpenTelemetry writer exports `http.server.request.duration` as `gosoline.http.server.request.duration`.

This reference covers [Gosoline v0.71.0](https://github.com/justtrackio/gosoline/releases/tag/v0.71.0) and the standalone [HTTPServer v0.7.0](https://github.com/gosoline-project/httpserver/releases/tag/v0.7.0).

## Schema version[​](#schema-version "Direct link to Schema version")

The metrics schema version is `v2.0` (`metric.SchemaVersion`). When the metric daemon is enabled, Gosoline publishes this value as application metadata under `metric.schema_version`, not as a metric. Removing or renaming a metric or dimension, or changing how a unit is represented, is a breaking change. Adding a metric is a minor change.

If you are upgrading an existing application, see the [metrics schema migration guide](/docs/pr-11/migrations/metrics-schema/.md).

## Authored names and writer output[​](#authored-names-and-writer-output "Direct link to Authored names and writer output")

A Gosoline metric is authored as a canonical namespace and leaf, joined with a dot—for example, `http.server` + `request.duration` becomes `http.server.request.duration`. The namespace identifies the emitting subsystem; it is not the application identity. A namespace-less application metric instead uses its leaf as its complete authored name.

Each writer renders that canonical name for its backend:

| Authored metric                           | CloudWatch metric name      | Prometheus metric name                          | OTEL metric name                        |
| ----------------------------------------- | --------------------------- | ----------------------------------------------- | --------------------------------------- |
| `http.server.request.duration`            | `HttpServerRequestDuration` | `gosoline_http_server_request_duration_seconds` | `gosoline.http.server.request.duration` |
| `http.server.requests`                    | `HttpServerRequests`        | `gosoline_http_server_requests_total`           | `gosoline.http.server.requests`         |
| `http.server.routed.requests`             | `HttpServerRoutedRequests`  | `gosoline_http_server_routed_requests_total`    | `gosoline.http.server.routed.requests`  |
| `http.server.responses`                   | `HttpServerResponses`       | `gosoline_http_server_responses_total`          | `gosoline.http.server.responses`        |
| `http.server.routed.responses`            | `HttpServerRoutedResponses` | `gosoline_http_server_routed_responses_total`   | `gosoline.http.server.routed.responses` |
| Namespace-less counter `my.custom.metric` | `MyCustomMetric`            | `gosoline_my_custom_metric_total`               | `my.custom.metric`                      |

The first row's duration is authored in milliseconds. Prometheus and OpenTelemetry export values in seconds, using the `_seconds` suffix in the Prometheus name and the unit `s` on the OpenTelemetry instrument. The Prometheus histogram exposition adds its normal sample suffixes to the base name. Prometheus dimension keys also replace dots with underscores, so the HTTP `request.method`, `route`, and `response.status_code` attributes become `request_method`, `route`, and `response_status_code` labels. The default-dimension marker `{{default}}` is rendered as an empty Prometheus label value. In Gosoline versions with metric defaults, Prometheus matches registered defaults against canonical metric names and dimensions before translating dotted keys and `{{default}}` into labels.

The Prometheus writer uses the fixed `gosoline` prefix. Put application identity on scrape-target labels rather than in metric names.

Configure the CloudWatch namespace separately:

```
metric:

  writer_settings:

    cloudwatch:

      naming:

        namespace_pattern: "{app.namespace}-{app.name}"

        namespace_delimiter: "/"
```

This setting controls the CloudWatch **namespace** in AWS, not the metric name. CloudWatch metric names are rendered from the authored namespace and leaf as one PascalCased name; it does not add `gosoline` to the metric name. The datum's metric namespace and the CloudWatch service namespace are separate concepts. Consequently, writing an application-authored metric with an empty Gosoline namespace does not remove the configured CloudWatch namespace: only its metric name is PascalCased from the leaf.

For a namespace-less custom name, CloudWatch converts canonical separators in the leaf too: `my.custom.metric` becomes `MyCustomMetric`. Prometheus still applies its fixed `gosoline` writer prefix, converts dots in the leaf to underscores, and appends the unit/counter suffix (the example is a counter). OpenTelemetry normalizes the leaf and exports it without a `gosoline.` prefix.

## Migrating from metric defaults[​](#migrating-from-metric-defaults "Direct link to Migrating from metric defaults")

[Gosoline PR #1459](https://github.com/justtrackio/gosoline/pull/1459) and the corresponding [HTTPServer change](https://github.com/gosoline-project/httpserver/pull/16) remove synthetic samples at startup and on an empty flush. The released baselines above still use metric defaults. After upgrading to versions with the removal, distinguish a missing series from an observed zero. An actual zero-valued measurement is still valid. `{{default}}` is still a dimension marker, not a metric sample.

Use `NewWriter(namespace string)` without default datums. It supplies a namespace when a datum has none and does not register or amend metric definitions. Set the intended `Unit` and `Priority` on each datum. Framework metrics set `Kind` explicitly. For a custom metric with no `Kind`, Prometheus and OpenTelemetry infer a counter for `UnitCount`, a histogram for seconds, milliseconds, or microseconds, and a gauge for other units. If a custom metric relied on a different registered kind or bucket profile, set its kind or bucket bounds on the datum.

Aggregated CloudWatch averages use only observed values after the upgrade. For example, a scheduler batch of 10 tasks that averaged to 5 with a seeded zero now reports 10. Review thresholds and historical comparisons for metrics that included seeded zeros. Review `TreatMissingData` on CloudWatch alarms for the server-wide HTTP rejection count. Treating missing data as breaching can make an idle server trigger an alarm. Use a separate liveness signal to detect loss of telemetry.

The first Prometheus scrape of a new counter series can already be greater than zero. Without an earlier sample, `rate()` and `increase()` cannot count those initial events. Filling missing dashboard values with zero does not restore the baseline. Review alerts that must detect a single event on a new series.

## Units and descriptions[​](#units-and-descriptions "Direct link to Units and descriptions")

The inventory's unit is the unit the emitter authors. Gosoline durations are generally recorded in milliseconds, and Prometheus and OTEL scale those values to seconds and render the base-unit suffix or instrument unit. `cloud.aws.kinesis.acquire.duration` is the one duration authored in seconds. Byte histograms are authored in bytes. Count metrics use count units.

Prometheus appends `_seconds` to duration histograms and `_bytes` to byte histograms; counters append `_total` (a count counter therefore ends in `_total`, without an extra `_count` unit suffix). OTEL puts the unit on the instrument rather than in its metric name. It scales milliseconds to seconds and uses `By` for byte values. For count instruments whose final leaf is plural, it derives a UCUM item annotation from that leaf's singular form: `stream.consumed.messages` uses `{message}`, `kafka.consumer.polls` uses `{poll}`, and `kafka.connects` uses `{connect}`. Nonplural leaves such as `.count` use unit `1`. CloudWatch receives the authored CloudWatch unit. The source inventory below distinguishes a counter from a gauge or histogram: their equal `count` units do not make their measurements interchangeable.

## Standard duration histogram boundaries[​](#standard-duration-histogram-boundaries "Direct link to Standard duration histogram boundaries")

Gosoline uses the recommended boundaries for each duration histogram listed below. The [Gosoline metric conventions](https://github.com/justtrackio/gosoline/blob/v0.71.0/pkg/metric/SEMCONV.md) also define the generic histogram defaults. Prometheus and OpenTelemetry convert observations and explicit boundaries from the authored unit to the exported base unit.

| Measurement family                         | Gosoline histograms                                                                                                                                                                                                                                                                                     | Authored boundaries                                                             | Exported boundaries (s)                                                       | Primary recommendation                                                                        |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| HTTP request duration                      | `http.server.request.duration`, `http.client.request.duration`                                                                                                                                                                                                                                          | `[5, 10, 25, 50, 75, 100, 250, 500, 750, 1000, 2500, 5000, 7500, 10000]` ms     | `[0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1, 2.5, 5, 7.5, 10]` | [HTTP metrics](https://opentelemetry.io/docs/specs/semconv/http/http-metrics/)                |
| RPC server call duration                   | `rpc.server.request.duration`                                                                                                                                                                                                                                                                           | `[5, 10, 25, 50, 75, 100, 250, 500, 750, 1000, 2500, 5000, 7500, 10000]` ms     | `[0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1, 2.5, 5, 7.5, 10]` | [RPC metrics](https://opentelemetry.io/docs/specs/semconv/rpc/rpc-metrics/)                   |
| Messaging processing and client operations | `stream.process.duration`, `kafka.consumer.process.duration`, `cloud.aws.kinesis.process.duration`, `kafka.producer.produce.duration`, `kafka.consumer.poll.duration`, `kafka.consumer.commit.duration`, `cloud.aws.kinesis.lag`, `cloud.aws.kinesis.sleep.duration`, `cloud.aws.kinesis.wait.duration` | `[5, 10, 25, 50, 75, 100, 250, 500, 750, 1000, 2500, 5000, 7500, 10000]` ms     | `[0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1, 2.5, 5, 7.5, 10]` | [Messaging metrics](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-metrics/) |
| Kinesis acquisition duration               | `cloud.aws.kinesis.acquire.duration`                                                                                                                                                                                                                                                                    | `[0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1, 2.5, 5, 7.5, 10]` s | `[0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1, 2.5, 5, 7.5, 10]` | [Messaging metrics](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-metrics/) |
| Database operation duration                | `db.repo.operation.duration`, `ddb.operation.duration`                                                                                                                                                                                                                                                  | `[1, 5, 10, 50, 100, 500, 1000, 5000, 10000]` ms                                | `[0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1, 5, 10]`                              | [Database metrics](https://opentelemetry.io/docs/specs/semconv/db/database-metrics/)          |

HTTP, RPC, and messaging recommendations share values, but each histogram uses the profile for its measured operation, not the namespace. Fifteen histograms use explicit semantic-family profiles; the remaining 15 have no such profile: 11 count/byte batch histograms and four custom-duration histograms. For those 15, both OpenTelemetry and Prometheus use the standard default boundaries `[0, 5, 10, 25, 50, 75, 100, 250, 500, 750, 1000, 2500, 5000, 7500, 10000]` in exported base units. Thus duration defaults are seconds (their first positive boundary is 5 seconds), while count and byte defaults are counts and bytes; values above 10000 are beyond the final finite boundary. Short custom-duration distributions therefore have poor generic resolution. These defaults are not evidence of workload fit; no custom bounds are inferred.

Every framework metric has a registered description. Prometheus and OTEL use that help text; a per-datum `Kind.WithHelp` value overrides the registered description. If no help has been registered for an application-authored metric, the writer falls back to `unit: <unit>`.

## Component directory[​](#component-directory "Direct link to Component directory")

Metric namespaces are naming prefixes, not one-to-one component identifiers. The same namespace can be emitted by distinct packages or implementations, so these pages are organized by emitter rather than by namespace alone.

| Namespace           | Component / emitter                                                         | Reference                                                                           |
| ------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `stream`            | `sdk.stream` consumer                                                       | [Stream consumer metrics](#stream-consumer-metrics)                                 |
| `stream`            | `sdk.stream` producer daemon                                                | [Producer daemon metrics](#producer-daemon-metrics)                                 |
| `stream`            | `sdk.stream` Redis-list input                                               | [Redis-list input](/docs/pr-11/reference/package-stream-redis-list-input/.md)       |
| `stream`            | `sdk.stream` Redis-list output                                              | [Redis-list output](/docs/pr-11/reference/package-stream-redis-list-output/.md)     |
| `kafka`             | `sdk.kafka.client-hook`                                                     | [Kafka client hooks](/docs/pr-11/reference/package-kafka/.md)                       |
| `kafka.consumer`    | `sdk.kafka.consumer`                                                        | [Kafka consumer](/docs/pr-11/reference/package-kafka-consumer/.md)                  |
| `kafka.producer`    | `sdk.kafka.producer`                                                        | [Kafka producer](/docs/pr-11/reference/package-kafka-producer/.md)                  |
| `cloud.aws.kinesis` | `sdk.cloud.aws.kinesis` ShardReader                                         | [Kinesis shard reader](/docs/pr-11/reference/package-cloud_aws_kinesis-reader/.md)  |
| `cloud.aws.kinesis` | `sdk.cloud.aws.kinesis` RecordWriter                                        | [Kinesis record writer](/docs/pr-11/reference/package-cloud_aws_kinesis-writer/.md) |
| `cloud.aws.kinesis` | `sdk.cloud.aws.kinesis` Kinsumer                                            | [Kinsumer](/docs/pr-11/reference/package-kinsumer/.md)                              |
| `blob`              | `sdk.blob` batch runner                                                     | [Blob package](/docs/pr-11/reference/package-blob/.md)                              |
| `conc.scheduler`    | `sdk.conc.scheduler`                                                        | [Concurrency scheduler](/docs/pr-11/reference/package-conc_scheduler/.md)           |
| `db.client`         | `sdk.db` SQL database client                                                | [Database package](/docs/pr-11/reference/package-db/.md)                            |
| `db.repo`           | `sdk.db-repo` SQL repository wrapper                                        | [Database repository](/docs/pr-11/reference/package-db-repo/.md)                    |
| `ddb`               | `sdk.ddb` DynamoDB repository                                               | [DynamoDB package](/docs/pr-11/reference/package-ddb/.md)                           |
| `http.client`       | `sdk.http-client`                                                           | [HTTP client](/docs/pr-11/reference/package-http/.md)                               |
| `http.server`       | `sdk.httpserver` Gosoline SDK implementation                                | [Gosoline HTTP server](/docs/pr-11/reference/package-gosoline-httpserver/.md)       |
| `http.server`       | `library.httpserver` published HTTPServer implementation                    | [HTTPServer library](/docs/pr-11/reference/package-httpserver/.md)                  |
| `kvstore`           | `sdk.kvstore`                                                               | [Key-value store](/docs/pr-11/reference/package-kvstore/.md)                        |
| `limit`             | `sdk.limit` rate limiter                                                    | [Rate limiter](/docs/pr-11/reference/package-limit/.md)                             |
| `mdlsub`            | `sdk.mdlsub` model subscription callback                                    | [Model subscription](/docs/pr-11/reference/package-mdlsub/.md)                      |
| `metric`            | `sdk.metric` metric subsystem                                               | [Metric package and Prometheus endpoint](/docs/pr-11/reference/package-metric/.md)  |
| `metric`            | `pkg/metric.LoggerHandler` integration (the same `metric.log.records` name) | [Logger package integration](/docs/pr-11/reference/package-log/.md)                 |
| `rpc.server`        | `sdk.grpcserver`                                                            | [gRPC server](/docs/pr-11/reference/package-grpcserver/.md)                         |
| `smpl`              | `sdk.smpl` sampling                                                         | [Sampling decisions](#sampling-decisions)                                           |

For broader workflow context, see the [AWS package reference](/docs/pr-11/reference/package-cloud_aws/.md), the [Kafka guide](/docs/pr-11/how-to/kafka/general/.md), the [SQL database overview](/docs/pr-11/how-to/databases-sql/.md), and the [streaming inputs and outputs guide](/docs/pr-11/how-to/streaming-applications/understand-inputs-and-outputs/.md). Those pages supplement the component pages above.

The inventory lists only metrics recorded by Gosoline. The [metric package reference](/docs/pr-11/reference/package-metric/.md) covers the additional Prometheus handler, Go runtime, and process metrics.

## Current framework inventory[​](#current-framework-inventory "Direct link to Current framework inventory")

Gosoline records **80 metrics across 18 namespaces**. Values of `error.type` and `outcome` identify separate series of the same metric. Kafka consumer and producer operation metrics are per topic; wire-batch metrics also include `partition.id`, and broker connection and throttle metrics use `broker.address`. HTTP response counters include the full status code and its class. SQL pool size and connection attempts are separate measurements.

### `stream`[​](#stream "Direct link to stream")

#### Stream consumer metrics[​](#stream-consumer-metrics "Direct link to Stream consumer metrics")

| Canonical metric           | Type      | Authored unit | Dimensions                                 | Description / actual measurement                                                                                                                                         |
| -------------------------- | --------- | ------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `stream.process.duration`  | histogram | ms            | `consumer.name`                            | Duration of one consumer processing operation; a batch consumer records one observation for the whole batch.                                                             |
| `stream.consumed.messages` | counter   | count         | `consumer.name`, `error.type`              | Messages a consumer took in from its input, by error type.                                                                                                               |
| `stream.retry.operations`  | counter   | count         | `consumer.name`, `operation`, `error.type` | Retry-handler `get` and `put` attempts; normal attempts use `error.type="{{default}}"`. A failed `put` also emits the overlapping `retry_handler_put_failed` diagnostic. |

For processing failures in the last five minutes, select the failure series directly. For example, in Prometheus:

```
sum by (consumer_name) (increase(gosoline_stream_consumed_messages_total{error_type="processing_failed"}[5m]))
```

Use `error_type=""` instead to count collected records. Do not add the diagnostic series to the collected total or subtract them to infer success.

For `stream.consumed.messages`, `error.type="{{default}}"` counts collected input records before decoding; it is an input-volume total, not an all-processed or successful-record count. A single-message invocation contributes one collected message. A batch contributes its collected record count before decoding, including records later skipped by ignored model lookup, records whose lookup or decoding fails, and records in an empty decoded batch. `error.type="processing_failed"` is an overlapping per-record subset for non-canceled processing errors. For a batch callback error it counts decoded records with false or missing acknowledgements, not the whole collected batch. A false or missing acknowledgement with a nil callback error can request deferred processing or retry without emitting `processing_failed`. Every `GetModel` failure also emits `error.type="model_lookup_failed"`, including ignored failures; only non-ignored lookup failures overlap `processing_failed`. Both diagnostics overlap the collected total. Select `processing_failed` for processing-error counts rather than summing nondefault values. For retry-operation totals, select `error.type="{{default}}"`; `retry_handler_put_failed` is an overlapping failed-put subset, not an additional attempt. The default marker is writer-specific: select `error_type=""` in Prometheus, an absent `error.type` attribute in OpenTelemetry, or the series without that dimension in CloudWatch.

#### Producer daemon metrics[​](#producer-daemon-metrics "Direct link to Producer daemon metrics")

| Canonical metric            | Type      | Authored unit | Dimensions      | Description / actual measurement                                                                                                                                          |
| --------------------------- | --------- | ------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `stream.produced.messages`  | counter   | count         | `producer.name` | Input messages in calls to a running daemon's `Write`, counted before aggregation and batching; this does not establish that those stages or remote delivery succeeded.   |
| `stream.batch.messages`     | histogram | count         | `producer.name` | Messages passed to the configured output per batch after aggregation and batching; the observation is recorded after the output call returns even if it reports an error. |
| `stream.aggregate.messages` | histogram | count         | `producer.name` | Messages combined by a producer daemon into one aggregate.                                                                                                                |
| `stream.idle.duration`      | histogram | ms            | `producer.name` | Time an output worker waits for the next batch on the daemon's output channel, capped at the configured `interval`; it is not output or broker-request latency.           |

The daemon's metrics track messages accepted for writing, batch and aggregate sizes, and how long output workers wait for batches. They do not indicate successful delivery. Use daemon error logs to investigate failed asynchronous output calls.

#### Redis list metrics[​](#redis-list-metrics "Direct link to Redis list metrics")

| Canonical metric       | Type    | Authored unit | Dimensions  | Description / actual measurement                                                                                                                             |
| ---------------------- | ------- | ------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `stream.message.count` | gauge   | count         | `list.name` | Messages currently held by a Redis list input.                                                                                                               |
| `stream.reads`         | counter | count         | `list.name` | Read operations performed by a Redis list input.                                                                                                             |
| `stream.writes`        | counter | count         | `list.name` | Messages supplied to a Redis-list output batch, counted after the list's `RPush` calls; not a Redis command count or confirmation that each item was stored. |

### `kafka.consumer`[​](#kafkaconsumer "Direct link to kafkaconsumer")

| Canonical metric                   | Type      | Authored unit | Dimensions                                               | Description / actual measurement                                                                                                                                                                                         |
| ---------------------------------- | --------- | ------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `kafka.consumer.consumed.messages` | counter   | count         | `client.type`, `client.name`, `topic.name`, `error.type` | Records in a poll's work set, grouped by whether the callback failed.                                                                                                                                                    |
| `kafka.consumer.process.duration`  | histogram | ms            | `client.type`, `client.name`, `topic.name`               | Duration of one Kafka consumer processing cycle, including configured consume-delay waiting, record-callback processing, and offset-commit work.                                                                         |
| `kafka.consumer.polls`             | counter   | count         | `client.type`, `client.name`, `topic.name`               | Poll calls counted when the following processing/commit path completes successfully; errors or cancellation that abort that path suppress the sample (successful shutdown drains may still count).                       |
| `kafka.consumer.poll.duration`     | histogram | ms            | `client.type`, `client.name`, `topic.name`               | Duration of a `poll()` request, recorded when the following processing/commit path completes successfully; errors or cancellation that abort that path suppress the sample (successful shutdown drains may still count). |
| `kafka.consumer.commit.duration`   | histogram | ms            | `client.type`, `client.name`, `topic.name`               | Duration of a Kafka consumer offset commit.                                                                                                                                                                              |
| `kafka.consumer.sleep.duration`    | histogram | ms            | `client.type`, `client.name`, `topic.name`               | Completed per-record configured consume-delay waits before processing; canceled waits produce no observation.                                                                                                            |
| `kafka.consumer.rebalances`        | counter   | count         | `client.type`, `client.name`, `topic.name`               | Consumer-group rebalances a Kafka consumer took part in.                                                                                                                                                                 |

These consumer metrics are topic-level and do not include a partition dimension.

### `kafka.producer`[​](#kafkaproducer "Direct link to kafkaproducer")

| Canonical metric                  | Type      | Authored unit | Dimensions                                               | Description / actual measurement                                                                      |
| --------------------------------- | --------- | ------------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `kafka.producer.sent.messages`    | counter   | count         | `client.type`, `client.name`, `topic.name`, `error.type` | Records a Kafka producer handed to the broker, by error type.                                         |
| `kafka.producer.produce.duration` | histogram | ms            | `client.type`, `client.name`, `topic.name`               | Duration of a Kafka producer send.                                                                    |
| `kafka.producer.batch.records`    | histogram | count         | `client.type`, `client.name`, `topic.name`               | Records passed to one synchronous producer call; this is not a wire-batch count or proof of delivery. |

Producer metrics are topic-level and do not include a partition dimension.

### `kafka` (franz-go hooks)[​](#kafka-franz-go-hooks "Direct link to kafka-franz-go-hooks")

The broker connection/throttle metrics carry `client.type`, `client.name`, and `broker.address`. Only `kafka.connects` also carries `error.type` (`connect_failed` or `{{default}}`); `kafka.throttles` and `kafka.throttle.duration` do not. Produce/fetch wire-batch metrics carry `client.type`, `client.name`, `topic.name`, and `partition.id` instead; they do not carry `broker.address`.

| Canonical metric                       | Type      | Authored unit | Dimensions                                                   | Description / actual measurement                                             |
| -------------------------------------- | --------- | ------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| `kafka.connects`                       | counter   | count         | `client.type`, `client.name`, `broker.address`, `error.type` | Broker connection attempts a Kafka client observed, by `error.type` outcome. |
| `kafka.throttles`                      | counter   | count         | `client.type`, `client.name`, `broker.address`               | Requests a broker throttled.                                                 |
| `kafka.throttle.duration`              | histogram | ms            | `client.type`, `client.name`, `broker.address`               | Time a broker throttled a Kafka client for.                                  |
| `kafka.produce.batch.records`          | histogram | count         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Records a Kafka client produced per batch.                                   |
| `kafka.produce.batch.size`             | histogram | bytes         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Uncompressed size of a batch a Kafka client produced.                        |
| `kafka.produce.batch.compressed.size`  | histogram | bytes         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Compressed size of a batch a Kafka client produced.                          |
| `kafka.fetch.batch.records`            | histogram | count         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Records a Kafka client fetched per batch.                                    |
| `kafka.fetch.batch.size`               | histogram | bytes         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Uncompressed size of a batch a Kafka client fetched.                         |
| `kafka.fetch.batch.compressed.size`    | histogram | bytes         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Compressed size of a batch a Kafka client fetched.                           |
| `kafka.produced.records`               | counter   | count         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Adds `NumRecords` in the `OnProduceBatchWritten` callback.                   |
| `kafka.produced.batch.size`            | counter   | bytes         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Adds uncompressed bytes from `UncompressedBytes` in `OnProduceBatchWritten`. |
| `kafka.produced.batch.compressed.size` | counter   | bytes         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Adds compressed bytes from `CompressedBytes` in `OnProduceBatchWritten`.     |
| `kafka.fetched.records`                | counter   | count         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Adds `NumRecords` in the `OnFetchBatchRead` callback.                        |
| `kafka.fetched.batch.size`             | counter   | bytes         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Adds uncompressed bytes from `UncompressedBytes` in `OnFetchBatchRead`.      |
| `kafka.fetched.batch.compressed.size`  | counter   | bytes         | `client.type`, `client.name`, `topic.name`, `partition.id`   | Adds compressed bytes from `CompressedBytes` in `OnFetchBatchRead`.          |

The six wire-volume counters are high priority and have no zero defaults. Use them for record or byte totals and the batch histograms for per-batch distributions. The histograms' `_count` and `_sum` are not substitutes for the independent record and byte counters. `sent.messages` and `consumed.messages` measure activity at the producer and consumer, not on the wire.

`kafka.MetricPair` emits only topic-and-partition series. For a topic total in CloudWatch, aggregate the partition series.

### `cloud.aws.kinesis`[​](#cloudawskinesis "Direct link to cloudawskinesis")

| Canonical metric                      | Type      | Authored unit | Dimensions                                                                                    | Description / actual measurement                                                                                                                                                                         |
| ------------------------------------- | --------- | ------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cloud.aws.kinesis.consumed.messages` | counter   | count         | `stream.name`, `partition.id`, `error.type` (`{{default}}`, `processing_failed`)              | The `{{default}}` series counts all records in a completed shard-reader batch, including handler failures; `processing_failed` is an overlapping per-record subset.                                      |
| `cloud.aws.kinesis.sent.messages`     | counter   | count         | `stream.name`, `error.type` (`{{default}}` or generated `<count> <ErrorCode> errors` summary) | Accepted and rejected records reported by a normal `PutRecords` response; the error value is a generated per-attempt count summary that may combine codes, not necessarily one raw Kinesis error reason. |
| `cloud.aws.kinesis.process.duration`  | histogram | ms            | `stream.name`, `partition.id`                                                                 | Elapsed work for a fetched batch through processing and checkpoint; emitted only when the processing/checkpoint operation completes without error.                                                       |
| `cloud.aws.kinesis.reads`             | counter   | count         | `stream.name`, `partition.id`                                                                 | Successful `GetRecords` responses only; failed API calls do not increment it.                                                                                                                            |
| `cloud.aws.kinesis.lag`               | histogram | ms            | `stream.name`, `partition.id`                                                                 | AWS-reported milliseconds behind the latest record for this shard, from `GetRecordsOutput.MillisBehindLatest`; not wall-clock age of the last processed record.                                          |
| `cloud.aws.kinesis.acquire.duration`  | histogram | s             | `stream.name`, `partition.id`                                                                 | Time a Kinesis shard reader waited to acquire a shard.                                                                                                                                                   |
| `cloud.aws.kinesis.sleep.duration`    | histogram | ms            | `stream.name`, `partition.id`                                                                 | Completed per-record configured `ConsumeDelay` waits before processing; canceled waits produce no observation.                                                                                           |
| `cloud.aws.kinesis.wait.duration`     | histogram | ms            | `stream.name`, `partition.id`                                                                 | Computed delay scheduled before the next poll: normally the remaining `WaitTime` after the time since the previous `GetRecords` call, and zero when reported lag exceeds `WaitTime + ConsumeDelay`.      |
| `cloud.aws.kinesis.shard.count`       | gauge     | count         | `stream.name`                                                                                 | Shards a Kinesis stream currently has.                                                                                                                                                                   |
| `cloud.aws.kinesis.client.count`      | gauge     | count         | `stream.name`                                                                                 | Clients currently consuming a Kinesis stream.                                                                                                                                                            |
| `cloud.aws.kinesis.batch.records`     | histogram | count         | `stream.name`                                                                                 | Records included in each normal `PutRecords` response attempt, including retries.                                                                                                                        |

For Kinesis `consumed.messages`, a processing/checkpoint operation error suppresses both the `process.duration` observation and the `{{default}}` batch total. A per-record handler failure still emits the overlapping `processing_failed` count and checkpoints that record; selective native Kinesis retry is not used, and retry is handled through the stream retry path. Do not infer that every cancellation returns an operation error. `sent.messages` and `batch.records` are emitted only after a normal `PutRecords` response, including responses with per-record failures; request-level API errors produce neither metric. The failed-record `sent.messages` error value is a generated per-attempt ErrorCode-count summary (for example, `<count> <ErrorCode> errors`) that may combine codes. For CloudWatch stream-level views, see the [shard-reader projection contract](/docs/pr-11/reference/package-cloud_aws_kinesis-reader/.md#cloudwatch-stream-projections): CloudWatch adds eight stream-only `KindTotal` projections, while Prometheus and OpenTelemetry retain only the detailed stream-and-shard series.

`lag` keeps millisecond samples and CloudWatch maximum aggregation; its OTEL histogram exposes the cumulative maximum per stream and shard.

### `kvstore`[​](#kvstore "Direct link to kvstore")

| Canonical metric          | Type    | Authored unit | Dimensions                      | Description / actual measurement                                                                                                                                                                                                                             |
| ------------------------- | ------- | ------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `kvstore.reads`           | counter | count         | `model.id`, `store.type`, `hit` | Read operations against a key-value store, by whether the store served them itself.                                                                                                                                                                          |
| `kvstore.attempted.reads` | counter | count         | `model.id`, `store.type`        | Requested read items before delegation: `Contains` and `Get` add one; `GetBatch` adds the key count after successful conversion and before delegation. Delegated failures count; conversion failures do not. High-priority zero default per model and store. |
| `kvstore.writes`          | counter | count         | `model.id`, `store.type`        | Write operations performed against a key-value store.                                                                                                                                                                                                        |
| `kvstore.deletes`         | counter | count         | `model.id`, `store.type`        | Delete operations performed against a key-value store.                                                                                                                                                                                                       |
| `kvstore.item.count`      | gauge   | count         | `model.id`, `store.type`        | Estimated item count from a store's optional `SizedStore.EstimateSize()` implementation; the metric is not reported when that capability is unavailable.                                                                                                     |

### `db.client`, `db.repo`, and `ddb`[​](#dbclient-dbrepo-and-ddb "Direct link to dbclient-dbrepo-and-ddb")

| Canonical metric                    | Type      | Authored unit | Dimensions                                 | Description / actual measurement                                                                                                                                                                                                  |
| ----------------------------------- | --------- | ------------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `db.client.connection.count`        | gauge     | count         | `connection.state` (`used`, `idle`)        | Current SQL pool connections by used/idle state. The framework emits the two states; it does not emit a separate `open` state.                                                                                                    |
| `db.client.connections`             | counter   | count         | none                                       | SQL driver `Open` attempts since process start; one is recorded before each underlying driver's `Open` call.                                                                                                                      |
| `db.repo.operation.duration`        | histogram | ms            | `operation.name`, `model.id`, `error.type` | Duration of a SQL repository operation.                                                                                                                                                                                           |
| `db.repo.model_event.notifications` | counter   | count         | `model.id`, `error.type`                   | Model-event notifications a repository published, by error type.                                                                                                                                                                  |
| `db.repo.operations`                | counter   | count         | `operation.name`, `model.id`, `error.type` | One after each SQL repository `Create`, `Read`, `Update`, `Delete`, or `Query` returns. Success uses `{{default}}`; failure uses `operation_failed`. High-priority zero defaults exist for both outcomes per model and operation. |
| `ddb.operations`                    | counter   | count         | `operation.name`, `model.id`, `error.type` | One after the wrapped DynamoDB save returns (`operation.name="save"`). Success uses `{{default}}`; failure uses `operation_failed`. High-priority zero defaults exist for both outcomes per model.                                |
| `ddb.operation.duration`            | histogram | ms            | `operation.name`, `model.id`, `error.type` | Duration of a DynamoDB repository operation.                                                                                                                                                                                      |

SQLC emits the same `db.client` metrics. The used and idle gauges record actual pool counts, including zero, without a separate total or open series. See [SQLC connections in the database client reference](/docs/pr-11/reference/package-db/.md#sqlc-connections) for emission and export details.

### `mdlsub`[​](#mdlsub "Direct link to mdlsub")

| Canonical metric | Type    | Authored unit | Dimensions                                                 | Description / actual measurement                                                                                                                    |
| ---------------- | ------- | ------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mdlsub.events`  | counter | count         | `model.id`, `outcome` (`applied`, `skipped`), `error.type` | Subscriber events counted on applied/skipped outcomes or an apply failure (`error.type=apply_failed`); deferred/cancelled events produce no metric. |

### `http.server`[​](#httpserver "Direct link to httpserver")

The duration histogram includes the full numeric status code. Only the response counters also include `response.status_class` (`1xx` through `5xx`). HTTP codes outside 100–599 use `{{default}}` for the class.

In versions without metric defaults, neither server startup nor route registration seeds request, response, or rejection counters or their CloudWatch projections. See [Migrating from metric defaults](#migrating-from-metric-defaults). The defaults in the table apply only to versions that still register them.

| Canonical metric                   | Type                              | Authored unit | Dimensions                                                                                                                        | Description / actual measurement                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------------------------------- | --------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `http.server.requests`             | monotonic counter (high priority) | Count         | `name` — configured server name                                                                                                   | One count for each matched request at the named server, recorded after the middleware chain unwinds, including requests aborted by authentication, concurrency, or chaos middleware. Unmatched requests are excluded. Each configured server receives a zero-valued default.                                                                                                                                     |
| `http.server.routed.requests`      | monotonic counter (high priority) | Count         | `name` — configured server name; `route` — normalized route template; `request.method` — HTTP method                              | One count for each matched route, including `/health` and requests aborted after route matching. Unmatched requests are excluded. Registered application route/method pairs receive zero-valued defaults; the separately registered `/health` route has no pre-request zero default.                                                                                                                             |
| `http.server.responses`            | monotonic counter (high priority) | Count         | `name`, `response.status_code` — decimal numeric status, `response.status_class` — `1xx` through `5xx`                            | One for each matched response after the middleware chain unwinds, including middleware-aborted responses and matched `/health` requests. Unmatched routes are excluded; no zero defaults are seeded.                                                                                                                                                                                                             |
| `http.server.routed.responses`     | monotonic counter (high priority) | Count         | `name`, `route`, `request.method`, `response.status_code` — decimal numeric status, `response.status_class` — `1xx` through `5xx` | One for each matched response after the middleware chain unwinds, including middleware-aborted responses and matched `/health` requests. Unmatched routes are excluded; no zero defaults are seeded.                                                                                                                                                                                                             |
| `http.server.request.duration`     | histogram                         | ms            | `name`, `route`, `request.method`, `response.status_code`                                                                         | Duration of a matched HTTP request; the histogram keeps the full response code but has no response-class dimension.                                                                                                                                                                                                                                                                                              |
| `http.server.rejected.requests`    | counter                           | count         | `name`, `route`, `request.method`                                                                                                 | Detailed raw Counter for requests explicitly rejected by the concurrency middleware, not every 4xx/5xx response; it has no response-status dimension, and registered routes receive zero-valued defaults. CloudWatch also receives a same-name server-wide `KindTotal` Count projection keyed only by `name`, with a zero-valued default per configured server. The projection has no OTEL or Prometheus series. |
| `http.server.active_request.count` | gauge                             | count         | `name`                                                                                                                            | HTTP requests the server is currently handling.                                                                                                                                                                                                                                                                                                                                                                  |
| `http.server.connection.count`     | gauge                             | count         | `name`                                                                                                                            | Connections the HTTP server currently holds open.                                                                                                                                                                                                                                                                                                                                                                |

When an HTTP server response has a code outside 100–599, the default `response.status_class` is an empty Prometheus label, an absent OpenTelemetry attribute, or an omitted CloudWatch dimension. For example, `gosoline_http_server_responses_total{response_status_class=""}` selects these nonstandard-status responses while the numeric code remains available for exact-code queries.

#### CloudWatch server response queries[​](#cloudwatch-server-response-queries "Direct link to CloudWatch server response queries")

CloudWatch writes `http.server.routed.responses` as `HttpServerRoutedResponses`. To query counts by exact status code in Metrics Insights, select the five-dimension series for codes 100–599:

```
SELECT SUM(HttpServerRoutedResponses)

FROM SCHEMA("<CloudWatch namespace>", name, route, "request.method", "response.status_code", "response.status_class")

GROUP BY "response.status_code"
```

To query codes outside 100–599, omit `"response.status_class"` from the `SCHEMA` clause but keep `"response.status_code"`: CloudWatch omits the class dimension for these responses.

For a route's 5xx alarm, use a CloudWatch `MetricStat` with `Stat: Sum`. Set `name`, `route`, `request.method`, and `response.status_class="5xx"` and leave out `response.status_code`. That series counts the entire 500–599 class. Do not sum it with the exact-code series: they count the same responses.

CloudWatch stores one additional series per observed class and server/route/method combination. Prometheus and OpenTelemetry export only the detailed series. The server-wide `http.server.responses` counter has no extra class-only series.

### `http.client`[​](#httpclient "Direct link to httpclient")

| Canonical metric                 | Type      | Authored unit | Dimensions                                                                                                                     | Description / actual measurement                                                                                                                                                                                                                                                            |
| -------------------------------- | --------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `http.client.requests`           | counter   | count         | `request.method`                                                                                                               | One for each validated request immediately before `Execute`; request construction and URL-validation failures are excluded. No zero defaults.                                                                                                                                               |
| `http.client.completed.requests` | counter   | count         | `request.method`, `response.status_code`, `response.status_class` (`1xx` through `5xx`, default outside 100–599), `error.type` | One after `Execute` returns for a response, transport failure, or cancellation. A response carries its decimal numeric code and bounded class with `error.type="{{default}}"`; failures carry default code and class markers with `request_failed` or `request_canceled`. No zero defaults. |
| `http.client.request.duration`   | histogram | ms            | `request.method`, `response.status_code`, `error.type`                                                                         | Duration of an HTTP client request. This latency histogram does not carry `response.status_class`; its observation count and sum are not substitutes for the start/completion Counters.                                                                                                     |

The default marker for missing code/class or success `error.type` is writer-specific. In Prometheus, the default is an empty label value, so failed completion volume can be selected with `sum(gosoline_http_client_completed_requests_total{response_status_code="", response_status_class="", error_type="request_failed"})` (use `request_canceled` for cancellations); successful status volume can filter `response_status_class="5xx"`. OpenTelemetry omits default attributes, so select failures by `error.type` while requiring `response.status_code` and `response.status_class` to be absent. CloudWatch omits default dimensions; select HTTP client failure series without the code/class dimensions and with the corresponding `error.type`.

### `rpc.server`[​](#rpcserver "Direct link to rpcserver")

| Canonical metric              | Type      | Authored unit | Dimensions          | Description / actual measurement                                                                   |
| ----------------------------- | --------- | ------------- | ------------------- | -------------------------------------------------------------------------------------------------- |
| `rpc.server.requests`         | counter   | count         | `service`, `method` | One for every gRPC call at `stats.End`, including failed calls. No zero defaults.                  |
| `rpc.server.request.duration` | histogram | ms            | `service`, `method` | Duration of a gRPC server call; retain this histogram for latency distributions, not event volume. |

### Remaining namespaces[​](#remaining-namespaces "Direct link to Remaining namespaces")

| Canonical metric                     | Type      | Authored unit | Dimensions                                                     | Description / actual measurement                                                                                                                                     |
| ------------------------------------ | --------- | ------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `blob.batch.operations`              | counter   | count         | `operation`                                                    | S3 `GetObject`, `PutObject`, `CopyObject`, and `DeleteObject` calls counted after each call returns; this counts attempts and does not imply success.                |
| `conc.scheduler.batch.tasks`         | histogram | count         | `name`                                                         | Number of tasks in the batch supplied to one `batchRunner` call, recorded before the call; not a successful-task count.                                              |
| `conc.scheduler.task.queue.duration` | histogram | ms            | `name`                                                         | Elapsed time from `ScheduleJob` start before enqueue until its `batchRunner` result is received, including queueing and batch execution.                             |
| `limit.attempted.takes`              | counter   | count         | `name`, `prefix`                                               | One for each take start at `OnTake`; no zero defaults.                                                                                                               |
| `limit.takes`                        | counter   | count         | `name`, `prefix`, `outcome` (`allowed`, `error`), `error.type` | Mutually exclusive terminal outcomes only; success uses `{{default}}`, failure uses `rate_limit_error`. No zero defaults. Throttles are not a terminal outcome here. |
| `limit.throttled.takes`              | counter   | count         | `name`, `prefix`                                               | One for each throttle at `OnThrottle`; no zero defaults.                                                                                                             |
| `smpl.decisions`                     | counter   | count         | `sampled`                                                      | Sampling decisions made, by outcome.                                                                                                                                 |
| `metric.log.records`                 | counter   | count         | `level`                                                        | Log records written at warn or error level, by level.                                                                                                                |

Limiter start, terminal, and throttle Counters describe separate event boundaries; do not sum them as one outcome set. `limit.takes` contains only terminal `allowed` or `error` outcomes, while a throttle is recorded independently in `limit.throttled.takes`.

#### Sampling decisions[​](#sampling-decisions "Direct link to Sampling decisions")

`smpl.decisions` counts new decisions made while sampling is enabled. The `sampled` dimension value is the string `"true"` or `"false"`. If no strategy applies, the decision is `true`. The decider does not emit a point when sampling is disabled, a decision is already stored on the context, or a strategy returns an error. OpenTelemetry exports `gosoline.smpl.decisions` with unit `{decision}`.

## Querying outcomes[​](#querying-outcomes "Direct link to Querying outcomes")

Sum outcome series only when each event belongs to exactly one series. Kafka consumer message counts split into non-failed and callback-failed records. In contrast, stream and Kinesis consumer failure counts overlap their respective totals; select the failure series directly rather than subtracting it from the total to infer success. The sections above explain which records each total includes.

Most `error.type` values are fixed reasons, such as `request_canceled` or `processing_failed`, not Go error types or messages. Kinesis `PutRecords` is an exception: its failure series use a summary of the error codes returned in the response.
