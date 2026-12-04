# Lab 0: Deploy ShopLite to AWS

⏱️ **75 minutes** · Day 1 · Prerequisite: [Setup](00-setup.md) done

[← Setup](00-setup.md) · [Back to start](README.md) · [Next: Lab 1 →](02-lab1-prometheus.md)

**By the end you'll be able to:** create the whole environment with one Terraform command, get a shell on the server without SSH, and explain how containers get AWS credentials safely.

---

## 📖 Concepts

**Terraform.** You describe infrastructure in `.tf` files. `terraform plan` shows what *would* change; `terraform apply` makes it so. If someone changes something by hand, the next `plan` shows the difference. That's called **drift**.

**Instance role and instance profile.** Instead of putting access keys on the server, you attach an **IAM role** to the EC2 instance. The instance then gets **temporary** credentials automatically, and everything on it (the app, Prometheus, Grafana, the collector) uses them.
Open `terraform/iam.tf` and look for:
- **Managed policies** (written by AWS) for the CloudWatch agent, X-Ray and AMP.
- An **inline least-privilege policy** for the app: only `PutItem`, `GetItem` and `UpdateItem` on one table, and only 5 SQS actions on two queues. "Least privilege" means the app can do exactly what it needs and nothing more.

**IMDSv2 (Instance Metadata Service v2).** The instance gets its credentials from a special address, `169.254.169.254`. Version 2 first asks for a session token with a PUT request. That response has a "hop limit": how many network hops it can travel.
- Default hop limit = **1**. Docker's bridge network adds one hop, so **containers get nothing**.
- Terraform sets it to **2**, so containers work. You'll break this on purpose in step 0.5.

**SSM Session Manager.** Gives you a shell on the instance through the SSM agent and IAM. No SSH keys, no open port 22, and every session is logged.

**User data.** A script that runs **once**, on the instance's first boot. Here it's `terraform/user_data.sh.tftpl`, and it:
1. installs Docker and the CloudWatch agent
2. downloads the lab bundle from S3
3. writes `.env` from Terraform's outputs
4. starts everything with `/opt/shoplite/deploy.sh`

---

## 🛠️ Do it

### 0.1 Check your prerequisites

💻 **Laptop**
```bash
aws sts get-caller-identity     # must work
terraform version               # ≥ 1.10
```

### 0.2 Configure and plan

💻 **Laptop**
```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
```

Open `terraform.tfvars` in an editor and set `alert_email` to your email address. Then:

💻 **Laptop**
```bash
terraform init
terraform plan
```

✅ **You should see** a plan to create about **35 resources**. Don't just scroll past it. Try to find:
- the IAM policy
- the SQS **redrive policy** (it sends failed messages to the DLQ)
- `metadata_options` on the instance (the hop limit)

### 0.3 Apply

💻 **Laptop**
```bash
terraform apply      # type "yes" when asked
```

Then, straight away:

1. **Confirm the SNS email.** Look for "AWS Notification - Subscription Confirmation" in your inbox and click the link. Without this, alarms reach nobody.
2. **Wait 5–7 minutes** for the server to set itself up. You can watch it happen:

💻 **Laptop**: open a shell on the box
```bash
$(terraform output -raw shell)
```

🖥️ **Box**
```bash
sudo tail -f /var/log/shoplite-bootstrap.log    # wait for "=== bootstrap complete", then Ctrl+C
sudo -i
cd /opt/shoplite/stack
docker compose ps
```

✅ **You should see** every service `Up`, and gateway, orders, payments and fulfillment marked `(healthy)`.

> 💡 The bootstrap log also goes to CloudWatch Logs as `/shoplite/bootstrap`. That's handy when the box won't boot properly and you can't get a shell.

### 0.4 Open the web UIs

💻 **Laptop**
```bash
terraform output urls
```

Open each one in your browser:

| UI | Port | Notes |
|---|---|---|
| Grafana | 3000 | No login needed |
| Prometheus | 9090 | |
| Alertmanager | 9093 | |
| Jaeger | 16686 | |
| Shop | 8000/products | The shop's product list, as JSON |

Now **save the public IP in a variable**. Every later lab uses `$H`:

💻 **Laptop**
```bash
export H=<the IP address from the URLs above>
curl http://$H:8000/products      # quick test
```

> 💡 Like `AWS_PROFILE`, `$H` only lasts for this terminal. Set it again in new terminals, and after a stop/start (the IP changes).

