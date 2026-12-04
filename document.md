# Observability on AWS: a 2-day hands-on lab

**For Yash Agarwal · 2 Dec 2026**

You deploy **ShopLite**, a small online shop built on real AWS services (DynamoDB, SQS, S3), to an EC2 instance with Terraform. Then you watch it, break it and debug it with Prometheus, Grafana, Loki, OpenTelemetry and Jaeger on Day 1, and with CloudWatch, X-Ray, Amazon Managed Prometheus, Amazon Managed Grafana and Datadog on Day 2.

**Learning comes first.** Every lab follows the same rhythm: *concepts → do it → break it → check yourself*. Don't skip the Break it steps. Watching a tool fail is the fastest way to understand it, and it's what interviewers ask about.

**What was tested, and how.** The app and the open-source stack were run end to end against a local AWS emulator (moto). That covered every PromQL and LogQL query, the SQS trace propagation, the dead-letter queue, the dashboards and the capstone. The Terraform and every collector/Prometheus/Grafana config were validated with the real tools. What could **not** be tested from here is anything that needs a real AWS account: the EC2 boot, and data actually arriving in CloudWatch, X-Ray, Managed Prometheus and Managed Grafana. If something on that side doesn't behave as described, the Troubleshooting section at the end is the place to start.

---

## The plan

| Day | Time | Lab | You'll be able to |
|---|---|---|---|
| 1 | 0:00–1:15 | **0. Deploy to AWS** | Run `terraform apply`, reach the box with SSM, explain instance roles and IMDSv2 |
| 1 | 1:15–2:45 | **1. Prometheus** | Write PromQL, recording and alert rules, route alerts with Alertmanager |
| 1 | 2:45–3:45 | **2. Grafana** | Build dashboards with variables, provision them as code |
| 1 | 3:45–4:15 | *Lunch* | |
| 1 | 4:15–5:15 | **3. Loki** | Write LogQL, use structured metadata, turn logs into metrics |
| 1 | 5:15–6:45 | **4. OpenTelemetry** | Explain SDK vs Collector, propagate a trace **through SQS** by hand |
| 1 | 6:45–7:30 | **5. Jaeger** | Read a sync + async trace, find the slow span, use the critical path |
| 2 | 0:00–2:00 | **6. CloudWatch** | Agent metrics, custom metrics via EMF, Logs Insights, alarms → SNS, DLQ redrive |
| 2 | 2:00–3:00 | **7. X-Ray** | Send OTel traces to X-Ray, use Transaction Search and Application Signals |
| 2 | 3:00–3:30 | *Lunch* | |
| 2 | 3:30–4:45 | **8. Managed Prometheus + Managed Grafana** | remote_write with SigV4, rules in AMP, dashboards in AMG |
| 2 | 4:45–5:45 | **9. Datadog** | Agent + OTLP + AWS integration, APM, monitors |
| 2 | 5:45–6:45 | **10. Capstone incident** | Debug a hidden sync + async incident with every tool |
| 2 | 6:45–7:00 | **Teardown** | Destroy everything and check the bill |

---

## What you're building

```
  your laptop (browser, terraform, aws cli)
        |  HTTPS to AWS APIs            |  HTTP to the UIs, ONLY from your IP (security group)
        v                               v
  +------------------------- EC2 t3.large (Ubuntu 24.04, Docker) ------------------------+
  |  loadgen -> gateway -> orders -------------> payments                                 |
  |                          |  \__ SQS "order-paid" __> fulfillment worker               |
  |                          |                              |        |                     |
  |   every service: /metrics (pull)  +  OTLP traces & logs (push) -> OTel Collector      |
  |                                                                                       |
  |   Prometheus  Alertmanager  Loki  Jaeger  Grafana   (Day 1, open source)              |
  +---------------------------------------------------------------------------------------+
        |               |               |             |              |
        v               v               v             v              v
   DynamoDB  SQS+DLQ  S3 invoices   CloudWatch     X-Ray         Amazon Managed
   (orders)  (events)              (logs, EMF,   (OTLP spans,    Prometheus
                                    agent, alarms  Transaction    (remote_write)
                                    -> SNS email)  Search)            |
                                                                      v
                                                     Amazon Managed Grafana (Singapore, optional)
```

**The app**

- `gateway` → `orders` → `payments` is a synchronous HTTP chain.
- `orders` saves each order in **DynamoDB**. Once the order is paid, it publishes an event to **SQS**.
- The `fulfillment` worker reads the event, writes an invoice to **S3** and marks the order fulfilled.
- Events that fail 3 times move to a **dead-letter queue (DLQ)**.

That async hop is where most real-world debugging pain lives, and this lab is built around it.

| Folder | What's inside |
|---|---|
| `terraform/` | VPC, EC2, IAM role, DynamoDB, SQS + DLQ, S3, CloudWatch log groups, AMP workspace, SNS, alarm, budget |
| `stack/app/` | The services. **Read `telemetry.py` first**, then `orders.py` and `fulfillment.py` |
| `stack/config/otel-collector/` | `config.yaml` (open source), `config.aws.yaml` (AWS layer), `config.datadog.yaml` |
| `stack/config/prometheus/`, `alertmanager/`, `loki/`, `grafana/`, `cloudwatch-agent/` | Everything else, as code |
| `stack/docker-compose*.yml` | Base stack + overlays: `aws` (EC2), `local` (laptop, free), `datadog` |
| `solutions/` | Answers to the config exercises |

---

## Cost and safety (read before Lab 0)

Rough figures for **two ~8-hour days in Mumbai (ap-south-1)**, destroyed at the end. Check real prices on each service's pricing page, and look at **Billing → Cost Explorer** the day after.

| Item | Roughly |
|---|---|
| EC2 t3.large + 30 GB gp3 + public IPv4, ~16 hours | $1.5–2.5 |
| CloudWatch: logs, ~10 custom metrics, 1–3 alarms, agent metrics | under $1 |
| X-Ray spans via Transaction Search (25% sampled) | under $1 (1% indexing is free, plus a free period for new users; see Lab 7) |
| Amazon Managed Prometheus ingestion (filtered) | about $1 |
| DynamoDB on-demand, SQS, S3 | cents |
| Amazon Managed Grafana (Lab 8, optional) | 90-day free trial for up to 5 users, then $9 per editor per month |
| Datadog | free 14-day trial |
| **Total** | **about $5–8**, if you destroy at the end |

Safety rails Terraform builds for you:

- **No SSH and no port 22.** You get a shell through SSM Session Manager.
- The UIs are reachable **only from your current public IP**.
- **No access keys.** Everything uses the instance's IAM role.
- An **AWS Budget** emails you at 80% of $15.
- `force_destroy` on the buckets, so `terraform destroy` really removes everything.

**Overnight between Day 1 and Day 2:** stop the instance to save about half the EC2 cost.

```bash
aws ec2 stop-instances --instance-ids $(terraform output -raw instance_id)
# next morning
aws ec2 start-instances --instance-ids $(terraform output -raw instance_id)
terraform apply -refresh-only -auto-approve   # the public IP changes; this updates the URLs
```

