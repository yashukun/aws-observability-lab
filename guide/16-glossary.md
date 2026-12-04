# Glossary

[Back to start](README.md)

Every term and acronym in this lab, in plain English.

| Term | Meaning |
|---|---|
| **Alertmanager** | Receives alerts from Prometheus and decides who gets told, and how |
| **AMG** | Amazon Managed Grafana: Grafana run by AWS |
| **AMP** | Amazon Managed Service for Prometheus: Prometheus-compatible storage run by AWS |
| **Annotation** | A marker on a Grafana graph showing when something happened |
| **Application Signals** | CloudWatch's APM feature: service health views built from traces |
| **APM** | Application Performance Monitoring: seeing how your services behave, request by request |
| **Cardinality** | How many distinct series (label combinations) exist. High cardinality = expensive and slow |
| **Collector** | The OpenTelemetry Collector: receives, processes and forwards telemetry |
| **Counter / Gauge / Histogram / Summary** | The four Prometheus metric types. See [Lab 1](02-lab1-prometheus.md#the-four-metric-types-all-used-in-this-app) |
| **Critical path** | The chain of spans that decides how long a request takes |
| **CWAgent** | The CloudWatch agent's metric namespace (memory, disk…) |
| **DLQ** | Dead-letter queue: where messages go after failing too many times |
| **Drift** | When real infrastructure no longer matches the Terraform code |
| **DynamoDB** | AWS's managed key-value / NoSQL database |
| **EC2** | AWS virtual machines |
| **EMF** | Embedded Metric Format: a log line that CloudWatch turns into a metric |
| **Exemplar** | A sample trace ID attached to a metric point, so you can jump from a graph to a real request |
| **Exporter** | Something that exposes another system's state as Prometheus metrics. (In OTel, "exporter" also means the part that sends data to a backend.) |
| **External ID** | A shared secret in cross-account IAM roles that stops the "confused deputy" problem |
| **Grafana** | Dashboards and alerting on top of many datasources. Stores no data itself |
| **IAM role** | A set of AWS permissions that something (like an EC2 instance) can take on temporarily |
| **IMDSv2** | Instance Metadata Service v2: how an EC2 instance learns about itself and gets credentials |
| **Jaeger** | An open-source tracing backend and UI |
| **Least privilege** | Give only the permissions that are actually needed |
| **Loki** | A log store that only indexes labels, not the text |
| **LogQL** | Loki's query language |
| **Logs Insights** | CloudWatch's log query language |
| **moto** | A Python library that fakes AWS services locally |
| **OTel** | OpenTelemetry: the open standard for producing and moving traces, metrics and logs |
| **OTLP** | OpenTelemetry Protocol: the format OTel data travels in |
| **p95** | 95th percentile: 95% of requests were faster than this |
| **Producer / consumer span** | Spans for sending a message to a queue, and for processing it |
| **Prometheus** | Open-source metrics database that pulls (scrapes) metrics |
| **PromQL** | Prometheus's query language |
| **Recording rule** | A query Prometheus pre-computes and saves as a new series |
| **Redrive** | Moving messages from a DLQ back to the original queue |
| **remote_write** | Prometheus sending its data on to another store (like AMP) |
| **Resource** (OTel) | Attributes describing who sent the data (service name, host, region) |
| **S3** | AWS object (file) storage |
| **Sampling** | Keeping only some traces to save cost. Head = in the app; tail = in the collector |
| **Scrape** | Prometheus fetching a `/metrics` page |
| **SigV4** | AWS's way of signing API requests with credentials |
| **SNS** | Simple Notification Service: AWS pub/sub, used here to send alarm emails |
| **Span** | One unit of work inside a trace (e.g. one DB call) |
| **SQS** | Simple Queue Service: AWS's message queue |
| **SSM Session Manager** | Shell access to an instance through AWS, with no SSH |
| **Structured metadata** | Loki fields stored with each log line but not indexed |
| **Terraform** | Infrastructure as code: describe AWS resources in files, then create them |
| **Trace** | The full journey of one request across services: a tree of spans |
| **`traceparent`** | The W3C header that carries trace context between services |
| **Transaction Search** | CloudWatch feature that stores every span as a log and indexes some as traces |
| **User data** | A script an EC2 instance runs on first boot |
| **Visibility timeout** | How long an SQS message is hidden after being received, before it can be retried |
| **WAL** | Write-ahead log: where Prometheus keeps data it hasn't finished writing or sending |
| **X-Ray** | AWS's managed tracing service |
