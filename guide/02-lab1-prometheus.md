# Lab 1: Prometheus

⏱️ **90 minutes** · Day 1 · Prerequisite: [Lab 0](01-lab0-deploy.md) done, `$H` set on your laptop

[← Lab 0](01-lab0-deploy.md) · [Back to start](README.md) · [Next: Lab 2 →](03-lab2-grafana.md)

**By the end you'll be able to:** read raw metrics, write the PromQL queries you'll use every day, and create alerts that reach a person.

---

## 📖 Concepts

### What Prometheus stores

A **time series** is a metric name plus **labels**, for example:

```
http_requests_total{service="orders", route="/orders", method="POST", status_code="200"}
```

Each data point (a **sample**) is a pair: (timestamp, value).

### The four metric types (all used in this app)

| Type | Behaviour | Example here | How to read it |
|---|---|---|---|
| **Counter** | Only goes up (resets to 0 on restart) | `http_requests_total` | Always wrap in `rate()` or `increase()` |
| **Gauge** | Goes up and down | `sqs_messages_visible`, `http_requests_in_progress` | Use as is |
| **Histogram** | Counts values into buckets, plus `_sum` and `_count` | `http_request_duration_seconds` | `histogram_quantile()` for percentiles. **Can be combined across instances** |
| **Summary** | Percentiles computed inside the app | `order_amount_inr` | **Can't** be combined across instances, so prefer histograms |

### How Prometheus collects data

- **Pull model.** Every `scrape_interval` (10 s here), Prometheus sends a GET to each service's `/metrics` page and adds the labels `job` and `instance`.
- `up` is a special metric: 1 if the last scrape worked, 0 if it didn't.

### The exporter pattern

`fulfillment.py` asks SQS for its queue depth every 15 s and shows the answer as `sqs_messages_visible{queue=...}`. That's all an **exporter** is: something that turns another system's state into a `/metrics` page. node_exporter, the CloudWatch exporter and the Postgres exporter all work this way.

### Instant vs range vectors

- `x` = the latest value of each series (an **instant vector**)
- `x[5m]` = every value from the last 5 minutes (a **range vector**)
- `rate(x[5m])` turns a range vector into a per-second rate

### Rules and alerts

- **Recording rules** pre-compute expensive queries and save the result as a new series.
- **Alerting rules** fire when a condition stays true for the `for:` duration.
- **Alertmanager** receives alerts, then **groups**, **de-duplicates**, **silences**, **inhibits** and **routes** them to people.

---

## 🛠️ Do it

### 1.1 Look at raw metrics

🌐 **Browser**: open `http://<your IP>:8003/metrics` (the fulfillment worker). Use Ctrl+F / Cmd+F to find:

| Metric | Type |
|---|---|
| `fulfillment_messages_total{result="ok"}` | counter |
| `fulfillment_lag_seconds_bucket{le="1.0"}` | histogram bucket |
| `sqs_messages_visible{queue="order-paid-dlq"}` | gauge |

🌐 **Prometheus** (`:9090`) → **Status → Target health**

✅ **You should see** **9 targets, all UP.** Match each one to a job in `stack/config/prometheus/prometheus.yml`.

### 1.2 PromQL, step by step

🌐 **Prometheus** → **Query**. Paste each query, press **Execute**, and switch between the **Table** and **Graph** tabs. Do them in order; each one teaches one new idea.

| # | Query | What it teaches |
|---|---|---|
| 1 | `up` | Scrape health |
| 2 | `rate(http_requests_total[1m])` | Always read counters with `rate()` |
| 3 | `sum by (service) (rate(http_requests_total[1m]))` | Aggregation: requests/sec per service |
| 4 | `sum by (route, status_code) (rate(http_requests_total{service="gateway"}[5m]))` | Filters + grouping. Can you find the 404s? |
| 5 | `histogram_quantile(0.95, sum by (le, service) (rate(http_request_duration_seconds_bucket{route!="/health"}[5m])))` | **p95 latency per service. Learn this one by heart** |
| 6 | `sum by (service) (rate(http_requests_total{status_code=~"5.."}[5m])) / sum by (service) (rate(http_requests_total[5m]))` | Error ratio (an empty result = no errors) |
| 7 | `increase(orders_created_total[10m])` | Orders in the last 10 min, by method and status |
| 8 | `rate(order_amount_inr_sum[5m]) / rate(order_amount_inr_count[5m])` | Average order value, from a summary |
| 9 | `sqs_messages_visible` | Queue depth, from our mini exporter |
| 10 | `sum by (result) (rate(fulfillment_messages_total[1m]))` | Async work: success vs failure |
| 11 | `histogram_quantile(0.95, sum by (le) (rate(fulfillment_lag_seconds_bucket[5m])))` | **End-to-end async lag**: order paid → invoice written |
| 12 | `topk(5, count by (__name__) ({__name__=~".+"}))` | Which metrics have the most series (cardinality suspects) |

