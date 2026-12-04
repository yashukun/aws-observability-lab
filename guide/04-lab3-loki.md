# Lab 3: Loki

⏱️ **60 minutes** · Day 1 · Prerequisite: [Lab 2](03-lab2-grafana.md) done

[← Lab 2](03-lab2-grafana.md) · [Back to start](README.md) · [Next: Lab 4 →](05-lab4-opentelemetry.md)

**By the end you'll be able to:** search logs with LogQL, filter on structured metadata, turn logs into metrics, and jump from a log line to its trace.

---

## 📖 Concepts

- **Loki indexes only labels, not the log text.** The text is compressed into "chunks" (on local disk here; usually **S3** in production on AWS). That makes it cheap, but it means **label cardinality** (how many distinct label values exist) matters even more than in Prometheus.
- **How logs get here:** the apps push logs over **OTLP** → OTel Collector → Loki's `/otlp` endpoint.
  - `service.name` becomes the **label** `service_name`.
  - Log attributes such as `order_id`, `payment_method` and `receive_count` become **structured metadata**: you can filter on them, but they're not indexed.
- **Fan-out:** the collector *also* sends the same logs to CloudWatch Logs (`config.aws.yaml`). You'll compare the two in Lab 6.
- **Shape of a LogQL query:**

  ```
  {stream selector}  |= "line filter"  | parser  | label filter
  ```
  Wrap it in a range function such as `count_over_time(...[5m])` and you get **metrics from logs**.

---

## 🛠️ Do it

### 3.1 Make sure there are errors to find

The poison chaos from Lab 1 should still be on. If you reset it (or restarted the box), turn it on again:

💻 **Laptop**
```bash
curl -X POST "http://$H:8003/chaos?fail_over_inr=3000"
```

### 3.2 LogQL queries, step by step

🌐 **Grafana** → **Explore** → datasource **Loki** → switch the query editor to **Code** mode. Run each query in order:

| # | Query | What it teaches |
|---|---|---|
| 1 | `{service_name="fulfillment"} \|= "order fulfilled"` | Stream selector + line filter |
| 2 | `{service_name=~".+"} \| detected_level="error"` | All errors, from all services |
| 3 | `{service_name="fulfillment"} \| receive_count="3"` | Structured metadata: the last attempt before the DLQ |
| 4 | `{service_name="orders"} \|= "order created" \| logfmt \| amount_inr > 4000` | A parser + a numeric filter |
| 5 | `sum by (service_name) (count_over_time({service_name=~".+"} \| detected_level="error" [5m]))` | Errors per service, from logs |
| 6 | `min(min_over_time({service_name="fulfillment"} \|= "fulfillment failed" \| logfmt \| unwrap amount_inr [10m]))` | `unwrap`: the **smallest** order amount that failed. You find the chaos threshold from logs alone |
| 7 | `sum by (detected_level) (rate({service_name=~".+"} [1m]))` | Log volume by level |

> ⚠️ If you're reading the raw `.md` file and see `\|`, that backslash is only there so the table displays. **Always type a plain `|` in Grafana.** For example, query 1 is:
> ```
> {service_name="fulfillment"} |= "order fulfilled"
> ```

### 3.3 Jump from a log to its trace

1. Run query 2 and click an error line to expand it.
2. Find the **trace_id** field and click **Open trace in Jaeger** (or the link next to it).

✅ **You should see** that for a fulfillment failure, the trace **starts at the gateway's checkout, minutes earlier**. The trace context crossed the SQS queue. Lab 4 shows how.

### 3.4 Exercise

Write a LogQL query for **the percentage of fulfillment attempts that failed in the last 5 minutes**.

Hint: successful attempts log `"order fulfilled"`, failed ones log `"fulfillment failed"`.

<details><summary>Show answer</summary>

```
sum(count_over_time({service_name="fulfillment"} |= "fulfillment failed" [5m]))
/
sum(count_over_time({service_name="fulfillment"} |~ "fulfillment failed|order fulfilled" [5m]))
```
</details>

---

## 💥 Break it (thought exercise)

Imagine `order_id` were a Loki **label** instead of structured metadata.

- How many streams would 10,000 orders create?
- What happens to the index?
- Loki on AWS stores the index and chunks in S3. What would that do to your bill?

<details><summary>Show answer</summary>

10,000 streams, one per order, each holding a single tiny chunk. The index balloons, queries slow down, and on S3 you pay for millions of tiny objects and requests. High-cardinality values belong in structured metadata or the log line, never in labels.
</details>

---

## 🧠 Check yourself

<details><summary>1. Label vs structured metadata: what's the difference?</summary>

Labels define indexed streams. Structured metadata is stored with each line and isn't indexed.
</details>

<details><summary>2. Why doesn't Loki index the log content?</summary>

To keep the index tiny and storage cheap.
</details>

<details><summary>3. What does <code>unwrap</code> do?</summary>

It turns a parsed field (like `amount_inr`) into the sample value for a range aggregation such as `min_over_time`.
</details>

---

[← Lab 2](03-lab2-grafana.md) · [Next: Lab 4, OpenTelemetry →](05-lab4-opentelemetry.md)