The containers start again on their own. If your home IP changed overnight, run `terraform apply` so the security group follows it.

---

# DAY 1 — The open-source stack, on AWS

## Lab 0 — Deploy ShopLite to AWS (75 min)

### Concepts

- **Instance role and instance profile.** The EC2 box gets temporary AWS credentials automatically, and the app, Prometheus, Grafana and the collector all use them. Read `terraform/iam.tf`. The **managed policies** cover the agent, X-Ray and AMP. An **inline least-privilege policy** covers the app: only `PutItem`, `GetItem` and `UpdateItem` on one table, and only 5 SQS actions on two queues.
- **IMDSv2.** Credentials come from the instance metadata service at `169.254.169.254`. v2 requires a session token from a PUT request. The PUT's response has a TTL ("hop limit"). The default of **1** can't cross Docker's bridge network, so containers get nothing. Terraform sets it to **2**. You'll break this on purpose in 0.5.
- **SSM Session Manager.** You get a shell via the SSM agent and IAM, with no SSH keys, no open port 22, and every session is auditable.
- **User data.** A script that runs once at first boot. `terraform/user_data.sh.tftpl` installs Docker and the CloudWatch agent, downloads the lab bundle from S3, writes `.env` from Terraform outputs and starts everything with `/opt/shoplite/deploy.sh`.

### 0.1 Prerequisites (on your laptop)

- AWS CLI v2 signed in to a sandbox account you're allowed to spend ~$10 in. With IAM Identity Center from your landing zone: `aws configure sso`, then `export AWS_PROFILE=<your-profile>`. Check with `aws sts get-caller-identity`.
- Terraform ≥ 1.10.
- The **Session Manager plugin** for the AWS CLI. Install it from the AWS docs page "Install the Session Manager plugin for the AWS CLI".
- An email address you can confirm (SNS + Budget).

### 0.2 Apply

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars    # set alert_email
terraform init
terraform plan        # read it: ~35 resources. Find the IAM policy, the SQS redrive policy, the metadata_options
terraform apply
```

Then:

1. **Confirm the SNS email** AWS sends you ("AWS Notification - Subscription Confirmation"). Without it, alarms reach nobody.
2. Wait about **5–7 minutes** for the bootstrap. Watch it live:
   ```bash
   $(terraform output -raw shell)      # opens an SSM shell on the instance
   sudo tail -f /var/log/shoplite-bootstrap.log    # wait for "=== bootstrap complete"
   sudo -i
   cd /opt/shoplite/stack && docker compose ps    # all services Up; gateway/orders/payments/fulfillment (healthy)
   ```
   The same log also goes to CloudWatch Logs as `/shoplite/bootstrap`. That's handy when the box won't boot properly.
3. Open the URLs from `terraform output urls`:

| UI | Port |
|---|---|
| Grafana | 3000 (no login) |
| Prometheus | 9090 |
| Alertmanager | 9093 |
| Jaeger | 16686 |
| Shop | 8000/products |

4. **Enable CloudWatch Transaction Search now** (it takes a few minutes to switch on, and you need it in Lab 7): CloudWatch console → **Application Signals** → **Transaction Search** → **Enable Transaction Search**, tick *ingest spans as structured logs*, and leave indexing at **1%** (free). Until it's on, the collector's X-Ray exporter logs errors. That's expected.

**Working on the box.** In the SSM shell run `sudo -i` and `cd /opt/shoplite/stack`. Edit files with `nano`. Apply changes with:

- `docker compose up -d --build <service>` for app code
- `docker compose restart <service>` for configs

`docker compose` works with no `-f` flags because `.env` sets `COMPOSE_FILE`. Keep the repo on your laptop as the "clean" copy. To reset the box to it, run `terraform apply`, then `$(terraform output -raw redeploy)`. **That overwrites your edits on the box.**

### 0.3 See what was created

In the AWS console, find each of these and match it to its Terraform resource:

- DynamoDB → `shoplite-orders`. **Explore table items**: orders are arriving.
- SQS → `shoplite-order-paid`. Open **Monitoring**, then look at the **Dead-letter queue** tab and the redrive policy (`maxReceiveCount = 3`).
- S3 → `shoplite-invoices-…` → `invoices/`. One text file per fulfilled order.
- IAM → Roles → `shoplite-lab-ec2`. Read the 6 managed policies and the inline `shoplite-app` policy.

### 0.4 Prove the role, not keys, is doing the work

In the SSM shell:

```bash
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/
aws sts get-caller-identity      # an assumed-role ARN: shoplite-lab-ec2/i-...
grep -ri "AKIA" /opt/shoplite/stack || echo "no access keys anywhere"
```

### 0.5 Break it: IMDS hop limit 1

```bash
# from your laptop
aws ec2 modify-instance-metadata-options --instance-id $(terraform output -raw instance_id) \
  --http-put-response-hop-limit 1 --http-tokens required
# on the box (forces new credential lookups)
docker compose restart orders fulfillment prometheus
docker compose logs --tail 20 orders fulfillment prometheus
```

Every AWS call from a container now fails with "Unable to locate credentials". Prometheus won't even start, because its SigV4 remote_write can't get credentials. Checkout returns 500s.

Now run `terraform plan` on your laptop. Terraform spots the **drift** (hop limit 1 → 2). Run `terraform apply` to fix it, then restart the three services.

You've just debugged one of the most common EKS/ECS-on-EC2 problems in interviews, and seen why infrastructure-as-code catches manual changes.

### Check yourself

1. Why is an instance role safer than putting access keys in `.env`?
2. Why does a container need hop limit 2 for IMDSv2, but not for IMDSv1?
3. How do you get a shell on an instance with no SSH key and no port 22?
4. What did `terraform plan` show after the manual change, and what's that called?

---

## Lab 1 — Prometheus (90 min)

### Concepts

- **Data model:** time series = metric name + labels, e.g. `http_requests_total{service="orders", route="/orders", method="POST", status_code="200"}`. Each sample is (timestamp, value).
- **Metric types**, all in this app:
    - **Counter** only goes up; read it with `rate()` or `increase()`.
    - **Gauge** goes up and down (`sqs_messages_visible`, `http_requests_in_progress`).
    - **Histogram** has buckets plus `_sum` and `_count`; percentiles come from `histogram_quantile()` and aggregate across instances.
    - **Summary**: quantiles computed in the client can't be aggregated, so prefer histograms (`order_amount_inr` is one).
- **Pull model:** every `scrape_interval` (10 s here) Prometheus GETs `/metrics` and adds `job` and `instance`. `up` = did the scrape work.
- **The exporter pattern:** `fulfillment.py` polls SQS `GetQueueAttributes` every 15 s and exposes the result as `sqs_messages_visible{queue=...}`. That's all an "exporter" is: something that turns another system's state into `/metrics`. node_exporter, the CloudWatch exporter and the Postgres exporter all work this way.
- **Instant vs range vectors:** `x` vs `x[5m]`. `rate()` turns a range vector into a per-second instant vector.
- **Recording rules** pre-compute queries. **Alerting rules** fire after `for:`. **Alertmanager** groups, de-duplicates, silences, inhibits and routes.

### 1.1 Look at raw metrics

Open `http://<ip>:8003/metrics` (the fulfillment worker). Find:

