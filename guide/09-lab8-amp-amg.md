# Lab 8: Amazon Managed Prometheus + Amazon Managed Grafana

⏱️ **75 minutes** (45 min without the optional AMG part) · Day 2 · Prerequisite: [Lab 7](08-lab7-xray.md) done

[← Lab 7](08-lab7-xray.md) · [Back to start](README.md) · [Next: Lab 9 →](10-lab9-datadog.md)

**By the end you'll be able to:** send Prometheus data to AWS, run rules inside AWS, and (optionally) use AWS-hosted Grafana.

---

## 📖 Concepts

### Amazon Managed Service for Prometheus (AMP)

- Prometheus-compatible **storage and querying**, run by AWS. You don't manage disks or scaling.
- **AMP does not scrape your apps.** Something still has to collect the metrics. Here, your own Prometheus forwards everything with **`remote_write`**, signed with **SigV4** (see `scripts/render-aws-config.sh` → `.generated/prometheus.yml`). On EKS you'd often use AMP's managed collector instead.
- 💰 **`write_relabel_configs`** filter what leaves the box: only the `shoplite` and `otel-spanmetrics` jobs are sent. AMP bills per sample ingested, so this is cost control.
- **Rules in AMP:** recording and alerting rules can run *inside* AMP, so they keep working even if your box dies.

### Amazon Managed Grafana (AMG)

- Grafana that AWS runs and patches for you, with sign-in through **IAM Identity Center** (or SAML).
- ⚠️ **Not available in Mumbai.** The nearest regions are Singapore, Tokyo, Seoul and Sydney.
- Using IAM Identity Center requires **AWS Organizations**.

---

## 🛠️ Do it

### 8.1 Remote write (20 min)

1. 🖥️ **Box**: read how remote_write is configured (the block at the bottom):

   ```bash
   cat /opt/shoplite/stack/.generated/prometheus.yml
   ```

2. 🌐 **Prometheus** (your local one): check data is flowing to AWS:

   | Query | Meaning | Should be |
   |---|---|---|
   | `rate(prometheus_remote_storage_samples_total[1m])` | Samples/sec going to AMP | > 0 |
   | `prometheus_remote_storage_samples_failed_total` | Failed sends | flat |
   | `rate(prometheus_remote_storage_samples_dropped_total[1m])` | Samples your relabel rules dropped | > 0 |

3. 🌐 **Grafana → Explore** → switch datasource to **Amazon Managed Prometheus**. Run Lab 1 queries **3** and **5**.

   ✅ **You should see** the same answers, now from AWS's storage.

4. Run `up` in **both** datasources. **Why does AMP show fewer targets?**

   <details><summary>Show answer</summary>

   `write_relabel_configs` only sends the `shoplite` and `otel-spanmetrics` jobs to AMP.
   </details>

### 8.2 Exercise: rules inside AMP (15 min)

1. 💻 **Laptop**: copy the contents of `solutions/amp-rules.tf` into your `terraform/` folder, then:
   ```bash
   terraform apply
   ```
2. 🌐 **AMP console** → your workspace → **Rules management**. Your rules are there.
3. 🌐 **Grafana → Explore** (AMP datasource): query `service:http_requests:rate5m`.

   ✅ This series was **computed by AWS**, not by your Prometheus.

### 8.3 Amazon Managed Grafana (optional, 30 min)

> 💰 90-day free trial for up to 5 users, then $9 per active editor per month per workspace.
> ⚠️ Needs IAM Identity Center + AWS Organizations. Skip this part if your account doesn't have them.

🌐 Switch the AWS console region to **Asia Pacific (Singapore)**, then:

1. **Amazon Managed Grafana → Create workspace**
   - Authentication: **AWS IAM Identity Center**
   - Permission type: **Service managed**
   - Data sources: tick **Amazon Managed Service for Prometheus** and **Amazon CloudWatch**
2. When it's created: **Assign new user or group** → pick your Identity Center user → make them **Admin**.
3. Open the **workspace URL** and sign in through Identity Center.
4. **Apps → AWS Data Sources → Amazon Managed Service for Prometheus**
   - Region: **Asia Pacific (Mumbai)**
   - Select `shoplite-lab` → **Add**
   - Do the same for **CloudWatch** (Mumbai).
5. **Bring your dashboard over:**
   - In the EC2 Grafana: **Share → Export → Export for sharing externally → Save to file**
   - In AMG: **Dashboards → New → Import** → upload the file → pick the AMP datasource when asked
6. **Think about it:** who patches AMG? Who manages users? What does it cost compared to your EC2 Grafana?

---

## 💥 Break it: AMP rejects your writes

1. 🌐 **IAM → Roles → `shoplite-lab-ec2`** → detach `AmazonPrometheusRemoteWriteAccess`.
2. Watch:
   - 🌐 **Prometheus**: `prometheus_remote_storage_samples_failed_total` starts rising
   - 🖥️ **Box**: `docker compose logs prometheus` shows **403** errors
3. 💡 Your local Prometheus still has everything. Nothing is lost while AMP rejects writes, because Prometheus retries from its WAL (write-ahead log).
4. Repair:

   💻 **Laptop** (in `terraform/`)
   ```bash
   terraform apply
   ```

---

## 🧠 Check yourself

<details><summary>1. Does AMP scrape your targets?</summary>

No. Your Prometheus scrapes and remote-writes to it (or, on EKS, AMP's managed collector scrapes).
</details>

<details><summary>2. What controls the AMP bill, and how did we limit it?</summary>

Mostly samples ingested, plus queries and storage. We limited it with `write_relabel_configs`.
</details>

<details><summary>3. Why would a team pay for AMG instead of running Grafana themselves?</summary>

No patching, scaling or user management, and SSO is built in.
</details>

---

[← Lab 7](08-lab7-xray.md) · [Next: Lab 9, Datadog →](10-lab9-datadog.md)
