# Lab 10: Capstone, a hidden incident

⏱️ **60 minutes** · Day 2 · Prerequisite: Labs 0–9 done, all chaos reset

[← Lab 9](10-lab9-datadog.md) · [Back to start](README.md) · [Next: Teardown →](12-teardown.md)

**This is the real test.** Something is wrong, and nobody tells you what. Use everything you've learned.

> 🚫 **Don't read the scenario code** in the app before you start. That's cheating yourself.

---

## 1. Start the incident

💻 **Laptop**
```bash
curl -X POST http://$H:8002/chaos/scenario/mystery
curl -X POST http://$H:8003/chaos/scenario/mystery
```

**Wait 5 minutes.** Get a coffee.

## 2. The report

A product manager messages you:

> *"Checkout feels slow for some customers, and finance says some invoices are missing."*

## 3. Investigate

Fill in this table. Copy it into a notes file. You need **at least one piece of evidence from each of**:

- ☐ Prometheus or Grafana
- ☐ Loki or CloudWatch Logs
- ☐ Jaeger or X-Ray
- ☐ An AWS-native signal (SQS metrics, a CloudWatch alarm, or Application Signals)

| Question | Your answer | Evidence |
|---|---|---|
| Which alerts or alarms fired, and when? | | |
| Is this one problem or more than one? | | |
| Who is affected by the slowness? (Be specific) | | |
| Which orders are missing invoices? (Be specific) | | |
| Which span or component is responsible for each? | | |
| What would you tell the PM in two sentences? | | |
| What's the recovery step for the missing invoices? | | |
| What would you add so this is caught faster next time? | | |

### 💡 Stuck? Hints, from gentle to strong

<details><summary>Hint 1</summary>

Open the Grafana dashboard. Look at the golden signals, then the *Payment provider p95 by payment method* panel.
</details>

<details><summary>Hint 2</summary>

Check `sqs_messages_visible` in Prometheus.
</details>

<details><summary>Hint 3</summary>

Find the smallest failed order amount: Lab 3 query 6 (Loki), or Lab 6.2 query b (Logs Insights).
</details>

<details><summary>Hint 4</summary>

In Jaeger, search service `fulfillment` with tag `shop.receive_count=3`.
</details>

## 4. Recover

💻 **Laptop**
```bash
curl -X POST http://$H:8002/chaos/reset
curl -X POST http://$H:8003/chaos/reset
```

Then **redrive the DLQ** ([Lab 6.4](07-lab6-cloudwatch.md#64-operate-the-dlq-like-on-call-15-min)) and check new invoices appear in S3.

---

## 5. Compare with the answer

Only open this after you've filled in your table.

<details><summary>Show the full answer</summary>

**There are two independent problems.**

**Problem 1: slow checkout, for card payments only.**
- `payments.provider_charge` gets about +1.2 s when `shop.payment_method=card`.
- Payment provider p95 for card ≈ 2.4 s (with bucket interpolation). UPI, netbanking and wallet are normal.
- If you added `HighLatencyP95` in Lab 1, it fires.

**Problem 2: missing invoices, for orders above ₹4,000.**
- `invoice.render` raises "invoice template overflow".
- Messages fail 3 times and land in the DLQ.
- `OrdersInDeadLetterQueue` and the CloudWatch `shoplite-dlq-not-empty` alarm fire.
- HTTP metrics stay green.
- The smallest failed amount in the logs is just above 4,000.

**To the PM:**
> "Card payments are about a second slower than normal because of our payment provider integration; other methods are fine. Separately, invoices for orders over ₹4,000 failed to generate. We've fixed it and are re-processing them now, so no orders were lost."

**Recovery:** reset chaos (= deploy the fix) → DLQ redrive → confirm the invoices in S3.

**Prevention:**
- a p95 latency alert per payment method (using spanmetrics)
- the DLQ alarm already caught it, so make sure it actually pages someone
- an alert on `fulfillment_lag_seconds` p95
- a test for large orders
</details>

---

[← Lab 9](10-lab9-datadog.md) · [Next: Teardown →](12-teardown.md)
