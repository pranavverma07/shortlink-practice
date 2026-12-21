# Lab 12: Observability and operations

## Goal

Make the service observable and operable: Prometheus metrics from the app, local
dashboards with PromQL, centralized logs and alarms in CloudWatch, and a runbook that
tells an on-call engineer what to do when an alarm fires.

Parts 1 to 3 are free and run locally. Parts 4 to 6 need the EKS cluster from lab 11
and add CloudWatch charges for log ingestion and metrics; read
[CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/) first and set short
log retention.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| What to monitor | [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) (Google SRE book) | The four golden signals, symptoms vs causes |
| Metric types | [Prometheus metric types](https://prometheus.io/docs/concepts/metric_types/) | Counter, gauge, histogram, summary |
| Naming | [Metric and label naming](https://prometheus.io/docs/practices/naming/) | Units, `_total`, base units |
| Instrumentation | [Instrumentation](https://prometheus.io/docs/practices/instrumentation/) | What to instrument; label cardinality |
| Histograms | [Histograms and summaries](https://prometheus.io/docs/practices/histograms/) | Choosing buckets, `histogram_quantile` |
| Python client | [prometheus_client](https://prometheus.github.io/client_python/) and [Multiprocess mode](https://prometheus.github.io/client_python/multiprocess/) | Exposing metrics from an ASGI app; why several Uvicorn workers need multiprocess mode |
| Prometheus | [Getting started](https://prometheus.io/docs/prometheus/latest/getting_started/) and [Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) | `scrape_configs`, targets |
| PromQL | [Querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) and [Functions](https://prometheus.io/docs/prometheus/latest/querying/functions/) | `rate`, `sum by`, `histogram_quantile` |
| Container Insights | [CloudWatch Observability EKS add-on](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Observability-EKS-addon.html) | What it collects, required permissions |
| Logs Insights | [Query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html) | `fields`, `filter`, `stats`, `pct`, `bin`, JSON fields |
| Metric filters | [Creating metrics from log events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html) | Filter pattern syntax for JSON logs |
| Alarms | [Using CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html) | Period, evaluation periods, datapoints to alarm, missing data |
| DynamoDB metrics | [DynamoDB metrics and dimensions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/metrics-dimensions.html) | `ThrottledRequests`, `SystemErrors`, `SuccessfulRequestLatency` |
| CLI | [aws logs start-query](https://docs.aws.amazon.com/cli/latest/reference/logs/start-query.html) and [get-query-results](https://docs.aws.amazon.com/cli/latest/reference/logs/get-query-results.html) | Running queries from scripts |

## Tasks

### 1. Instrument the app

Add `/metrics` (see the spec) with:

- a counter of HTTP requests labeled by method, **route template** and status
- a histogram of request duration in seconds, with buckets you choose for this app
- a counter of links created and a counter of redirects served
- correct totals when Uvicorn runs with more than one worker (multiprocess mode); the
  metrics directory must work with the read-only file system
- the route template label comes from the matched FastAPI route, not the raw URL path
- `/metrics` itself is excluded from the access log and from the request metrics

Add tests: after N requests, the counter for that route increases by N.

### 2. Local Prometheus

Add a `prometheus` service to `compose.yaml` with a config file that scrapes the app.

Write these PromQL queries in `docs/queries.md` and check each one in the Prometheus UI
while running your lab 01 load (or the smoke test in a loop):

1. Requests per second, by route
2. Error ratio (5xx / all) over 5 minutes
3. p95 and p99 latency, by route
4. Redirects per second

Optional: add Grafana with a provisioned dashboard defined in a file.

### 3. Scripted analysis

Replace the sample logs from lab 01 with real ones: run the smoke test in a loop,
capture the app's logs, and run `log-report.sh` on them. Compare its p95 with
Prometheus's p95 and explain any difference.

### 4. Logs in CloudWatch (EKS)

- Install the CloudWatch Observability add-on with Terraform (`aws_eks_addon`) in the
  `eks` layer, granting it permissions with a Pod Identity association.
- Find your application's log group and manage its retention (a few days) with
  Terraform. The add-on may create the group before Terraform does; decide whether to
  create it first or import it, and record why.
- Write Logs Insights queries in `docs/queries.md`:
  1. Requests and 5xx count per minute
  2. p95 `duration_ms` by path for the last hour
  3. All log lines for one `request_id`
  4. Top 10 codes by redirect count
- `scripts/logs-query.sh`: runs a named query from a file for a time range, polls until
  complete, and prints the result as a table. Exit non-zero on failure or timeout.

### 5. Alarms as code: `infra/modules/monitoring/`

A Terraform module called from the `eks` layer (so it is destroyed with the cluster),
using [aws_sns_topic](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic),
[aws_cloudwatch_log_metric_filter](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_metric_filter),
[aws_cloudwatch_metric_alarm](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) and
[aws_cloudwatch_dashboard](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_dashboard):

- An SNS topic with your email subscribed.
- A metric filter on the app's log group counting responses with status 500 or above.
- Alarms (notify the SNS topic in ALARM and OK states):
  - 5xx count above a threshold for 3 of 5 one-minute periods
  - DynamoDB throttled requests or system errors on your table greater than zero
  - Choose how each alarm treats missing data and record why
- A CloudWatch dashboard with request count, 5xx count, p95 latency and DynamoDB
  consumed capacity.

### 6. Runbook: `docs/RUNBOOK.md`

For each alarm: what it means for users, the first three things to check (with the
exact commands or queries), likely causes, and how to mitigate. Include a section on
"how to roll back a bad deploy" with commands.

## Acceptance checks

```bash
curl -s localhost:8000/metrics | grep -E '^(http_|shortlink_)' | head
docker compose up -d --wait        # then open http://localhost:9090 in a browser:
                                   # the app target is UP and your 4 queries return data
make test                                                    # metrics tests pass

# on EKS:
scripts/logs-query.sh p95-by-path 1h                         # table printed
scripts/tf.sh infra/live/dev/eks plan                       # "No changes." after apply
aws cloudwatch describe-alarms --alarm-name-prefix shortlink --query 'MetricAlarms[].StateValue'
```

Trigger the 5xx alarm on purpose (for example, remove the app's DynamoDB permission
in a dev deploy). You receive the ALARM email, follow your own runbook to find the
cause, fix it, and receive the OK email. Write the timeline in your journal.

## Break it

1. Label the request counter with the raw path instead of the route template. Call
   1,000 random codes and look at the number of time series. Why is this dangerous?
2. Disable multiprocess mode, run Uvicorn with 4 workers and refresh `/metrics`
   several times.
3. Set an alarm's `TreatMissingData` to `breaching` and stop all traffic.

## Self-check questions

1. Why should you alert on symptoms (error rate, latency) rather than causes (CPU)?
2. Why can `rate()` only be used on counters?
3. Why is the average latency a poor metric, and what does a histogram give you instead?
4. What is the difference between a metric filter and a Logs Insights query, in cost
   and in use?
5. What is the difference between "evaluation periods" and "datapoints to alarm"?