**💡 Things to notice:**

- Query 5 says p95 for payments is about **0.23 s**, but no real request takes that long. `histogram_quantile` **guesses** (interpolates) inside the 0.1–0.25 s bucket, so how accurate it is depends on your bucket boundaries.
- Query 11 exists only because the design is async. HTTP latency can look perfect while invoices are 5 minutes late.

### 1.3 Watch an alert fire

📄 First read `stack/config/prometheus/rules/shoplite.yml`. Note the `OrdersInDeadLetterQueue` alert: **async failures never show up as HTTP errors**, so you alert on the DLQ instead.

Open a second terminal for the box and leave this running. `alert-sink` is a tiny service that prints every alert it receives:

🖥️ **Box** (terminal 2)
```bash
sudo -i; cd /opt/shoplite/stack
docker compose logs -f alert-sink
```

Now make the payments service fail 30% of the time:

💻 **Laptop**
```bash
curl -X POST "http://$H:8002/chaos?error_rate=0.3"
```

Watch the alert travel. It takes a couple of minutes:

1. 🌐 **Prometheus → Alerts**: `HighErrorRate` goes **Inactive → Pending → Firing**.
2. 🌐 **Alertmanager** (`:9093`): the alert appears, grouped.
3. 🖥️ **Terminal 2**: the alert arrives in alert-sink.

Then, in **Alertmanager**, click **New Silence** and create a silence for `service="gateway"`.

> 💡 Silences only **mute notifications**; they don't fix anything.

Reset the chaos:

💻 **Laptop**
```bash
curl -X POST "http://$H:8002/chaos/reset"
```

### 1.4 Exercise: write your own alert

**Goal:** add an alert called `HighLatencyP95` that fires when **any service's p95 latency > 0.5 s for 1 minute**, with `severity: warning`.

1. 🖥️ **Box**: `nano config/prometheus/rules/shoplite.yml` and add your rule next to the others. Hint: reuse query 5 from 1.2.
2. Reload Prometheus (the reload endpoint is easiest to reach from the box itself):

   🖥️ **Box**
   ```bash
   curl -X POST http://localhost:9090/-/reload
   ```
3. Check **Prometheus → Alerts**: your new rule is listed.
4. Test it:

   💻 **Laptop**
   ```bash
   curl -X POST "http://$H:8002/chaos?latency_ms=800"
   # after it fires:
   curl -X POST "http://$H:8002/chaos/reset"
   ```

📂 Answer: `solutions/prometheus-latency-alert.yml`

---

## 💥 Break it: poison messages

Make the fulfillment worker fail on every order above ₹3,000:

💻 **Laptop**
```bash
curl -X POST "http://$H:8003/chaos?fail_over_inr=3000"
```

✅ **Within about 2 minutes you should see** (use queries 9 and 10):
- `fulfillment_messages_total{result="failed"}` rising
- `sqs_messages_visible{queue="order-paid-dlq"}` climbing. Each bad message is tried 3 times (20 s visibility timeout each), then moved to the DLQ
- `OrdersInDeadLetterQueue` firing
- **every HTTP metric staying green**: the customer never sees this failure

⚠️ **Leave this chaos ON.** Labs 3 and 6 use the failures and the full DLQ. You'll reset it in Lab 6.4.

---

## 🧠 Check yourself

<details><summary>1. Why never graph a raw counter?</summary>

A counter's raw value depends on when the process last started (it resets to 0). Only its rate of change means anything.
</details>

<details><summary>2. Why do histograms combine across instances, but summary percentiles don't?</summary>

Bucket counts can simply be added up across instances. Percentiles can't: the average of two p95s isn't the p95 of the whole.
</details>

<details><summary>3. Why alert on the DLQ rather than HTTP errors for the worker?</summary>

Worker failures never produce HTTP 5xx errors. The DLQ is where they show up.
</details>

<details><summary>4. What is an exporter, in one sentence?</summary>

A process that translates another system's state into a `/metrics` page Prometheus can scrape.
</details>

---

[← Lab 0](01-lab0-deploy.md) · [Next: Lab 2, Grafana →](03-lab2-grafana.md)
