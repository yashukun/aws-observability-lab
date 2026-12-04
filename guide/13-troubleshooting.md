# Troubleshooting

[Back to start](README.md)

Find your symptom, then try the fix. Most problems come down to **your IP changed**, **the bootstrap hasn't finished** or **a permission is missing**.

---

## Can't reach things

| Symptom | Likely cause | Fix |
|---|---|---|
| Web UIs time out | Your home IP changed | 💻 `terraform apply` (updates the security group) |
| Web UIs time out right after `apply` | Bootstrap not finished | 🖥️ `sudo tail /var/log/shoplite-bootstrap.log`, wait for `=== bootstrap complete` |
| Web UIs time out after a stop/start | The instance's public IP changed | 💻 `terraform apply -refresh-only -auto-approve`, then `terraform output urls` and update `$H` |
| `aws ssm start-session` fails | Plugin missing, or instance just started | Install the Session Manager plugin; wait 2–3 min after start; check the role has `AmazonSSMManagedInstanceCore` |
| `curl http://$H:...` fails with "no host" | `$H` is empty in this terminal | `export H=<your IP>` again |
| Any `aws` command says "Unable to locate credentials" on your **laptop** | `AWS_PROFILE` not set in this terminal, or SSO login expired | `export AWS_PROFILE=...`, `aws sso login` |

## Credentials and permissions on the box

| Symptom | Likely cause | Fix |
|---|---|---|
| Containers log "Unable to locate credentials" / Prometheus keeps restarting | IMDS hop limit isn't 2 | 💻 `terraform apply`, then 🖥️ restart the affected services |
| X-Ray exporter failing | Transaction Search not enabled, or `AWSXrayWriteOnlyAccess` missing | Enable Transaction Search ([Lab 0.5](01-lab0-deploy.md#05-turn-on-cloudwatch-transaction-search-now)); `terraform apply` |
| Nothing in `/shoplite/app` log group | CloudWatch logs exporter failing | 🖥️ `docker compose logs otel-collector \| grep -i cloudwatch`; check the role has `CloudWatchAgentServerPolicy` |
| Grafana CloudWatch / AMP datasource errors | Missing environment | 🖥️ `docker compose exec grafana env \| grep -E "AWS_REGION\|AMP"`; re-run `/opt/shoplite/deploy.sh` |

## Data looks missing or late

| Symptom | Likely cause | Fix |
|---|---|---|
| `ShopLite` namespace empty | EMF metrics take a few minutes, and only appear for metrics that have data | Wait 5 min; make sure chaos or traffic is producing data |
| CloudWatch DLQ alarm slow | SQS publishes metrics every few minutes | Normal. Prometheus (15 s) is always faster |
| No errors to look at in Loki / Logs Insights | Chaos was reset (e.g. after a restart) | 💻 `curl -X POST "http://$H:8003/chaos?fail_over_inr=3000"` |
| A trace isn't in X-Ray | Only ~25% of traces go to X-Ray | Normal. Try another trace ID |

## Lab-specific

| Symptom | Likely cause | Fix |
|---|---|---|
| AMG workspace creation fails on identity | IAM Identity Center / Organizations not set up | Follow AMG's "Use AWS IAM Identity Center" doc, or skip the optional Lab 8.3 |
| Datadog shows nothing | Wrong key or site | 🖥️ `docker compose exec datadog-agent agent status`: is the API key valid? Is `DD_SITE` right? |
| My edits on the box disappeared | You ran `redeploy` | It resets the box to your laptop copy. Make edits again or copy them to your laptop first |
| Box is slow / out of memory | Too small an instance | 🖥️ `docker stats`; use t3.large or bigger |

## Practise offline, for free

You can run the app and the open-source stack (Labs 1–5) on your laptop with no AWS account. **moto** emulates DynamoDB, SQS and S3. There's no CloudWatch, X-Ray or AMP.

💻 **Laptop**
```bash
cd stack
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build
```

Use `localhost` instead of `$H` (e.g. `export H=localhost`).
