# Cheat sheet

[Back to start](README.md)

Keep this open in a tab while you work.

---

## Ports

| Port | What |
|---|---|
| 3000 | Grafana (no login) |
| 9090 | Prometheus |
| 9093 | Alertmanager |
| 16686 | Jaeger |
| 8000 | Gateway: the shop (`/products`, `/checkout`) |
| 8002 | Payments: chaos controls |
| 8003 | Fulfillment worker: `/metrics` and chaos controls |

## Chaos controls

💻 **Laptop** (needs `$H` set)

| Effect | Command |
|---|---|
| 30% of payments fail | `curl -X POST "http://$H:8002/chaos?error_rate=0.3"` |
| All payments +800 ms | `curl -X POST "http://$H:8002/chaos?latency_ms=800"` |
| Only UPI payments +1.5 s | `curl -X POST "http://$H:8002/chaos?latency_ms=1500&only_method=upi"` |
| Orders over ₹3,000 fail fulfillment (→ DLQ) | `curl -X POST "http://$H:8003/chaos?fail_over_inr=3000"` |
| Capstone mystery | `curl -X POST http://$H:8002/chaos/scenario/mystery` and the same on `:8003` |
| **Reset payments** | `curl -X POST "http://$H:8002/chaos/reset"` |
| **Reset fulfillment** | `curl -X POST "http://$H:8003/chaos/reset"` |

## Terraform

💻 **Laptop** (in `terraform/`)

```bash
terraform plan                               # what would change (spot drift)
terraform apply                              # make it so
terraform output urls                        # the web UI addresses
$(terraform output -raw shell)               # open an SSM shell on the box
$(terraform output -raw redeploy)            # reset the box to your laptop copy (overwrites box edits!)
terraform apply -refresh-only -auto-approve  # after a stop/start
terraform destroy                            # the end
```

## On the box

🖥️ **Box**

```bash
sudo -i && cd /opt/shoplite/stack            # always start here
docker compose ps                            # what's running
docker compose logs --tail 50 <service>      # recent logs
docker compose logs -f <service>             # follow logs (Ctrl+C to stop)
docker compose restart <service>             # after a CONFIG change
docker compose up -d --build <service>       # after an APP CODE change
curl -X POST http://localhost:9090/-/reload  # reload Prometheus rules
docker stats                                 # CPU / memory per container
```

## Queries you should know by heart

**PromQL**: p95 latency per service
```
histogram_quantile(0.95, sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))
```

**PromQL**: error ratio per service
```
sum by (service) (rate(http_requests_total{status_code=~"5.."}[5m]))
  / sum by (service) (rate(http_requests_total[5m]))
```

**PromQL**: DLQ depth
```
sqs_messages_visible{queue="order-paid-dlq"}
```

**LogQL**: all errors
```
{service_name=~".+"} | detected_level="error"
```

**Logs Insights**: all errors
```
fields @timestamp, severityText, body, traceId
| filter severityText = "ERROR"
| sort @timestamp desc | limit 50
```