### 0.5 Turn on CloudWatch Transaction Search now

You need this in Lab 7, and it takes a while to switch on, so do it now.

🌐 **AWS console** → **CloudWatch** → **Application Signals** → **Transaction Search** → **Enable Transaction Search**
- Tick **ingest spans as structured logs**
- Leave indexing at **1%** (free)

> ℹ️ Until it's on, the collector's X-Ray exporter logs errors. That's expected; ignore them for now.

### 0.6 How you'll work on the box

You'll use these all through the lab:

🖥️ **Box**
```bash
sudo -i                                       # become root
cd /opt/shoplite/stack                        # the stack lives here
nano <file>                                   # edit a file (Ctrl+O save, Ctrl+X exit)
docker compose up -d --build <service>        # after changing APP CODE
docker compose restart <service>              # after changing a CONFIG file
docker compose logs --tail 50 <service>       # read a service's logs
```

`docker compose` needs no `-f` flags because `.env` sets `COMPOSE_FILE` for you.

**Resetting the box.** Your laptop copy is the clean one. To reset the box to it:

💻 **Laptop**
```bash
terraform apply
$(terraform output -raw redeploy)
```

⚠️ **This overwrites any edits you made on the box.**

### 0.7 Find what Terraform created

🌐 **AWS console**: find each resource and match it to its Terraform resource:

| Service | Look at | What to notice |
|---|---|---|
| DynamoDB | `shoplite-orders` → **Explore table items** | Orders are arriving |
| SQS | `shoplite-order-paid` → **Monitoring**, then the **Dead-letter queue** tab | The redrive policy: `maxReceiveCount = 3` |
| S3 | `shoplite-invoices-…` → `invoices/` | One text file per fulfilled order |
| IAM | Roles → `shoplite-lab-ec2` | 6 managed policies and the inline `shoplite-app` policy |

### 0.8 Prove the role, not keys, does the work

🖥️ **Box**
```bash
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
aws sts get-caller-identity
grep -ri "AKIA" /opt/shoplite/stack || echo "no access keys anywhere"
```

✅ **You should see:**
- the role name from the metadata service
- an **assumed-role** ARN like `.../shoplite-lab-ec2/i-...`
- `no access keys anywhere` (`AKIA` is how AWS access keys start)

---

## 💥 Break it: IMDS hop limit 1

Set the hop limit back to the default of 1 by hand:

💻 **Laptop** (in `terraform/`)
```bash
aws ec2 modify-instance-metadata-options \
  --instance-id $(terraform output -raw instance_id) \
  --http-put-response-hop-limit 1 --http-tokens required
```

Force the containers to look up credentials again:

🖥️ **Box** (as root, in `/opt/shoplite/stack`)
```bash
docker compose restart orders fulfillment prometheus
docker compose logs --tail 20 orders fulfillment prometheus
```

✅ **You should see:**
- "Unable to locate credentials" from every AWS call in a container
- Prometheus won't even start, because its remote_write to AWS needs credentials
- checkout requests return 500 errors

**Now fix it the infrastructure-as-code way:**

💻 **Laptop**
```bash
terraform plan      # Terraform spots the DRIFT: hop limit 1 → 2
terraform apply
```

🖥️ **Box**
```bash
docker compose restart orders fulfillment prometheus
```

🎯 You've just debugged one of the most common container-on-EC2 problems (ECS and EKS hit it too), and seen why infrastructure-as-code catches manual changes.

---

## 🧠 Check yourself

<details><summary>1. Why is an instance role safer than putting access keys in <code>.env</code>?</summary>

Role credentials are temporary and rotate automatically. Nothing secret sits on disk or in Git.
</details>

<details><summary>2. Why does a container need hop limit 2 for IMDSv2, but not for IMDSv1?</summary>

The IMDSv2 token comes from a PUT request whose response can only travel "hop limit" hops. Docker's bridge network adds a hop. IMDSv1 needed no token at all.
</details>

<details><summary>3. How do you get a shell on an instance with no SSH key and no port 22?</summary>

SSM Session Manager.
</details>

<details><summary>4. What did <code>terraform plan</code> show after the manual change, and what's that called?</summary>

The difference between the real instance and the Terraform code. It's called **drift**.
</details>

---

[← Setup](00-setup.md) · [Next: Lab 1, Prometheus →](02-lab1-prometheus.md)