- `fulfillment_messages_total{result="ok"}` (counter)
- `fulfillment_lag_seconds_bucket{le="1.0"}` (histogram)
- `sqs_messages_visible{queue="order-paid-dlq"}` (gauge)

In Prometheus, **Status → Target health** shows 9 targets UP. Match them to `stack/config/prometheus/prometheus.yml`.

### 1.2 PromQL, in order

| # | Query | Teaches |
|---|---|---|
| 1 | `up` | Scrape health |
| 2 | `rate(http_requests_total[1m])` | Always read counters with `rate()` |
| 3 | `sum by (service) (rate(http_requests_total[1m]))` | Aggregation |
| 4 | `sum by (route, status_code) (rate(http_requests_total{service="gateway"}[5m]))` | Filters + grouping; find the 404s |
| 5 | `histogram_quantile(0.95, sum by (le, service) (rate(http_request_duration_seconds_bucket{route!="/health"}[5m])))` | p95 per service. Learn by heart |
| 6 | `sum by (service) (rate(http_requests_total{status_code=~"5.."}[5m])) / sum by (service) (rate(http_requests_total[5m]))` | Error ratio (empty = no errors) |
| 7 | `increase(orders_created_total[10m])` | Orders in 10 min by method and status |
| 8 | `rate(order_amount_inr_sum[5m]) / rate(order_amount_inr_count[5m])` | Average order value from a summary |
| 9 | `sqs_messages_visible` | Queue depth (a gauge from our mini exporter) |
| 10 | `sum by (result) (rate(fulfillment_messages_total[1m]))` | Async success vs failure |
| 11 | `histogram_quantile(0.95, sum by (le) (rate(fulfillment_lag_seconds_bucket[5m])))` | **End-to-end async lag**: order paid → invoice written |
| 12 | `topk(5, count by (__name__) ({__name__=~".+"}))` | Cardinality suspects |

**Things to notice:**

- p95 for payments ≈ 0.23 s, but no request is that slow. `histogram_quantile` **interpolates** inside the 0.1–0.25 s bucket, so accuracy depends on your bucket boundaries.
- Query 11 is a metric only the async design makes necessary. HTTP latency looks perfect even when invoices are 5 minutes late.

### 1.3 Recording rules and alerts

Read `stack/config/prometheus/rules/shoplite.yml`. Note `OrdersInDeadLetterQueue`: **async failures never show up as HTTP errors**, so you alert on the DLQ instead.

In one SSM shell run `docker compose logs -f alert-sink`. Then, on your laptop:

```bash
H=<instance public ip>
curl -X POST "http://$H:8002/chaos?error_rate=0.3"
```

Watch `HighErrorRate` go Inactive → Pending → Firing in Prometheus, get grouped in Alertmanager (`:9093`), and arrive in alert-sink. Create a **silence** for `service="gateway"` in Alertmanager. Silences mute notifications; they don't fix anything.

Reset with `curl -X POST "http://$H:8002/chaos/reset"`.

### 1.4 Exercise: write an alert

Add `HighLatencyP95` (any service p95 > 0.5 s for 1 m, severity warning) to the rules file on the box. Then reload Prometheus:

```bash
curl -X POST http://localhost:9090/-/reload
```

Run that in the SSM shell, because port 9090's reload endpoint is easiest from the box. Test it with `curl -X POST "http://$H:8002/chaos?latency_ms=800"`. Answer: `solutions/prometheus-latency-alert.yml`.

### 1.5 Break it: poison messages

```bash
curl -X POST "http://$H:8003/chaos?fail_over_inr=3000"
```

Orders over ₹3,000 now fail fulfillment. Within about 2 minutes:

- `fulfillment_messages_total{result="failed"}` rises.
- `sqs_messages_visible{queue="order-paid-dlq"}` climbs, because each bad message is tried 3 times (visibility timeout 20 s) and then moved.
- `OrdersInDeadLetterQueue` fires.
- Every HTTP dashboard stays green.

Leave it running; you'll use the DLQ in Lab 6. Reset when you're done with it: `curl -X POST "http://$H:8003/chaos/reset"`.

### Check yourself

1. Why never graph a raw counter?
2. Why do histograms aggregate across instances but summary quantiles don't?
3. Why alert on the DLQ rather than on HTTP errors for the worker?
4. What is an exporter, in one sentence?

---

## Lab 2 — Grafana (60 min)

### Concepts

- Grafana **stores no data**. It queries datasources. On this box it has 5: Prometheus, Loki and Jaeger from `provisioning/datasources/datasources.yml`, plus **CloudWatch** and **Amazon Managed Prometheus** from `config/grafana/aws/datasources-aws.yml`. The AWS ones authenticate with the **instance role** (`authType: default`, `sigV4AuthType: default`). No keys.
- Variables, panels, provisioning as code, and correlations (exemplar → trace, log → trace, trace → logs) are all wired in the datasource file. Read its comments.

### 2.1 Tour the provisioned dashboard

**Dashboards → Observability Lab → ShopLite - Service Overview.** Open each panel's query.

- **Latency percentiles**: the diamonds are **exemplars**. Click one to open that exact request in Jaeger.
- **Async fulfillment** row: queue depth, results, lag.
- Red dashed lines = **annotations** from Loki whenever chaos settings change.

### 2.2 Build your own

**New dashboard**, then:

1. Variable `service` = `label_values(http_requests_total, service)`, Multi + Include All, custom all value `.+`.
2. Rate by service (time series).
3. Error ratio (stat) with green/orange/red thresholds.
4. p50/p95/p99 with **Exemplars** on.
5. DLQ depth: `sqs_messages_visible{queue="order-paid-dlq"}`.
6. A logs panel: `{service_name=~"$service"} | detected_level=~"warn|error"`.

Then **Export → Export as JSON** and compare it with `stack/config/grafana/dashboards/shoplite-overview.json`, which `stack/scripts/make_dashboard.py` generates.

### 2.3 Your first AWS panel from Grafana

Add a panel with the **CloudWatch** datasource:

- Namespace `AWS/SQS`, metric `ApproximateNumberOfMessagesVisible`
- Dimension `QueueName = shoplite-order-paid-dlq`, statistic Maximum

Put it next to your Prometheus DLQ panel. Same truth, two sources. The CloudWatch one lags by a few minutes. Why? (Answer key.)

### 2.4 Grafana alert to a contact point

1. **Alerting → Contact points → Add**: Webhook, URL `http://alert-sink:9000/alert`.
2. Create a rule on `sum(rate(orders_created_total{status="payment_failed"}[1m])) * 60 > 5`.
3. Trigger it with `error_rate=0.5` chaos.

### 2.5 Break it

