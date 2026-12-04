# Interview questions you can now answer

[Back to start](README.md)

Try to answer each one **out loud** before you open it. The lab where you learned it is in brackets.

---

<details><summary>1. How do containers on EC2 get AWS credentials? <i>(Lab 0)</i></summary>

From the instance role, through IMDSv2. Containers need hop limit 2. No keys in config.
</details>

<details><summary>2. Why doesn't EC2 show memory usage? <i>(Lab 6)</i></summary>

The hypervisor can't see inside the guest OS. Install the CloudWatch agent → `CWAgent` namespace.
</details>

<details><summary>3. What's EMF? <i>(Lab 6)</i></summary>

Embedded Metric Format: a structured log format that CloudWatch turns into metrics. It's async and cheap at volume, with no `PutMetricData` calls.
</details>

<details><summary>4. How do you trace through SQS? <i>(Lab 4)</i></summary>

Inject W3C trace context into message attributes on send, and extract it on receive. Use producer and consumer spans. Many libraries don't do it for you.
</details>

<details><summary>5. How do you monitor an async worker? <i>(Lab 1)</i></summary>

Queue depth, age of the oldest message, DLQ depth, processing success/failure, and end-to-end lag. Not HTTP metrics.
</details>

<details><summary>6. What happens to a message that keeps failing? <i>(Labs 1, 6)</i></summary>

It becomes visible again after the visibility timeout. After `maxReceiveCount` attempts it moves to the DLQ. Fix forward, then redrive.
</details>

<details><summary>7. X-Ray vs Jaeger? <i>(Lab 7)</i></summary>

X-Ray is managed, integrated with CloudWatch and Application Signals, IAM-secured and pay-per-use. Jaeger is self-hosted and portable. With OTel you can send to both.
</details>

<details><summary>8. What do you need to send OTel traces to X-Ray? <i>(Lab 7)</i></summary>

Transaction Search enabled, the `otlp_http` exporter pointed at the X-Ray endpoint, `sigv4auth`, and `xray:PutTraceSegments` permission.
</details>

<details><summary>9. AMP vs self-hosted Prometheus? <i>(Lab 8)</i></summary>

AMP gives managed, durable, scalable storage and rules, with IAM and pay per sample. You still need something to scrape (remote_write or the managed collector). Filter with `write_relabel_configs`.
</details>

<details><summary>10. What does Amazon Managed Grafana need? <i>(Lab 8)</i></summary>

IAM Identity Center (which needs AWS Organizations) or SAML, and a supported region. It's priced per active user.
</details>

<details><summary>11. How do you keep CloudWatch / Datadog bills down? <i>(Labs 4, 6, 9)</i></summary>

Limit custom metric dimensions, sample traces per backend, set log retention, filter at the collector, and control log indexing.
</details>

<details><summary>12. How does Datadog read your AWS account? <i>(Lab 9)</i></summary>

Through a cross-account IAM role with an external ID, created by CloudFormation.
</details>

<details><summary>13. Why use a composite alarm? <i>(Lab 6)</i></summary>

It cuts noise by combining conditions (e.g. unhealthy AND memory high) before paging someone.
</details>

<details><summary>14. What's <code>treat_missing_data</code>? <i>(Lab 6)</i></summary>

It decides how an alarm reads gaps in data: breaching, not breaching, ignore, or missing. Pick it on purpose.
</details>

<details><summary>15. "A customer says invoices are missing. Walk me through it." <i>(Lab 10)</i></summary>

DLQ depth → failure logs (Logs Insights or Loki) → a failed consumer span with `receive_count=3` → find the common factor (amount > ₹4,000) → fix → redrive → add alerts on the DLQ and on fulfillment lag.
</details>
