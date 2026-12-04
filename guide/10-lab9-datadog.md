# Lab 9: Datadog

⏱️ **60 minutes** · Day 2 · Prerequisite: [Lab 8](09-lab8-amp-amg.md) done

[← Lab 8](09-lab8-amp-amg.md) · [Back to start](README.md) · [Next: Lab 10 →](11-lab10-capstone.md)

**By the end you'll be able to:** add a commercial observability platform **without changing any app code**, and explain the two ways Datadog gets AWS data.

---

## 📖 Concepts

- **The Datadog Agent** runs once per host. It collects host and container metrics, runs **integrations**, receives traces and logs (including **OTLP**), and forwards everything to your **Datadog site**.
- **Unified service tagging:** every piece of data carries `env`, `service` and `version`, so you can jump between metrics, traces and logs.
- **The AWS integration is a separate path, with no agent involved.** A CloudFormation template creates an **IAM role that Datadog's own AWS account assumes** (cross-account access, protected by an **external ID**). Datadog then pulls CloudWatch metrics (SQS, DynamoDB, EC2…) and tags. The same template can also deploy a Forwarder Lambda for logs.
- 💰 **Cost drivers:** hosts, custom metrics (cardinality again), indexed logs, ingested spans.

---

## 🛠️ Do it

### 9.1 Sign up and connect the agent (20 min)

1. 🌐 Start a **14-day free trial** at datadoghq.com.
   - Note your **site**: the address you log in at, e.g. `us5.datadoghq.com`.
   - Go to **Organization Settings → API Keys** and copy a key.
2. 🖥️ **Box** (as root):
   ```bash
   nano /opt/shoplite/stack/.env
   ```
   **Change** the existing `COMPOSE_FILE` line (don't add a second one) and add the two `DD_` lines:
   ```
   COMPOSE_FILE=docker-compose.yml:docker-compose.aws.yml:docker-compose.datadog.yml
   DD_API_KEY=<your API key>
   DD_SITE=<your site, e.g. us5.datadoghq.com>
   ```
3. Start it and check the agent:

   🖥️ **Box** (in `/opt/shoplite/stack`)
   ```bash
   docker compose up -d
   docker compose exec datadog-agent agent status
   ```

   ✅ **You should see:**
   - API key **valid**
   - **OTLP** enabled
   - 4 `openmetrics` instances showing `[OK]`
4. 📄 Read `config.datadog.yaml`. The collector now sends to Jaeger, Loki, AWS **and** Datadog. **No app code changed.**

### 9.2 Add the AWS integration (15 min)

1. 🌐 **Datadog → Integrations → Amazon Web Services → Add AWS account**
2. Choose the **CloudFormation** quick-create option and launch it in your AWS account.
3. Wait for the CloudFormation stack to finish. Allow up to **~10 minutes** for data.
4. In Datadog's **Metrics Explorer**, find `aws.sqs.approximate_number_of_messages_visible`.

   💡 It's the same DLQ number you've now seen **four ways**: Prometheus, Grafana→CloudWatch, CloudWatch, Datadog.

### 9.3 Explore (20 min)

- **APM → Services**: you should see `gateway`, `orders`, `payments`, `fulfillment`. Open a checkout trace and confirm the **SQS hop to fulfillment** is there.
- **Logs**: search `service:fulfillment status:error`, then use the `receive_count` facet.
- **Infrastructure → Containers** and **Host map**: find the EC2 instance.
- **Monitors → New Monitor → Metric**: alert when the DLQ metric above is **> 0**. Trigger it:

  💻 **Laptop**
  ```bash
  curl -X POST "http://$H:8003/chaos?fail_over_inr=3000"
  # once the monitor fires:
  curl -X POST "http://$H:8003/chaos/reset"
  ```
  Then redrive the DLQ again (see [Lab 6.4](07-lab6-cloudwatch.md#64-operate-the-dlq-like-on-call-15-min)).

### 9.4 Switch Datadog off

⚠️ Don't skip this. It stops data flowing to Datadog and removes the AWS role.

1. 🖥️ **Box**: edit `.env` and set `COMPOSE_FILE` back to:
   ```
   COMPOSE_FILE=docker-compose.yml:docker-compose.aws.yml
   ```
   Then:
   ```bash
   docker compose up -d --remove-orphans
   ```
2. 🌐 **AWS console → CloudFormation** → delete the Datadog stack.

---

## 🧠 Check yourself

<details><summary>1. What did you change in the app to add Datadog?</summary>

Nothing in the app. Only the collector config and a compose overlay.
</details>

<details><summary>2. Agent vs AWS integration: which data comes from where?</summary>

The agent sends host, container, APM, logs and the openmetrics scrapes. The AWS integration pulls CloudWatch metrics and tags.
</details>

<details><summary>3. Why does Datadog's AWS role use an external ID?</summary>

To prevent the "confused deputy" problem, where someone else tricks Datadog into reading your account.
</details>

---

[← Lab 8](09-lab8-amp-amg.md) · [Next: Lab 10, Capstone →](11-lab10-capstone.md)
