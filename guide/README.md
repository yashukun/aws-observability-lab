# Observability on AWS — a hands-on lab for beginners

Over two days you will deploy a small online shop called **ShopLite** to AWS, then learn to **watch it, break it, and debug it** with the tools real SRE and DevOps teams use.

| Day | Theme | Tools |
|---|---|---|
| **Day 1** | Open-source observability | Prometheus, Alertmanager, Grafana, Loki, OpenTelemetry, Jaeger |
| **Day 2** | AWS-native observability, plus a commercial tool | CloudWatch, X-Ray, Amazon Managed Prometheus, Amazon Managed Grafana, Datadog |

You don't need to know any of these tools yet. You do need to be comfortable typing commands in a terminal and to have an AWS account you can spend about **$10** in.

---

## How to use this guide

1. **Go in order.** Every lab builds on the previous one. Start with [Setup](00-setup.md), even if you're keen to start.
2. **Each lab has the same four parts:**
   - 📖 **Concepts**: short explanations of the ideas. Read these first.
   - 🛠️ **Do it**: numbered steps. After each step, **✅ You should see** tells you what success looks like.
   - 💥 **Break it**: you break something on purpose. **Don't skip these.** Watching a tool fail is the fastest way to understand it, and interviewers love asking about failures.
   - 🧠 **Check yourself**: questions with hidden answers. Try to answer before you click.
