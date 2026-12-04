# Lab 2: Grafana

⏱️ **60 minutes** · Day 1 · Prerequisite: [Lab 1](02-lab1-prometheus.md) done

[← Lab 1](02-lab1-prometheus.md) · [Back to start](README.md) · [Next: Lab 3 →](04-lab3-loki.md)

**By the end you'll be able to:** build a dashboard with variables, export it as code, query AWS from Grafana, and send Grafana alerts.

---

## 📖 Concepts

- **Grafana stores no data.** It only *queries* **datasources** and draws the results. This Grafana has 5:

  | Datasource | Defined in |
  |---|---|
  | Prometheus, Loki, Jaeger | `config/grafana/provisioning/datasources/datasources.yml` |
  | CloudWatch, Amazon Managed Prometheus | `config/grafana/aws/datasources-aws.yml` |

- The AWS datasources sign in with the **instance role** (`authType: default`, `sigV4AuthType: default`). No keys.
- **Provisioning** = datasources and dashboards defined in files, loaded at startup. That's "dashboards as code".
- **Correlations** let you jump between signals: metric → trace (exemplars), log → trace, trace → logs. They're wired up in the datasource file; read its comments.
- **Variables** turn one dashboard into many: pick a service from a dropdown and every panel follows.

---

## 🛠️ Do it

### 2.1 Tour the ready-made dashboard

🌐 **Grafana** (`:3000`) → **Dashboards → Observability Lab → ShopLite - Service Overview**

For each panel, open the menu → **Edit** and look at its query. Look for:

- **Latency percentiles**: the small diamonds are **exemplars**. Click one: it opens that exact request in Jaeger.
- **Async fulfillment** row: queue depth, results, lag. Since the poison chaos from Lab 1 is still on, you should see failures here.
- **Red dashed lines** are **annotations**: Loki marks every time chaos settings changed.

### 2.2 Build your own dashboard

🌐 **Grafana** → **Dashboards → New → New dashboard**

**Step 1: create the variable first.** **Dashboard settings → Variables → Add variable**:
- Type: **Query**, Name: `service`, Datasource: Prometheus
- Query: `label_values(http_requests_total, service)`
- Turn on **Multi-value** and **Include All option**; set **Custom all value** to `.+`

**Step 2: add these panels.** Use `$service` in your queries, e.g. `{service=~"$service"}`:

| # | Panel | Type | Hint |
|---|---|---|---|
| 1 | Requests/sec by service | Time series | Lab 1 query 3 |
| 2 | Error ratio | Stat | Lab 1 query 6. Add thresholds: green / orange / red |
| 3 | p50 / p95 / p99 latency | Time series | Lab 1 query 5, three times with 0.5, 0.95, 0.99. Turn **Exemplars** on |
| 4 | DLQ depth | Time series or Stat | `sqs_messages_visible{queue="order-paid-dlq"}` |
| 5 | Warnings and errors | Logs (Loki datasource) | `{service_name=~"$service"} \| detected_level=~"warn\|error"` |

**Step 3: save it**, then **Export → Export as JSON**. Compare it with `stack/config/grafana/dashboards/shoplite-overview.json`, which `stack/scripts/make_dashboard.py` generates. That's how dashboards become code.

### 2.3 Your first AWS panel

Add a panel to your dashboard, with the **CloudWatch** datasource:

| Field | Value |
|---|---|
| Namespace | `AWS/SQS` |
| Metric | `ApproximateNumberOfMessagesVisible` |
| Dimension | `QueueName = shoplite-order-paid-dlq` |
| Statistic | Maximum |

Put it next to your Prometheus DLQ panel. **Same truth, two sources.** The CloudWatch one lags a few minutes behind. Why? (Question 3 below.)

### 2.4 Grafana alert to a contact point

1. **Alerting → Contact points → Add contact point**: type **Webhook**, URL `http://alert-sink:9000/alert`.
2. **Alerting → Alert rules → New alert rule** with this query and condition:
   ```
   sum(rate(orders_created_total{status="payment_failed"}[1m])) * 60 > 5
   ```
   Send it to your new contact point.
3. Trigger it:

   💻 **Laptop**
   ```bash
   curl -X POST "http://$H:8002/chaos?error_rate=0.5"
   ```
4. Watch it arrive in `docker compose logs -f alert-sink` on the box, then reset:

   💻 **Laptop**
   ```bash
   curl -X POST "http://$H:8002/chaos/reset"
   ```

---

## 💥 Break it: a broken datasource

🖥️ **Box** (as root, in `/opt/shoplite/stack`)
```bash
nano config/grafana/provisioning/datasources/datasources.yml
# change the Prometheus URL to http://prometheus:9999
docker compose restart grafana
```

🌐 **Grafana** → **Connections → Data sources → Prometheus → Test**. Read the error, and look at how your dashboards look now.

**Put it back** (port `9090`) and restart Grafana again.

---

## 🧠 Check yourself

<details><summary>1. Where does Grafana store metrics? (Trick question.)</summary>

Nowhere. It queries datasources.
</details>

<details><summary>2. How does this Grafana authenticate to CloudWatch?</summary>

With the EC2 instance role (`authType: default`). No keys.
</details>

<details><summary>3. Why might a CloudWatch panel lag behind a Prometheus one?</summary>

CloudWatch publishes SQS metrics every few minutes. Prometheus scrapes our exporter every 10 seconds.
</details>

---

[← Lab 1](02-lab1-prometheus.md) · [Next: Lab 3, Loki →](04-lab3-loki.md)
