# Lab 5: Jaeger

⏱️ **45 minutes** · Day 1 · Prerequisite: [Lab 4](05-lab4-opentelemetry.md) done

[← Lab 4](05-lab4-opentelemetry.md) · [Back to start](README.md) · [Next: Lab 6 →](07-lab6-cloudwatch.md)

**By the end you'll be able to:** read a trace that crosses a queue, search traces like an SRE, and find the slow span.

---

## 📖 Concepts

- A **trace** is a tree of **spans**. Each span has a kind, attributes, events and a status.
- The **critical path** is the chain of spans that decides the total duration. Speeding up anything *off* the critical path doesn't make the request faster.
- **Async traces look odd:** the HTTP response finishes long before the consumer span starts. The trace's total duration includes time spent **waiting in the queue**.
- **Version note:** Jaeger v2 is built on the OTel Collector. This lab pins version **2.20**, because 2.21+ removed the `/api/*` query API that Grafana 13 still uses to search Jaeger.

---

## 🛠️ Do it

### 5.1 Read one async trace

🌐 **Jaeger** (`:16686`) → Service `gateway`, Operation `POST /checkout` → **Find Traces**. Open a trace with all 17 spans.

Answer these by looking:

1. **Where does the HTTP response end, and where does `order-paid process` start?** The gap between them is time spent in the queue.
2. Click **`DynamoDB.PutItem`** and read `rpc.service`, `aws.dynamodb.table_names` and `aws.request_id`.
   💡 `aws.request_id` is what AWS Support asks for when you report a problem.
3. Click **`SQS.SendMessage`** and find `messaging.message.id`. The **same ID** appears on the consumer span. That's how you match a send to a receive.

### 5.2 Search like an SRE

Use the search panel on the left:

| To find | Service | Set |
|---|---|---|
| Failing fulfillment | `fulfillment` | Tags: `error=true` |
| A message's 3rd and final attempt | `fulfillment` | Tags: `shop.receive_count=3` |
| Slow checkouts | `gateway` | Min Duration: `500ms` |
| Card payments | `payments` | Tags: `shop.payment_method=card` |

Then try:
- **Compare**: tick two traces in the results and click **Compare**.
- **System Architecture** (top menu): it draws an `orders → fulfillment` edge even though the two services never call each other. That edge exists only because the context crossed SQS.

---

## 💥 Break it: find the slow span

Slow down **only UPI payments**:

💻 **Laptop**
```bash
curl -X POST "http://$H:8002/chaos?latency_ms=1500&only_method=upi"
```

**Your task:** using **only Jaeger**, find which span is slow, and for which customers.

<details><summary>Show answer</summary>

`payments.provider_charge`, and only when `shop.payment_method=upi`. Search slow `payments` traces and compare their tags with fast ones.
</details>

Reset:

💻 **Laptop**
```bash
curl -X POST "http://$H:8002/chaos/reset"
```

---

## 🧠 Check yourself

<details><summary>1. Why is a trace's duration misleading for async flows?</summary>

It includes queue waiting time after the user already got their response.
</details>

<details><summary>2. Which attribute would you give AWS Support for a slow DynamoDB call?</summary>

`aws.request_id`.
</details>

---

## 🌙 End of Day 1

Great work. Before you stop:

- [ ] Leave the **poison chaos** (`fail_over_inr=3000` on `:8003`) on. Day 2 starts with the DLQ.
- [ ] **Stop the instance** to save money. See [Overnight between Day 1 and Day 2](00-setup.md#overnight-between-day-1-and-day-2).

> ℹ️ Restarting the instance may reset the chaos settings. If so, turn the poison chaos on again on Day 2 morning.

[← Lab 4](05-lab4-opentelemetry.md) · [Next: Lab 6, CloudWatch →](07-lab6-cloudwatch.md)