Edit `config/grafana/provisioning/datasources/datasources.yml` on the box, set the Prometheus URL to `http://prometheus:9999` and run `docker compose restart grafana`. Read the error under **Connections → Data sources → Prometheus → Test**. Put it back.

### Check yourself

1. Where does Grafana store metrics? (Trick question.)
2. How does this Grafana authenticate to CloudWatch?
3. Why might a CloudWatch-backed panel lag behind a Prometheus one?

---

## Lab 3 — Loki (60 min)

### Concepts

- Loki indexes **only labels**. Log text is compressed into chunks (local disk here; **S3** in production on AWS). It's cheap, but label cardinality matters even more than in Prometheus.
- Apps push logs over **OTLP** → collector → Loki's `/otlp` endpoint. `service.name` becomes the label `service_name`. Log attributes such as `order_id`, `payment_method` and `receive_count` become **structured metadata**, which is filterable but not indexed.
- On this box the same logs **also** go to CloudWatch Logs (`config.aws.yaml`). That's the collector fanning out; you'll compare the two in Lab 6.
- A LogQL query is a stream selector, then line filters, then a parser, then label filters. Add a range aggregation and you get metrics from logs.

### 3.1 Queries

In **Grafana → Explore → Loki**, Code mode. Run `curl -X POST "http://$H:8003/chaos?fail_over_inr=3000"` first so the error queries return something.

| # | Query | Teaches |
|---|---|---|
| 1 | `{service_name="fulfillment"} \|= "order fulfilled"` | Stream selector + line filter |
| 2 | `{service_name=~".+"} \| detected_level="error"` | All errors, all services |
| 3 | `{service_name="fulfillment"} \| receive_count="3"` | Structured metadata: last attempt before the DLQ |
| 4 | `{service_name="orders"} \|= "order created" \| logfmt \| amount_inr > 4000` | Parser + numeric filter |
| 5 | `sum by (service_name) (count_over_time({service_name=~".+"} \| detected_level="error" [5m]))` | Errors per service from logs |
| 6 | `min(min_over_time({service_name="fulfillment"} \|= "fulfillment failed" \| logfmt \| unwrap amount_inr [10m]))` | `unwrap`: the **smallest** order amount that failed. Find the threshold from logs alone |
| 7 | `sum by (detected_level) (rate({service_name=~".+"} [1m]))` | Log volume by level |

### 3.2 Log → trace

Expand an error line, find **trace_id**, and click **Open trace in Jaeger**. For a fulfillment failure, the trace starts at the gateway's checkout, minutes earlier, because the trace context crossed SQS (Lab 4 shows how).

### 3.3 Exercise

Write the LogQL for **the percentage of fulfillment attempts that failed in the last 5 minutes**. Answer key.

### 3.4 Break it (thought exercise)

