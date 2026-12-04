# Lab 7: AWS X-Ray via OpenTelemetry

⏱️ **60 minutes** · Day 2 · Prerequisite: [Lab 6](07-lab6-cloudwatch.md) done, and **Transaction Search enabled** (Lab 0, step 0.5)

[← Lab 6](07-lab6-cloudwatch.md) · [Back to start](README.md) · [Next: Lab 8 →](09-lab8-amp-amg.md)

**By the end you'll be able to:** send OpenTelemetry traces to AWS X-Ray, and use Transaction Search and Application Signals to find problems.

---

## 📖 Concepts

- **X-Ray accepts OTLP directly.** The endpoint is `https://xray.<region>.amazonaws.com/v1/traces`.
  - It accepts **HTTP only**, so the collector uses the `otlp_http` exporter (not gRPC).
  - Requests must be signed with **SigV4**. That's what the `sigv4auth/xray` extension does.
  - The instance role needs `xray:PutTraceSegments`, which comes from the `AWSXrayWriteOnlyAccess` policy.
- **Transaction Search** stores **every span** as a structured log in the `aws/spans` log group, and indexes a percentage (1% is free) as X-Ray trace summaries.
- **Application Signals** builds APM views from those spans: services, operations, latency, errors, faults, and a service map.
- **No X-Ray SDK, no X-Ray daemon.** The apps don't know X-Ray exists. That's the whole point of OpenTelemetry: change the backend without touching the code.

---

## 🛠️ Do it

### 7.1 Check data is arriving (10 min)

🌐 **Prometheus**

| Query | Should be |
|---|---|
| `rate(otelcol_exporter_sent_spans{exporter="otlp_http/xray"}[1m])` | **> 0** |
| `rate(otelcol_exporter_send_failed_spans{exporter="otlp_http/xray"}[5m])` | **0** |

If spans are failing:

🖥️ **Box** (as root, in `/opt/shoplite/stack`)
```bash
docker compose logs otel-collector | grep -i xray
```

A message about Transaction Search not being enabled means Lab 0, step 0.5 isn't finished. Enable it and wait a few minutes.

### 7.2 Explore (35 min)

First, make UPI payments slow so there's something to find:

💻 **Laptop**
```bash
curl -X POST "http://$H:8002/chaos?latency_ms=1500&only_method=upi"
```

Wait a few minutes, then work through these in 🌐 **CloudWatch**:

1. **Application Signals → Services** → open `orders`.
   - Look at request rate, latency, **faults** (5xx) and **errors** (4xx) per operation.
   - Open the **Dependencies** tab and find `AWS::DynamoDB` and `AWS::SQS`.
2. **Application Signals → Application Map** (or **Trace Map**). Compare it with Jaeger's System Architecture view.
3. **Transaction Search**, using the visual editor:
   - find spans where service = `payments` and duration > 500 ms
   - then **group by** the `shop.payment_method` attribute

   ✅ **You should see** UPI stand out.
4. **Traces**: open one. It's the same tree as in Jaeger, *if* that trace was in the sampled 25%.
5. **Logs Insights** on the `aws/spans` log group:
   ```
   fields @timestamp, @message | limit 20
   ```
   Read a span as JSON. **Spans are just logs here.**

Reset the chaos:

💻 **Laptop**
```bash
curl -X POST "http://$H:8002/chaos/reset"
```

### 7.3 Exercise: 100% vs 25%

Find **one trace ID that exists in both Jaeger and X-Ray**, and **one that exists only in Jaeger**. Explain why, pointing at `probabilistic_sampler/xray` in `config.aws.yaml`.

<details><summary>Show answer</summary>

Jaeger receives every trace. Only about 25% of trace IDs pass the probabilistic sampler on the X-Ray pipeline.
</details>

---

## 💥 Break it: remove a permission

1. 🌐 **IAM → Roles → `shoplite-lab-ec2`** → remove the `AWSXrayWriteOnlyAccess` policy.
2. Within a minute:
   - 🌐 **Prometheus**: `otelcol_exporter_send_failed_spans{exporter="otlp_http/xray"}` rises
   - 🖥️ **Box**: `docker compose logs otel-collector | grep -i xray` shows `AccessDenied`
   - 🌐 **Jaeger**: completely unaffected
3. Fix it from code (drift again):

   💻 **Laptop** (in `terraform/`)
   ```bash
   terraform apply
   ```

---

## 🧠 Check yourself

<details><summary>1. Why does the X-Ray exporter need <code>sigv4auth</code>, and why <code>otlp_http</code> rather than gRPC?</summary>

The X-Ray endpoint requires SigV4-signed requests and only speaks HTTP.
</details>

<details><summary>2. What does Transaction Search store, and where?</summary>

Every span, as a structured log in the `aws/spans` log group, plus indexed trace summaries for a percentage of traces.
</details>

<details><summary>3. Jaeger vs X-Ray: when would a team pick each?</summary>

X-Ray when they want a managed service integrated with CloudWatch and Application Signals. Jaeger when they want self-hosted and portable. With OTel they can send to both.
</details>

---

[← Lab 6](07-lab6-cloudwatch.md) · [Next: Lab 8, Managed Prometheus + Grafana →](09-lab8-amp-amg.md)
