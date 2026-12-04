# Lab 4: OpenTelemetry

⏱️ **90 minutes** · Day 1 · Prerequisite: [Lab 3](04-lab3-loki.md) done

[← Lab 3](04-lab3-loki.md) · [Back to start](README.md) · [Next: Lab 5 →](06-lab5-jaeger.md)

**By the end you'll be able to:** explain how telemetry is produced and moved, follow one request through HTTP *and* a queue, and read a Collector config.

---

## 📖 Concepts

### What OpenTelemetry (OTel) is

**OTel is a standard for producing and moving telemetry. It is not a backend**: it doesn't store or show anything. Its parts:

| Part | Job |
|---|---|
| **API** | What your code calls to create spans, metrics and logs |
| **SDK** | The implementation that batches and exports them |
| **Instrumentation libraries** | Create telemetry automatically for common libraries |
| **OTLP** | The wire protocol everything speaks |
| **Collector** | A separate process that receives, processes and forwards telemetry |

### Key ideas

- **Resource** = *who* sent the data: `service.name`, `service.version`, and on AWS `cloud.region` and `host.id` (added by the collector's `resourcedetection/ec2` processor).
- **Auto-instrumentation in this app:**
  - **FastAPI** creates a *server* span for every incoming request.
  - **requests** creates a *client* span for every outgoing call and adds the `traceparent` header.
  - **botocore** creates a *client* span for every AWS API call: `DynamoDB.PutItem`, `SQS.SendMessage`, `S3.PutObject`.
- **Span kinds:** server, client, internal, **producer**, **consumer**.

### ⭐ The important part: context across a queue

HTTP instrumentation puts trace context (`traceparent`) into the headers for you. **SQS does not**, in this version: botocore creates the `SQS.SendMessage` span but doesn't put trace context into the message. So the app does it by hand:

1. `orders.py` starts a **PRODUCER** span, then calls `propagate.inject()` to write the trace context into the message's **MessageAttributes**.
2. `fulfillment.py` calls `propagate.extract()` to read it back, and starts a **CONSUMER** span with that parent.

Result: one trace covers checkout *and* the invoice written minutes later.

### Noise control

The worker polls SQS every 5 s. Without `suppress_instrumentation()`, every empty poll would create its own trace. Real systems hit this noise problem constantly.

### The Collector

- A **pipeline** = **receivers** → **processors** → **exporters**.
- **Connectors** join pipelines (here `spanmetrics` turns spans into metrics).
- **Extensions** add features (here `sigv4auth` signs AWS requests with the instance role).
- **Layered config:** on EC2 the collector runs with `config.yaml` **plus** `config.aws.yaml`. Maps merge, but **lists are replaced**, not appended.
- **Sampling:** *head* sampling happens in the SDK; *tail* sampling in the collector. Here it's per backend: **Jaeger gets 100%** of traces, **X-Ray gets 25%** (`probabilistic_sampler/xray`).

---

## 🛠️ Do it

### 4.1 Read the code (20 min)

Open these files in your editor, in this order:

1. `stack/app/telemetry.py`: the providers, exporters and the three instrumentors. Read the `BotocoreInstrumentor` comment.
2. `stack/app/orders.py` → `publish_order_paid()`: the producer span and `propagate.inject`.
3. `stack/app/fulfillment.py`:
   - `handle()`: `propagate.extract` and the consumer span
   - `consume_forever()`: `suppress_instrumentation()`
4. `stack/config/otel-collector/config.yaml` and `config.aws.yaml`: ✏️ **draw each pipeline on paper** (receiver → processors → exporter).

### 4.2 Prove propagation end to end

Send a checkout with a trace ID you made up:

💻 **Laptop**
```bash
curl -X POST http://$H:8000/checkout \
  -H "traceparent: 00-11111111111111112222222222222222-3333333333333333-01"
```

🌐 **Jaeger** (`:16686`) → paste `11111111111111112222222222222222` in the trace ID search box at the top.

✅ **You should see** **17 spans across 4 services**:

```
gateway
└─ orders
   ├─ DynamoDB.PutItem
   ├─ payments
   ├─ DynamoDB.UpdateItem
   └─ order-paid publish (PRODUCER)
      └─ SQS.SendMessage
         └─ fulfillment: order-paid process (CONSUMER)
            ├─ invoice.render
            ├─ S3.PutObject
            ├─ DynamoDB.UpdateItem
            └─ SQS.DeleteMessage
```

Your made-up ID travelled through HTTP **and** a queue.

### 4.3 Watch the collector

🌐 **Prometheus**: run these:

| Query | What it shows |
|---|---|
| `sum by (exporter) (rate(otelcol_exporter_sent_spans[1m]))` | Spans sent per backend. You'll see `otlp_grpc/jaeger` and `otlp_http/xray`; X-Ray gets about ¼ as many |
| `otelcol_exporter_queue_size` | Spans waiting to be sent |
| `sum by (exporter) (rate(otelcol_exporter_send_failed_spans[5m]))` | Failed sends |

📄 In `config.aws.yaml`, find the `sigv4auth` extensions, the `resourcedetection/ec2` processor and the three AWS exporters.

### 4.4 Exercise: drop health-check spans

Health checks create lots of useless spans. Add a `filter` processor that drops spans where:

```
attributes["http.route"] == "/health"
```

Add it to the `traces` pipeline, **and** on EC2 to the `traces/xray` pipeline too: each pipeline has its own processor list. Then `docker compose restart otel-collector`.

📂 Answer: `solutions/otel-filter-health.yaml`. 💰 This also cuts your X-Ray bill.

---

## 💥 Break it #1: lose the context

🖥️ **Box** (as root, in `/opt/shoplite/stack`)
```bash
nano app/orders.py          # put a # in front of the propagate.inject(...) line
docker compose up -d --build orders
```

Wait a minute, then 🌐 **Jaeger** → search for service `fulfillment`.

✅ **You should see** fulfillment traces with only **5 spans and one service**. The worker now starts **orphan traces**, and you can no longer tell which checkout caused a failed invoice.

**Restore the line** and rebuild:

🖥️ **Box**
```bash
nano app/orders.py          # remove the #
docker compose up -d --build orders
```

🎯 Interview line: *"Async boundaries break traces unless you propagate context in the message."*

## 💥 Break it #2: a backend outage

🖥️ **Box**
```bash
docker compose stop jaeger
```

🌐 **Prometheus**: watch `otelcol_exporter_queue_size{exporter="otlp_grpc/jaeger"}` grow. X-Ray and Loki keep receiving data, because **pipelines are independent**.

🖥️ **Box**
```bash
docker compose start jaeger
```

---

## 🧠 Check yourself

<details><summary>1. Why doesn't the trace cross SQS on its own here, and how did we fix it?</summary>

The SQS instrumentation creates the send span but doesn't put trace context into the message. We inject it into message attributes on send and extract it on receive ourselves.
</details>

<details><summary>2. Producer vs consumer span: where does each start and end?</summary>

The producer span wraps the send in `orders`. The consumer span wraps the processing in `fulfillment`, with the producer's context as its parent.
</details>

<details><summary>3. What do <code>sigv4auth</code> and <code>resourcedetection/ec2</code> do?</summary>

`sigv4auth` signs requests to AWS with the instance role. `resourcedetection/ec2` adds `cloud.*` and `host.*` attributes from instance metadata.
</details>

<details><summary>4. Why sample X-Ray at 25% but keep Jaeger at 100%?</summary>

Jaeger here is local and free. X-Ray is billed by volume.
</details>

---

[← Lab 3](04-lab3-loki.md) · [Next: Lab 5, Jaeger →](06-lab5-jaeger.md)