If `order_id` were a Loki **label**, how many streams would 10,000 orders create? What happens to the index? (Loki on AWS stores the index and chunks in S3, so you'd also pay for millions of tiny objects.)

### Check yourself

1. Label vs structured metadata: what's the difference?
2. Why does Loki not index content?
3. What does `unwrap` do?

---

## Lab 4 — OpenTelemetry (90 min)

### Concepts

- **OTel is a standard for producing and moving telemetry, not a backend.** API, SDK, instrumentation libraries, OTLP, Collector.
- **Resource** describes who sent the data (`service.name`, `service.version`, plus on AWS `cloud.region` and `host.id`, added by the collector's `resourcedetection/ec2` processor).
- **Auto-instrumentation here:**
    - FastAPI gives server spans.
    - requests gives client spans and injects `traceparent`.
    - botocore gives a client span per AWS API call: `DynamoDB.PutItem`, `SQS.SendMessage`, `S3.PutObject`.
- **Context propagation across async boundaries.** HTTP instrumentation injects `traceparent` into headers for you. **SQS does not** in this version: the botocore instrumentation creates the `SQS.SendMessage` span but doesn't put trace context into the message. So `orders.py` does it by hand:
    1. A **PRODUCER** span, then `propagate.inject()` into **MessageAttributes**.
    2. `fulfillment.py` calls `propagate.extract()` and starts a **CONSUMER** span with that parent.
- **Span kinds:** server, client, internal, **producer**, **consumer**.
- **`suppress_instrumentation()`:** the worker polls SQS every 5 s. Without suppression, every empty poll would be its own trace. Real systems hit this noise problem constantly.
- **Collector:** receivers → processors → exporters, plus **connectors** (spanmetrics) and **extensions** (`sigv4auth` signs AWS requests with the instance role).
- **Layered config:** on EC2 the collector runs with `config.yaml` plus `config.aws.yaml`. Maps merge; **lists are replaced**.
- **Sampling:** head (in the SDK) vs tail (in the collector). Here, **per-backend** sampling: Jaeger gets 100% of traces, X-Ray 25% (`probabilistic_sampler/xray`).

### 4.1 Read the code (20 min)

1. `telemetry.py`: providers, exporters, and the three instrumentors. Note the `BotocoreInstrumentor` comment.
2. `orders.py` → `publish_order_paid()`: the producer span and `propagate.inject`.
3. `fulfillment.py` → `handle()`: `propagate.extract` and the consumer span. → `consume_forever()`: `suppress_instrumentation()`.
4. `stack/config/otel-collector/config.yaml` and `config.aws.yaml`: draw each pipeline on paper.

### 4.2 Prove propagation end to end

```bash
curl -X POST http://$H:8000/checkout \
  -H "traceparent: 00-11111111111111112222222222222222-3333333333333333-01"
```

In Jaeger, search for trace ID `11111111111111112222222222222222`. You get **17 spans across 4 services**: gateway → orders (DynamoDB.PutItem, payments, DynamoDB.UpdateItem, `order-paid publish` → SQS.SendMessage) → **fulfillment** `order-paid process` (invoice.render, S3.PutObject, DynamoDB.UpdateItem, SQS.DeleteMessage). Your made-up ID went through HTTP *and* a queue.

### 4.3 Break it: lose the context

On the box, comment out the `propagate.inject(...)` line in `app/orders.py` and run `docker compose up -d --build orders`. After a minute, search Jaeger for service `fulfillment`. Its traces now have **5 spans and one service**. The worker starts orphan traces, and you can no longer tell which checkout caused a failed invoice.

Restore the line and rebuild. Interview line: *"async boundaries break traces unless you propagate context in the message."*

### 4.4 Watch the collector

- Collector health in Prometheus:
    - `sum by (exporter) (rate(otelcol_exporter_sent_spans[1m]))`. On EC2 you'll see `otlp_grpc/jaeger` and `otlp_http/xray`. X-Ray gets about a quarter as many spans.
    - `otelcol_exporter_queue_size`
    - `sum by (exporter) (rate(otelcol_exporter_send_failed_spans[5m]))`
- Look at `config.aws.yaml`. Find the `sigv4auth` extensions, the `resourcedetection/ec2` processor and the three AWS exporters.

### 4.5 Exercise: drop health-check spans

Add a `filter` processor (`attributes["http.route"] == "/health"`) to the traces pipeline, and on EC2 to `traces/xray` as well. Each pipeline has its own processor list. Answer: `solutions/otel-filter-health.yaml`. This also cuts your X-Ray bill.

### 4.6 Break it: a backend outage

Run `docker compose stop jaeger` and watch `otelcol_exporter_queue_size{exporter="otlp_grpc/jaeger"}` grow. X-Ray and Loki keep receiving, because pipelines are independent. Start it again with `docker compose start jaeger`.

### Check yourself

1. Why doesn't the trace cross SQS on its own here, and how did we fix it?
2. Producer vs consumer span: where does each start and end?
3. What do `sigv4auth` and `resourcedetection/ec2` do?
4. Why sample X-Ray at 25% but keep Jaeger at 100%?

---

## Lab 5 — Jaeger (45 min)

### Concepts

- A trace is a tree of spans. Each span has a kind, attributes, events and status. The **critical path** is the chain that decides total duration.
- **Async traces look odd:** the HTTP response ends long before the consumer span starts. The trace's total duration includes queue wait time.
- Jaeger v2 is built on the OTel Collector. This lab pins **2.20**, because 2.21+ removed the `/api/*` query API that Grafana 13 still uses to search Jaeger.

### 5.1 Read one async trace

Open a `gateway POST /checkout` trace with all 17 spans.

1. Where does the HTTP response end, and where does `order-paid process` start? The gap is queue time.
2. Click `DynamoDB.PutItem` and read `rpc.service`, `aws.dynamodb.table_names` and `aws.request_id`. The `aws.request_id` is what AWS Support asks you for.
3. Click `SQS.SendMessage` and find `messaging.message.id`. The same ID appears on the consumer span. That's how you join a send to a receive.

### 5.2 Search like an SRE

| Find | Search |
|---|---|
| Failing fulfillment | Service `fulfillment`, Tags `error=true` |
| A message's 3rd and final attempt | Service `fulfillment`, Tags `shop.receive_count=3` |
| Slow checkouts | Service `gateway`, Min Duration `500ms` |
| Card payments | Service `payments`, Tags `shop.payment_method=card` |

Also try **Compare** on two traces, and the **System Architecture** view. It draws an `orders → fulfillment` edge even though the two never call each other: the edge comes from the propagated context across SQS.

### 5.3 Break it

```bash
curl -X POST "http://$H:8002/chaos?latency_ms=1500&only_method=upi"
```

Using only Jaeger, find which span is slow and for whom. Reset afterwards.

### Check yourself

1. Why is a trace's duration misleading for async flows?
2. Which attribute would you give AWS Support for a slow DynamoDB call?

**End of Day 1.** Stop the instance if you won't use it tonight (see Cost and safety).

---

# DAY 2 — AWS-native observability, Datadog, and an incident

## Lab 6 — CloudWatch (2 hours)

### Concepts

- **Metrics:** namespace / metric / **dimensions** / statistic / period. AWS services publish to namespaces like `AWS/EC2`, `AWS/SQS` and `AWS/DynamoDB` for free. Percentile statistics (p95) exist too.
- **What EC2 doesn't give you:** memory and disk usage. Those need the **CloudWatch agent**, which the bootstrap installed with `config/cloudwatch-agent/amazon-cloudwatch-agent.json` and which publishes to `CWAgent`. This is a classic interview question.
- **Custom metrics, three ways:**
    1. `PutMetricData` API calls.
    2. The agent.
    3. **EMF (Embedded Metric Format)**: a structured log line with an `_aws` block that CloudWatch turns into metrics, with no API calls. The collector's `awsemf` exporter does this for three business metrics → namespace `ShopLite`.
  Every unique metric + dimension combination is a billable custom metric. That's why `config.aws.yaml` keeps the list short.
- **Logs:** log group → log stream → event. The app's logs arrive via the collector's **OTLP** logs exporter in `/shoplite/app`, as OTel-format JSON.
- **Logs Insights** is the query language. A **metric filter** turns log lines into a metric, and **Live Tail** shows logs as they arrive.
- **Alarms:** OK / ALARM / INSUFFICIENT_DATA, `treat_missing_data`, actions → **SNS** → email. **Composite alarms** combine alarms to reduce noise.
- **Dashboards:** CloudWatch dashboards, or the same metrics in Grafana via the CloudWatch datasource.

### 6.1 Metrics tour (20 min)

CloudWatch → **Metrics → All metrics**:

- `AWS/EC2` → your instance: `CPUUtilization`, `NetworkIn`, `StatusCheckFailed`. Look for memory. It isn't there.
- `CWAgent` → `mem_used_percent`, `disk used_percent`. This is why the agent exists.
- `AWS/SQS` → `shoplite-order-paid`: `NumberOfMessagesSent`, `ApproximateAgeOfOldestMessage`. And the DLQ's `ApproximateNumberOfMessagesVisible`.
- `AWS/DynamoDB` → `shoplite-orders`: `ConsumedWriteCapacityUnits`, `SuccessfulRequestLatency` (by operation).
- `ShopLite` (custom, via EMF): `orders_created_total` by payment_method and status, `fulfillment_messages_total` by result, `sqs_messages_visible` by queue.

Now open log group **`/shoplite/emf`** and read one raw event. Find the `_aws.CloudWatchMetrics` block. That JSON *is* the metric.

### 6.2 Logs Insights (30 min)

**Logs Insights → log group `/shoplite/app`**. First run a bare query to see the field names CloudWatch extracted:

```
fields @timestamp, @message | sort @timestamp desc | limit 20
```

Expand an event. You'll see the OpenTelemetry log record as JSON:

- `body`, `severityText`, `traceId`, `spanId`
- log attributes, e.g. `order_id`
- resource attributes nested under `resource.attributes`, e.g. `service.name`

Then run, in order:

```
fields @timestamp, severityText, body, traceId
| filter severityText = "ERROR"
| sort @timestamp desc | limit 50
```

```
filter body like /fulfillment failed/
| parse body "amount_inr=* receive_count=*" as amount, attempt
| stats count(*) as failures, min(amount) as smallest_failed by attempt
```

```
stats count(*) by bin(1m), severityText
```

```
fields @timestamp, body
| filter traceId = "<paste a trace id from Jaeger>"
| sort @timestamp asc
```

The second query gives you the poison-message threshold from CloudWatch alone. If a field name doesn't match, copy the exact name from the bare query's field list. Nested names with dots need backticks, e.g. `` `resource.attributes.service.name` ``.

Also try **Live Tail** on `/shoplite/app` while you inject chaos.

### 6.3 Alarms → SNS email (25 min)

1. Make sure the poison chaos is on (`fail_over_inr=3000`) and the DLQ has messages.
2. Open **Alarms → `shoplite-dlq-not-empty`**, created by Terraform. Watch it go to **In alarm** (SQS metrics arrive every few minutes). An email arrives, if you confirmed the subscription.
3. **Exercise** (console first, then Terraform):
    - (a) an alarm on `CWAgent mem_used_percent > 85`
    - (b) an alarm on `ShopLite fulfillment_messages_total result=failed`, Sum > 5 in 5 min
    - (c) a composite alarm.

    Answers: `solutions/cloudwatch-alarms.tf`. Paste it into `terraform/observability.tf` and `terraform apply`.
4. **Exercise:** create a **metric filter** on `/shoplite/app` for `"payment declined"`. Run `error_rate=0.3` chaos and watch the metric.

### 6.4 Operate the DLQ like on-call (15 min)

1. Reset the poison chaos: `curl -X POST "http://$H:8003/chaos/reset"`. That's the "deploy the fix" step.
2. SQS console → `shoplite-order-paid-dlq` → **Start DLQ redrive** → redrive to the source queue.
3. Watch the result: DLQ depth goes to 0 in Prometheus and CloudWatch, `fulfillment_messages_total{result="ok"}` jumps, and new invoices appear in S3.

Interview line: *"fix forward, then redrive the DLQ."*

### 6.5 A CloudWatch dashboard (20 min)

Build a dashboard named **ShopLite** with:

- EC2 CPU + `CWAgent` memory
- SQS sent vs DLQ visible
- DynamoDB latency
- `ShopLite` `orders_created_total` stacked by payment_method
- A **Logs Insights widget** with the ERROR query

Compare it with the Grafana dashboard. What's easier where?

### 6.6 Break it

On the box, run `sudo systemctl stop amazon-cloudwatch-agent`. Over the next ~5 minutes `mem_used_percent` stops arriving and your memory alarm goes to **INSUFFICIENT_DATA**. Look at its `treat_missing_data` setting.

Start the agent again with `sudo systemctl start amazon-cloudwatch-agent`.

Interview line: *"missing data is a signal; decide on purpose how alarms treat it."*

### Check yourself

1. Why does EC2 need an agent for memory metrics?
2. What is EMF and why is it cheaper than `PutMetricData` at scale?
3. What does `treat_missing_data` decide?
4. What's a DLQ redrive, and when is it safe to do one?

---

## Lab 7 — AWS X-Ray via OpenTelemetry (60 min)

### Concepts

- AWS's tracing service now accepts **OTLP directly**. The endpoint is `https://xray.<region>.amazonaws.com/v1/traces`. It accepts **HTTP only**, so you use the `otlp_http` exporter, and requests must be signed with **SigV4**, which is what `sigv4auth/xray` is for. The instance role needs `xray:PutTraceSegments`, which comes from `AWSXrayWriteOnlyAccess`.
- **Transaction Search** must be on (you enabled it in Lab 0). It stores **every span** as a structured log in the `aws/spans` log group and indexes a percentage (1% is free) as X-Ray trace summaries.
- **Application Signals** builds APM views from those spans: services, operations, latency, errors, faults, and a service map.
- No X-Ray SDK and no X-Ray daemon. The apps don't know X-Ray exists. That's the OTel argument again.

### 7.1 Check data is arriving (10 min)

In Prometheus:

- `rate(otelcol_exporter_sent_spans{exporter="otlp_http/xray"}[1m])` should be > 0.
- `rate(otelcol_exporter_send_failed_spans{exporter="otlp_http/xray"}[5m])` should be 0.

If it's failing, run `docker compose logs otel-collector | grep -i xray`. A message about Transaction Search not being enabled means step 4 of Lab 0 isn't finished.

### 7.2 Explore (35 min)

- **CloudWatch → Application Signals → Services.** Open `orders`: request rate, latency, faults (5xx) and errors (4xx) per operation. Open the **dependencies** tab and find `AWS::DynamoDB` and `AWS::SQS`.
- **Application Signals → Application Map** (or **Trace Map**): compare it with Jaeger's System Architecture.
- **Transaction Search**: use the visual editor to find spans where service = `payments` and duration > 500 ms. Then group by the `shop.payment_method` attribute. Inject `latency_ms=1500&only_method=upi` chaos first.
- **Traces**: open one. The same tree as in Jaeger, if that trace was in the sampled 25%.
- **Logs Insights on `aws/spans`**: run the bare `fields @timestamp, @message | limit 20` query and read a span as JSON. Spans are just logs here.

### 7.3 Exercise

Find one trace ID that exists in **both** Jaeger and X-Ray, and one that exists only in Jaeger. Explain why, pointing at `probabilistic_sampler/xray` in `config.aws.yaml`.

### 7.4 Break it

Remove `AWSXrayWriteOnlyAccess` from the role in the IAM console. Within a minute, `otelcol_exporter_send_failed_spans{exporter="otlp_http/xray"}` rises and the collector logs `AccessDenied`. Jaeger is unaffected. Run `terraform apply` to put the policy back (drift again).

### Check yourself

1. Why does the X-Ray exporter need `sigv4auth`, and why `otlp_http` rather than gRPC?
2. What does Transaction Search store, and where?
3. Jaeger vs X-Ray: when would a team pick each?

---

## Lab 8 — Amazon Managed Prometheus + Amazon Managed Grafana (75 min)

### Concepts

- **Amazon Managed Service for Prometheus (AMP)** is Prometheus-compatible storage and querying. You don't run the storage, but you still need something to scrape: here your own Prometheus does **`remote_write`** to it, signed with **SigV4** (see `scripts/render-aws-config.sh` → `.generated/prometheus.yml`). On EKS you'd often use AMP's managed collector instead.
- **`write_relabel_configs`** filter what leaves the box. Only the `shoplite` and `otel-spanmetrics` jobs are sent. AMP bills by samples ingested, so this is cost control.
- **Rules in AMP:** recording and alerting rules can run *inside* AMP, so they keep working if your box dies.
- **Amazon Managed Grafana (AMG)** is Grafana that AWS runs, with sign-in through **IAM Identity Center** (or SAML). It's not available in Mumbai; the nearest regions are Singapore, Tokyo, Seoul and Sydney. Using IAM Identity Center with it requires AWS Organizations. Your landing-zone lab already has both.

### 8.1 Remote write (20 min)

1. On the box, read `.generated/prometheus.yml` (the bottom block).
2. In local Prometheus:
    - `rate(prometheus_remote_storage_samples_total[1m])` = samples/sec going to AMP
    - `prometheus_remote_storage_samples_failed_total` should stay flat
    - `rate(prometheus_remote_storage_samples_dropped_total[1m])` = samples your relabel rule dropped
3. In Grafana, switch Explore to the **Amazon Managed Prometheus** datasource and run Lab 1 queries 3 and 5. Same answers, from AWS's storage.
4. Run `up` in both datasources. Why does AMP show fewer targets? (`write_relabel_configs`.)

### 8.2 Exercise: rules inside AMP (15 min)

Paste `solutions/amp-rules.tf` into Terraform and apply. Then open the AMP console → workspace → **Rules management**. Query `service:http_requests:rate5m` in Grafana via the AMP datasource. This series was computed by AWS, not by your Prometheus.

### 8.3 Amazon Managed Grafana (optional, 30 min)

Do this in a region AMG supports, e.g. **Asia Pacific (Singapore)**. Costs: 90-day free trial for up to 5 users, then $9 per active editor per month per workspace.

1. AMG console → **Create workspace** → authentication **AWS IAM Identity Center** → permission type **Service managed** → data sources: tick **Amazon Managed Service for Prometheus** and **Amazon CloudWatch**.
2. After it's created, **Assign new user or group**: pick your Identity Center user and make them **Admin**.
3. Open the workspace URL and sign in through Identity Center.
4. **Apps → AWS Data Sources → Amazon Managed Service for Prometheus**. Choose region **Asia Pacific (Mumbai)**, select `shoplite-lab` and add it. Do the same for CloudWatch (Mumbai).
5. Bring your dashboard over. In the EC2 Grafana: **Share → Export → Export for sharing externally → Save to file**. In AMG: **Dashboards → New → Import**, then pick the AMP datasource when asked.
6. Compare: who patches AMG, who manages users, what it costs.

### 8.4 Break it

Detach `AmazonPrometheusRemoteWriteAccess` from the role. `prometheus_remote_storage_samples_failed_total` starts rising, and the Prometheus logs show 403s. Meanwhile local Prometheus keeps everything, so nothing is lost while AMP rejects writes; Prometheus retries from its WAL. Run `terraform apply` to repair it.

### Check yourself

1. Does AMP scrape your targets?
2. What controls the AMP bill, and how did we limit it?
3. Why would a team pay for AMG instead of running Grafana themselves?

---

## Lab 9 — Datadog (60 min)

### Concepts

- One **Agent** per host collects host and container metrics, runs **integrations**, receives traces and logs (including **OTLP**), and forwards everything to your **Datadog site**.
- **Unified service tagging:** `env`, `service`, `version`.
- **The AWS integration** is a separate path with no agent involved. A CloudFormation template creates an **IAM role that Datadog's AWS account assumes** (cross-account access with an external ID), so Datadog can pull CloudWatch metrics such as SQS, DynamoDB and EC2, plus tags. The same template can also deploy a Forwarder Lambda for logs.
- **Cost drivers:** hosts, custom metrics (cardinality again), indexed logs, ingested spans.

### 9.1 Sign up and connect the agent (20 min)

1. Start a **14-day free trial** at datadoghq.com and remember your **site**: the URL you log in at, e.g. `us5.datadoghq.com`. Then go to **Organization Settings → API Keys**.
2. On the box, edit `/opt/shoplite/stack/.env`:
   ```
   COMPOSE_FILE=docker-compose.yml:docker-compose.aws.yml:docker-compose.datadog.yml
   DD_API_KEY=...
   DD_SITE=us5.datadoghq.com
   ```
3. Run `docker compose up -d`, then `docker compose exec datadog-agent agent status`. Check for: API key valid, OTLP enabled, and 4 openmetrics instances `[OK]`.
4. Read `config.datadog.yaml`: the collector now sends to Jaeger, Loki, AWS **and** Datadog. No code changed.

### 9.2 Add the AWS integration (15 min)

Datadog → **Integrations → Amazon Web Services → Add AWS account**, choose the **CloudFormation** quick-create option, launch it in your AWS account and wait for the stack to finish. Allow up to ~10 minutes for data.

Then find `aws.sqs.approximate_number_of_messages_visible` in Datadog. It's the same DLQ number you've now seen four ways.

### 9.3 Explore (20 min)

- **APM → Services**: gateway, orders, payments, fulfillment. Open a checkout trace and confirm the SQS hop to fulfillment is there.
- **Logs**: `service:fulfillment status:error`, then use the `receive_count` facet.
- **Infrastructure → Containers** and **Host map** for the EC2 instance.
- **Monitors → New → Metric**: alert on the DLQ metric above being > 0. Trigger it with the poison chaos.

### 9.4 Stop

Set `COMPOSE_FILE` back to `docker-compose.yml:docker-compose.aws.yml`, run `docker compose up -d --remove-orphans`, and delete the Datadog CloudFormation stack in your AWS account.

### Check yourself

1. What did you change in the app to add Datadog?
2. Agent vs AWS integration: which data comes from where?
3. Why does Datadog's AWS role use an external ID?

---

## Lab 10 — Capstone: a hidden incident (60 min)

Start it without reading the scenario code:

```bash
curl -X POST http://$H:8002/chaos/scenario/mystery
curl -X POST http://$H:8003/chaos/scenario/mystery
```

Wait 5 minutes. A product manager says: *"Checkout feels slow for some customers, and finance says some invoices are missing."* Fill this in, with **at least one piece of evidence from each of**: Prometheus/Grafana, Loki or CloudWatch Logs, Jaeger or X-Ray, and an AWS-native signal (SQS metrics, alarm, or Application Signals).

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

**If you're stuck:**

- Dashboard golden signals, then *Payment provider p95 by payment method*
- `sqs_messages_visible`
- Lab 3 query 6 or Lab 6's Logs Insights parse query
- Jaeger `shop.receive_count=3`

End with:

```bash
curl -X POST http://$H:8002/chaos/reset
curl -X POST http://$H:8003/chaos/reset
```

Then redrive the DLQ (Lab 6.4) and check the Answer key.

---

## Teardown (15 min)

```bash
cd terraform && terraform destroy
```

Then remove the things Terraform didn't create:

- **Amazon Managed Grafana** workspace (Singapore), if you made one.
- **Datadog** CloudFormation stack, if you didn't already.
- **Transaction Search**: it's an account-level setting. Turn it off in CloudWatch if you won't use it again, and set a retention period on (or delete) the `aws/spans` and `/aws/application-signals/data` log groups if they exist.
- Check **Billing → Cost Explorer** tomorrow, filtered by tag `Project = shoplite-observability-lab`. Cost allocation tags must be activated in Billing for the tag filter to work.

---

## Interview questions you can now answer

1. **How do containers on EC2 get AWS credentials?** The instance role through IMDSv2. Containers need hop limit 2. No keys in config.
2. **Why didn't EC2 show memory?** The hypervisor can't see guest memory. Install the CloudWatch agent → `CWAgent` namespace.
3. **What's EMF?** A structured log format that CloudWatch turns into metrics. It's async, cheap at volume, with no `PutMetricData` calls.
4. **How do you trace through SQS?** Inject W3C context into message attributes on send and extract it on receive. Use producer/consumer spans. Many libraries don't do it for you.
5. **How do you monitor an async worker?** Queue depth, age of oldest message, DLQ depth, processing success/failure, and end-to-end lag. Not HTTP metrics.
6. **What happens to a message that keeps failing?** It becomes visible again after the visibility timeout. After `maxReceiveCount` it moves to the DLQ. Fix forward, then redrive.
7. **X-Ray vs Jaeger?** X-Ray is managed, integrated with CloudWatch/Application Signals, IAM-secured and pay-per-use. Jaeger is self-hosted and portable. With OTel you can send to both.
8. **What do you need to send OTel traces to X-Ray?** Transaction Search enabled, the `otlp_http` exporter to the X-Ray endpoint, `sigv4auth`, and `xray:PutTraceSegments`.
9. **AMP vs self-hosted Prometheus?** AMP gives managed, durable, scalable storage and rules, with IAM and pay per sample. You still need scraping (remote_write or the managed collector). Filter with `write_relabel_configs`.
10. **What does Amazon Managed Grafana need?** IAM Identity Center (which needs Organizations) or SAML, and a supported region. It's priced per active user.
11. **How do you keep CloudWatch/Datadog bills down?** Limit custom metric dimensions, sample traces per backend, set log retention, filter at the collector, and control log indexing.
12. **How does Datadog read your AWS account?** A cross-account IAM role with an external ID, created by CloudFormation.
13. **Composite alarm, why?** It cuts noise by combining conditions (unhealthy AND memory high) before paging.
14. **What's `treat_missing_data`?** It decides how an alarm reads gaps: breaching, not breaching, ignore, or missing. Pick it on purpose.
15. **A customer says invoices are missing. Walk me through it.** DLQ depth → failure logs (Logs Insights / Loki) → a failed consumer span with `receive_count=3` → find the common factor (amount > ₹4,000) → fix → redrive → add an alert on the DLQ and on fulfillment lag.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| UIs time out | Your IP changed → `terraform apply`. Or the bootstrap isn't finished → `sudo tail /var/log/shoplite-bootstrap.log` |
| `aws ssm start-session` fails | Install the Session Manager plugin; wait 2–3 min after the instance starts; check the role has `AmazonSSMManagedInstanceCore` |
| Containers log "Unable to locate credentials" / Prometheus restarting | IMDS hop limit isn't 2 → `terraform apply` |
| X-Ray exporter failing | Transaction Search not enabled, or `AWSXrayWriteOnlyAccess` missing |
| Nothing in `/shoplite/app` | `docker compose logs otel-collector \| grep -i cloudwatch`; check the role has `CloudWatchAgentServerPolicy` |
| `ShopLite` namespace empty | EMF metrics appear after a few minutes, and only for metrics that have data |
| CloudWatch DLQ alarm slow | SQS metrics are published every few minutes. Prometheus (15 s) is faster |
| Grafana CloudWatch/AMP datasource errors | `docker compose exec grafana env \| grep -E "AWS_REGION\|AMP"`; re-run `/opt/shoplite/deploy.sh` |
| AMG workspace creation fails on identity | IAM Identity Center/Organizations not set up for this account. Follow AMG's "Use AWS IAM Identity Center" doc |
| Datadog shows nothing | `agent status`: API key valid? Right `DD_SITE`? |
| Out of memory / slow box | `docker stats`; use t3.large or bigger |
| Practising offline for free | On a laptop: `cd stack && docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build` (moto emulates DynamoDB, SQS and S3; no CloudWatch/X-Ray/AMP) |

---

## Answer key

**Lab 0:**

1. Role credentials are temporary and rotate automatically, and nothing secret sits on disk or in Git.
2. The IMDSv2 token comes from a PUT whose response TTL is the hop limit. Docker's bridge adds a hop. IMDSv1 needed no token.
3. SSM Session Manager.
4. Drift between the real instance and the Terraform configuration.

**Lab 1:**

1. A raw counter's value depends on process start time; only its rate means anything.
2. Buckets add up across instances; quantiles don't.
3. Worker failures never produce HTTP 5xx; the DLQ is where they show.
4. A process that translates another system's state into `/metrics`.

**Lab 2:**

1. Nowhere; it queries datasources.
2. Instance role, `authType: default`.
3. CloudWatch publishes SQS metrics every few minutes; Prometheus scrapes our exporter every 10 s.

**Lab 3 exercise:**

```
sum(count_over_time({service_name="fulfillment"} |= "fulfillment failed" [5m]))
/
sum(count_over_time({service_name="fulfillment"} |~ "fulfillment failed|order fulfilled" [5m]))
```

**Lab 3 check:**

1. Labels define indexed streams; metadata is stored per line, unindexed.
2. To keep the index tiny and storage cheap.
3. Turns a parsed field into the sample value for a range aggregation.

**Lab 4:**

1. The SQS instrumentation creates the send span but doesn't put context into the message; we inject and extract via message attributes ourselves.
2. The producer span wraps the send in `orders`; the consumer span wraps the processing in `fulfillment`, parented to the producer's context.
3. `sigv4auth` signs requests with the instance role; `resourcedetection/ec2` adds `cloud.*` and `host.*` attributes from instance metadata.
4. Jaeger here is free and local; X-Ray is billed by volume.

**Lab 5:**

1. It includes queue waiting time after the user already got a response.
2. `aws.request_id`.
3. **Break it:** `payments.provider_charge`, only for `shop.payment_method=upi`.

**Lab 6:**

1. Memory is inside the guest OS.
2. Metrics ride on log ingestion, with no per-call API costs or throttling.
3. Whether gaps count as breaching.
4. Moving messages from the DLQ back to the source queue; safe once the cause is fixed and processing is idempotent.

**Lab 7:**

1. The endpoint requires SigV4 and only speaks HTTP.
2. Every span as a structured log in `aws/spans`, plus indexed summaries.
3. X-Ray for AWS-managed and integrated; Jaeger for self-hosted and portable.
4. **Exercise:** only ~25% of trace IDs pass the probabilistic sampler for X-Ray.

**Lab 8:**

1. No; your Prometheus scrapes and remote-writes (or AMP's managed collector scrapes on EKS).
2. Samples ingested, plus query and storage; limited with `write_relabel_configs`.
3. No patching, scaling or user management; SSO built in.

**Lab 9:**

1. Nothing in the app; collector config + compose overlay only.
2. The agent sends host, container, APM, logs and the openmetrics scrapes; the AWS integration pulls CloudWatch metrics and tags.
3. To prevent the "confused deputy" problem, where someone else tricks Datadog into reading your account.

**Capstone:** two independent problems.

- **Slow checkout for card payments only.** `payments.provider_charge` gets about +1.2 s when `shop.payment_method=card`. Payment provider p95 for card ≈ 2.4 s (bucket interpolation); UPI, netbanking and wallet are normal. If you added `HighLatencyP95` in Lab 1, it fires.
- **Missing invoices for orders above ₹4,000.** `invoice.render` raises "invoice template overflow". Messages fail 3 times and land in the DLQ. `OrdersInDeadLetterQueue` and the CloudWatch `shoplite-dlq-not-empty` alarm fire. HTTP metrics stay green. The smallest failed amount in logs is just above 4,000.
- **To the PM:** "Card payments are about a second slower than normal because of our payment provider integration; other methods are fine. Separately, invoices for orders over ₹4,000 failed to generate. We've fixed it and are re-processing them now, so no orders were lost."
- **Recovery:** reset chaos (= deploy the fix) → DLQ redrive → confirm invoices in S3.
- **Prevention:**
    - p95 alert per payment method (spanmetrics)
    - DLQ alarm already caught it, so make sure it pages someone
    - an alert on `fulfillment_lag_seconds` p95
    - a test for large orders