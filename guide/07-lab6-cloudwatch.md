# Lab 6: CloudWatch

⏱️ **2 hours** · Day 2 · Prerequisite: Day 1 done

[← Lab 5](06-lab5-jaeger.md) · [Back to start](README.md) · [Next: Lab 7 →](08-lab7-xray.md)

**By the end you'll be able to:** find AWS and custom metrics, query logs with Logs Insights, build alarms that email you, and recover failed messages from a DLQ.

---

## ☀️ Day 2 morning: get running again

If you stopped the instance last night:

💻 **Laptop** (in `terraform/`)
```bash
export AWS_PROFILE=<your-profile-name>
aws ec2 start-instances --instance-ids $(terraform output -raw instance_id)
terraform apply -refresh-only -auto-approve
terraform output urls
export H=<the NEW IP address>             # the IP changed overnight
curl -X POST "http://$H:8003/chaos?fail_over_inr=3000"   # make sure the poison chaos is on
```

If the UIs don't load, your home IP may have changed. Run `terraform apply`.

---

## 📖 Concepts

### Metrics

A CloudWatch metric is identified by **namespace / metric name / dimensions**, and you read it with a **statistic** (Average, Sum, Maximum, p95…) over a **period**.
AWS services publish to namespaces such as `AWS/EC2`, `AWS/SQS` and `AWS/DynamoDB` **for free**.

### What EC2 doesn't give you

**Memory and disk usage.** AWS can't see inside your operating system. You need the **CloudWatch agent**, which the bootstrap installed (config: `config/cloudwatch-agent/amazon-cloudwatch-agent.json`). It publishes to the `CWAgent` namespace. ⭐ A classic interview question.

### Custom metrics, three ways

1. **`PutMetricData`** API calls from your code.
2. **The CloudWatch agent.**
3. **EMF (Embedded Metric Format)**: you write a structured log line with an `_aws` block, and CloudWatch turns it into metrics, with no API calls. The collector's `awsemf` exporter does this for three business metrics → namespace `ShopLite`.

💰 Every unique metric + dimension combination is a separately billed custom metric. That's why `config.aws.yaml` keeps the list short.

### Logs

- **Log group** → **log stream** → **event**. The app's logs arrive in `/shoplite/app` through the collector, as OpenTelemetry JSON.
- **Logs Insights**: a query language for logs.
- **Metric filter**: turns matching log lines into a metric.
- **Live Tail**: watch logs as they arrive.

### Alarms

- States: **OK**, **ALARM**, **INSUFFICIENT_DATA**.
- `treat_missing_data` decides what a gap in data means.
- Actions → **SNS** → email.
- **Composite alarms** combine several alarms (e.g. "A AND B") to reduce noise.

---

## 🛠️ Do it

### 6.1 Metrics tour (20 min)

🌐 **CloudWatch** → **Metrics → All metrics**. Browse each namespace:

| Namespace | Look at | Notice |
|---|---|---|
| `AWS/EC2` | Your instance: `CPUUtilization`, `NetworkIn`, `StatusCheckFailed` | **Look for memory. It isn't there.** |
| `CWAgent` | `mem_used_percent`, `disk used_percent` | This is why the agent exists |
| `AWS/SQS` | `shoplite-order-paid`: `NumberOfMessagesSent`, `ApproximateAgeOfOldestMessage`. The DLQ: `ApproximateNumberOfMessagesVisible` | |
| `AWS/DynamoDB` | `shoplite-orders`: `ConsumedWriteCapacityUnits`, `SuccessfulRequestLatency` (by operation) | |
| `ShopLite` | `orders_created_total` (by payment_method and status), `fulfillment_messages_total` (by result), `sqs_messages_visible` (by queue) | Custom metrics, via EMF |

Now 🌐 **CloudWatch → Log groups → `/shoplite/emf`** → open a stream and read one raw event. Find the `_aws.CloudWatchMetrics` block. **That JSON *is* the metric.**

### 6.2 Logs Insights (30 min)

🌐 **CloudWatch → Logs Insights** → select log group **`/shoplite/app`**.

**Step 1: see what fields exist.** Run:

```
fields @timestamp, @message | sort @timestamp desc | limit 20
```

Expand an event. You'll see the OpenTelemetry log record as JSON:
- `body`, `severityText`, `traceId`, `spanId`
- log attributes, e.g. `order_id`
- resource attributes under `resource.attributes`, e.g. `service.name`

**Step 2: run these in order:**

**a) Recent errors**
```
fields @timestamp, severityText, body, traceId
| filter severityText = "ERROR"
| sort @timestamp desc | limit 50
```

**b) Find the poison threshold from CloudWatch alone**
```
filter body like /fulfillment failed/
| parse body "amount_inr=* receive_count=*" as amount, attempt
| stats count(*) as failures, min(amount) as smallest_failed by attempt
```

