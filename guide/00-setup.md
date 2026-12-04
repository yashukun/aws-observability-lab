# Setup: before you start

⏱️ **30 minutes** · Do this **before** Day 1, ideally the day before.

[← Back to start](README.md) · [Next: Lab 0 →](01-lab0-deploy.md)

---

## 1. Install the tools on your laptop

| Tool | Why you need it | Check it works |
|---|---|---|
| **AWS CLI v2** | Talk to AWS from your terminal | `aws --version` shows `aws-cli/2.x` |
| **Terraform ≥ 1.10** | Create all the AWS resources from code | `terraform version` |
| **Session Manager plugin** | Open a shell on the EC2 box without SSH | `session-manager-plugin` prints a "successfully installed" message |
| **A web browser** | All the UIs | — |
| **An email address you can open** | AWS sends alarm and budget emails | — |

Install links (search for these titles in the AWS and HashiCorp docs):

- "Installing or updating to the latest version of the AWS CLI"
- "Install Terraform"
- "Install the Session Manager plugin for the AWS CLI"

## 2. Sign in to AWS

Use a **sandbox** account, not a production one. You'll spend about $5–8.

If your organization uses IAM Identity Center (SSO):

💻 **Laptop**
```bash
aws configure sso                       # follow the prompts; give the profile a name
export AWS_PROFILE=<your-profile-name>
aws sts get-caller-identity
```

✅ **You should see** JSON with your `Account` number and an `Arn`. If you get an error, fix this before going on. Nothing else will work without it.

> 💡 `export AWS_PROFILE=...` only lasts for the current terminal window. Run it again whenever you open a new terminal.

## 3. Get the lab code

Make sure you have the code bundle (`terraform/`, `stack/`, `solutions/`). See [the README](README.md#you-need-the-lab-code-bundle). Keep this copy on your laptop as the **clean copy** you can always reset to.

---

## 💰 Cost and safety

Read this section before Lab 0.

### What it costs

Rough figures for **two ~8-hour days in Mumbai (ap-south-1)**, destroyed at the end. Check real prices on each service's pricing page.

| Item | Roughly |
|---|---|
| EC2 t3.large + 30 GB disk + public IPv4, ~16 hours | $1.5–2.5 |
| CloudWatch: logs, ~10 custom metrics, 1–3 alarms, agent metrics | under $1 |
| X-Ray spans via Transaction Search (25% sampled) | under $1 |
| Amazon Managed Prometheus ingestion (filtered) | about $1 |
| DynamoDB, SQS, S3 | cents |
| Amazon Managed Grafana (Lab 8, optional) | 90-day free trial for up to 5 users, then $9 per editor per month |
| Datadog | free 14-day trial |
| **Total** | **about $5–8, if you destroy everything at the end** |

### Safety rails Terraform builds for you

- 🔒 **No SSH and no port 22.** You get a shell through SSM Session Manager.
- 🔒 The web UIs are reachable **only from your current public IP address**.
- 🔒 **No access keys anywhere.** Everything uses the EC2 instance's IAM role.
- 📧 An **AWS Budget** emails you when you reach 80% of $15.
- 🧹 Buckets have `force_destroy`, so `terraform destroy` really removes everything.

### Overnight between Day 1 and Day 2

Stop the instance to save about half the EC2 cost.

💻 **Laptop** (from the `terraform/` folder)
```bash
# End of Day 1
aws ec2 stop-instances --instance-ids $(terraform output -raw instance_id)

# Morning of Day 2
aws ec2 start-instances --instance-ids $(terraform output -raw instance_id)
terraform apply -refresh-only -auto-approve   # the public IP changes; this updates the URLs
```

The containers start again on their own. If **your home IP** changed overnight, also run `terraform apply` so the security group lets you in.

### At the very end

**Always do the [Teardown](12-teardown.md).** Forgetting it is the only way this lab gets expensive.

---

## ✅ Setup checklist

- [ ] `aws sts get-caller-identity` works
- [ ] `terraform version` shows ≥ 1.10
- [ ] Session Manager plugin installed
- [ ] Lab code bundle on your laptop
- [ ] You've read Cost and safety

[Next: Lab 0, Deploy to AWS →](01-lab0-deploy.md)
