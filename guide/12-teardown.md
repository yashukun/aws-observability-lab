# Teardown: destroy everything

⏱️ **15 minutes** · ⚠️ **Do not skip this.** It's the only way this lab gets expensive.

[← Lab 10](11-lab10-capstone.md) · [Back to start](README.md)

---

## 1. Destroy what Terraform created

💻 **Laptop**
```bash
cd terraform
terraform destroy        # type "yes" when asked
```

✅ **You should see** `Destroy complete! Resources: NN destroyed.`

## 2. Remove what Terraform didn't create

- [ ] **Amazon Managed Grafana** workspace in **Singapore**, if you made one (Lab 8.3). Switch the console region to Singapore to find it.
- [ ] **Datadog** CloudFormation stack, if you didn't delete it in Lab 9.4.
- [ ] **Transaction Search** is an account-level setting. If you won't use it again:
  - turn it off in **CloudWatch → Application Signals → Transaction Search**
  - set a retention period on (or delete) the `aws/spans` and `/aws/application-signals/data` log groups, if they exist
- [ ] Any **alarms** you made by hand in the console (Lab 6.3) that weren't in Terraform.

## 3. Check the bill tomorrow

🌐 **Billing → Cost Explorer**, filtered by tag `Project = shoplite-observability-lab`.

> 💡 The tag filter only works if **cost allocation tags** are activated in **Billing → Cost allocation tags**. If you can't see the tag, filter by service instead.

---

## 🎉 You're done

You've deployed a real app on AWS, and observed it with:
Prometheus · Alertmanager · Grafana · Loki · OpenTelemetry · Jaeger · CloudWatch · X-Ray · Amazon Managed Prometheus · Amazon Managed Grafana · Datadog.

**Next:** go through the [interview questions](15-interview-questions.md) and try to answer each one out loud before reading the answer.

**Want to practise again for free?** Run the stack on your laptop with no AWS at all. See the last row of [Troubleshooting](13-troubleshooting.md).