**c) Log volume per minute by level**
```
stats count(*) by bin(1m), severityText
```

**d) Every log line for one request.** Copy a trace ID from Jaeger first.
```
fields @timestamp, body
| filter traceId = "<paste a trace id from Jaeger>"
| sort @timestamp asc
```

> 💡 **A query returns nothing?** Copy the exact field name from step 1's field list. Names containing dots need backticks, e.g. `` `resource.attributes.service.name` ``.

**Step 3:** try **Live Tail** on `/shoplite/app` while you inject some chaos (e.g. `error_rate=0.3` on `:8002`, then reset it).

### 6.3 Alarms → email (25 min)

1. Check the poison chaos is on and the DLQ has messages (Prometheus: `sqs_messages_visible{queue="order-paid-dlq"}` > 0).
2. 🌐 **CloudWatch → Alarms → `shoplite-dlq-not-empty`** (created by Terraform). Watch it go to **In alarm**. SQS metrics arrive every few minutes, so be patient.

   ✅ **You should get an email**, if you confirmed the SNS subscription in Lab 0.

3. **Exercise: build three alarms.** Do them in the console first, so you see every option, then in Terraform:
   - (a) `CWAgent` `mem_used_percent` > 85
   - (b) `ShopLite` `fulfillment_messages_total` with `result=failed`, **Sum > 5 in 5 minutes**
   - (c) a **composite alarm** that combines them

   📂 Answer: `solutions/cloudwatch-alarms.tf`. Paste it into `terraform/observability.tf` and run `terraform apply`.

4. **Exercise: a metric filter.** On `/shoplite/app`, create a metric filter for the text `"payment declined"`. Then:

   💻 **Laptop**
   ```bash
   curl -X POST "http://$H:8002/chaos?error_rate=0.3"
   ```
   Watch your new metric rise, then reset with `curl -X POST "http://$H:8002/chaos/reset"`.

### 6.4 Operate the DLQ like on-call (15 min)

You have messages stuck in the DLQ. Here's how a real on-call engineer recovers them:

1. **Fix the cause first.** Reset the poison chaos. This is the "deploy the fix" step:

   💻 **Laptop**
   ```bash
   curl -X POST "http://$H:8003/chaos/reset"
   ```
2. **Redrive.** 🌐 **SQS** → `shoplite-order-paid-dlq` → **Start DLQ redrive** → redrive to the **source queue**.
3. **Check it worked.**

   ✅ **You should see:**
   - DLQ depth falls to 0 in Prometheus and CloudWatch
   - `fulfillment_messages_total{result="ok"}` jumps
   - new invoice files appear in S3

🎯 Interview line: *"Fix forward, then redrive the DLQ."*

### 6.5 Build a CloudWatch dashboard (20 min)

🌐 **CloudWatch → Dashboards → Create dashboard**, named **ShopLite**, with these widgets:

- [ ] EC2 CPU + `CWAgent` memory
- [ ] SQS messages sent vs DLQ messages visible
- [ ] DynamoDB latency
- [ ] `ShopLite` `orders_created_total`, stacked by payment_method
- [ ] A **Logs Insights widget** with the ERROR query (6.2 a)

Compare it with your Grafana dashboard. **What's easier where?**

---

## 💥 Break it: missing data

🖥️ **Box**
```bash
sudo systemctl stop amazon-cloudwatch-agent
```

Over the next ~5 minutes, `mem_used_percent` stops arriving and your memory alarm from 6.3 goes to **INSUFFICIENT_DATA**. Look at its `treat_missing_data` setting. Is that what you'd want in production?

🖥️ **Box**
```bash
sudo systemctl start amazon-cloudwatch-agent
```

🎯 Interview line: *"Missing data is a signal. Decide on purpose how alarms treat it."*

---

## 🧠 Check yourself

<details><summary>1. Why does EC2 need an agent for memory metrics?</summary>

Memory usage lives inside the guest operating system, which the hypervisor (and so AWS) can't see.
</details>

<details><summary>2. What is EMF, and why is it cheaper than <code>PutMetricData</code> at scale?</summary>

A structured log format that CloudWatch turns into metrics. The metrics ride along with log ingestion, so there are no per-call API costs or throttling.
</details>

<details><summary>3. What does <code>treat_missing_data</code> decide?</summary>

Whether gaps in data count as breaching, not breaching, ignored, or missing.
</details>

<details><summary>4. What's a DLQ redrive, and when is it safe?</summary>

Moving messages from the DLQ back to the source queue. It's safe once the cause is fixed and processing is idempotent (running a message twice causes no harm).
</details>

---

[← Lab 5](06-lab5-jaeger.md) · [Next: Lab 7, X-Ray →](08-lab7-xray.md)