3. **Watch where each command runs.** Every code block is labelled:
   - 💻 **Laptop**: your own computer's terminal.
   - 🖥️ **Box**: the EC2 instance, through an SSM shell (you'll learn how in Lab 0).
   - 🌐 **Browser**: a web UI such as Grafana or the AWS console.
4. **Tick the checklist below** as you go, so you always know where you stopped.

> **Stuck?** Check [Troubleshooting](13-troubleshooting.md) first. Most problems are covered there.

---

## You need the lab code bundle

This guide drives a code bundle that is **not in this folder**. Before you start, make sure you have a copy with this layout:

| Folder | What's inside |
|---|---|
| `terraform/` | All the AWS infrastructure as code: VPC, EC2, IAM role, DynamoDB, SQS + DLQ, S3, CloudWatch log groups, AMP workspace, SNS, alarm, budget |
| `stack/app/` | The shop's Python services. Read `telemetry.py` first, then `orders.py` and `fulfillment.py` |
| `stack/config/` | Config for the OTel Collector, Prometheus, Alertmanager, Loki, Grafana and the CloudWatch agent |
| `stack/docker-compose*.yml` | The base stack plus overlays: `aws` (EC2), `local` (laptop, free), `datadog` |
| `solutions/` | Answers to the config exercises |

---

## The plan

Times are a guide, not a rule. If a lab takes you twice as long, that's fine: you're learning.

### Day 1: the open-source stack

| ✔ | Lab | Time | You'll be able to |
|---|---|---|---|
| ☐ | [Setup: before you start](00-setup.md) | 30 min | Install tools, understand costs and safety |
| ☐ | [Lab 0: Deploy to AWS](01-lab0-deploy.md) | 75 min | Run Terraform, get a shell with SSM, explain instance roles and IMDSv2 |
| ☐ | [Lab 1: Prometheus](02-lab1-prometheus.md) | 90 min | Write PromQL, recording rules and alerts, route alerts with Alertmanager |
| ☐ | [Lab 2: Grafana](03-lab2-grafana.md) | 60 min | Build dashboards with variables and provision them as code |
| | *Lunch* | | |
| ☐ | [Lab 3: Loki](04-lab3-loki.md) | 60 min | Write LogQL, use structured metadata, turn logs into metrics |
| ☐ | [Lab 4: OpenTelemetry](05-lab4-opentelemetry.md) | 90 min | Explain SDK vs Collector, follow a trace **through a queue** |
| ☐ | [Lab 5: Jaeger](06-lab5-jaeger.md) | 45 min | Read traces and find the slow span |

### Day 2: AWS-native tools, Datadog, and a real incident

| ✔ | Lab | Time | You'll be able to |
|---|---|---|---|
| ☐ | [Lab 6: CloudWatch](07-lab6-cloudwatch.md) | 2 h | Use agent metrics, EMF, Logs Insights, alarms → email, DLQ redrive |
| ☐ | [Lab 7: X-Ray](08-lab7-xray.md) | 60 min | Send OTel traces to X-Ray, use Transaction Search and Application Signals |
| | *Lunch* | | |
| ☐ | [Lab 8: Managed Prometheus + Managed Grafana](09-lab8-amp-amg.md) | 75 min | Use remote_write with SigV4, run rules in AMP, build dashboards in AMG |
| ☐ | [Lab 9: Datadog](10-lab9-datadog.md) | 60 min | Connect the Datadog Agent and AWS integration, use APM and monitors |
| ☐ | [Lab 10: Capstone incident](11-lab10-capstone.md) | 60 min | Debug a hidden incident using every tool |
| ☐ | [Teardown](12-teardown.md) | 15 min | **Destroy everything** and check the bill |

### Reference pages

- [Troubleshooting](13-troubleshooting.md): symptoms and fixes
- [Cheat sheet](14-cheatsheet.md): ports, chaos commands, Docker commands, the best queries
- [Interview questions](15-interview-questions.md): what you can answer after this lab
- [Glossary](16-glossary.md): every acronym in plain English

---

## What you're building

```
  YOUR LAPTOP (browser, terraform, aws cli)
        |  HTTPS to AWS APIs              |  HTTP to the UIs, ONLY from your IP
        v                                 v
  +------------------------ EC2 t3.large (Ubuntu 24.04 + Docker) ------------------------+
  |                                                                                       |
  |   loadgen -> gateway -> orders -------------> payments        (fake customers +       |
  |                           |                                     the shop's services)  |
  |                           \__ SQS "order-paid" __> fulfillment worker                 |
  |                                                                                       |
  |   Every service:  /metrics (pulled)  +  traces & logs (pushed) -> OTel Collector      |
  |                                                                                       |
  |   Prometheus   Alertmanager   Loki   Jaeger   Grafana          (Day 1, open source)   |
  +---------------------------------------------------------------------------------------+
        |          |          |            |             |               |
        v          v          v            v             v               v
    DynamoDB    SQS+DLQ    S3 invoices  CloudWatch     X-Ray       Amazon Managed
    (orders)    (events)               (logs, metrics, (traces)     Prometheus
                                        alarms->email)                  |
                                                                        v
                                                         Amazon Managed Grafana (optional)
```

### How the shop works

1. A **load generator** (`loadgen`) pretends to be customers, so there is always traffic.
2. `gateway` → `orders` → `payments` is a **synchronous** chain of HTTP calls. The customer waits for all of it.
3. `orders` saves each order in **DynamoDB** (a database). Once the order is paid, it sends a message to an **SQS queue**.
4. The `fulfillment` worker reads the message, writes an invoice file to **S3** (file storage) and marks the order fulfilled. This part is **asynchronous**: the customer already got their response.
5. If a message fails 3 times, SQS moves it to a **dead-letter queue (DLQ)** so it doesn't block everything else.

That async hop through SQS is where most real-world debugging pain lives, so this lab is built around it.

---

## About testing

The app and the open-source stack were run end to end against a local AWS emulator (moto). That covered every PromQL and LogQL query, the trace propagation through SQS, the dead-letter queue, the dashboards and the capstone. The Terraform and every Collector, Prometheus and Grafana config were checked with the real tools.

What **could not** be tested without a real AWS account: the EC2 boot, and data actually arriving in CloudWatch, X-Ray, Managed Prometheus and Managed Grafana. If something on that side doesn't behave as described, start with [Troubleshooting](13-troubleshooting.md).

---

**Ready?** → [Setup: before you start](00-setup.md)
