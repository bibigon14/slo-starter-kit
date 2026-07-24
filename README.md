# slo-starter-kit

Prometheus recording rules, multi-window burn-rate alerts, and a Grafana
dashboard for running real SLOs and error budgets — extracted from a
production-shaped homelab setup and genericized into a reusable starting
point.

## What's here

- **`rules/slo-rules.yml`** — Prometheus recording rules and alerting rules:
  - Per-CronJob success ratio and error budget over a rolling 7-day window
  - Per-service availability (`up`) error budget over 7 days
  - Blackbox-probe availability, latency, and combined ("overall") SLIs and
    error budgets
  - Google SRE-style multi-window, multi-burn-rate alerts (14.4x/1h+5m for
    critical, 6x/6h+30m for warning) for every SLI above
- **`dashboards/slo-error-budgets.json`** — a Grafana dashboard (schema
  `dashboard.grafana.app/v2`, Grafana 12+) with error-budget-remaining
  gauges and timeseries for CronJobs, services, and probes, matching the
  recording rules 1:1.

## Why error budgets, not just uptime graphs

An uptime percentage on its own doesn't tell you whether you can afford to
ship a risky change today. An error budget does: it converts your SLO target
into a concrete, spendable number ("X minutes of downtime left this week")
and turns "is this safe to deploy" into a question with a real answer instead
of a guess. Burning budget fast (a high burn rate) is what should page you —
not every individual failed request.

## Install

**1. Recording/alerting rules** — point your Prometheus at the rule file. For
a plain (non-Operator) Prometheus install, add to `prometheus.yml`:

```yaml
rule_files:
  - "rules/slo-rules.yml"
```

If you're running the Prometheus Operator instead, wrap the same rule groups
in a `PrometheusRule` custom resource.

**2. Dashboard** — Grafana UI → Dashboards → New → Import → paste the JSON
from `dashboards/slo-error-budgets.json`, or drop it into a provisioning
directory (`/etc/grafana/provisioning/dashboards/`) for GitOps-managed
Grafana instances. Requires Grafana 12+ (v2 dashboard schema); for older
Grafana, the panels/queries below still work — you'd rebuild the dashboard
JSON in the classic v1 schema.

## Required customization

This kit encodes specific label/job names from the environment it was
extracted from. Before using it, replace:

| Placeholder in rules | Meaning | Replace with |
|---|---|---|
| `namespace="apps"` | Namespace your CronJobs run in | your namespace |
| `job="blackbox-homelab-https"` | Your blackbox_exporter probe job name | your probe job |
| `job!="thanos-compact",job!~"blackbox-.*"` | Jobs excluded from the generic "service availability" SLO | your own exclusion list |
| `0.999` (throughout) | Your target (99.9%) | your actual SLO target |
| `7d` window | SLO measurement window | your window |

The dashboard's `example-cronjob-a` panel and its `owner_name="example-cronjob-a"`
query are a template — duplicate that panel once per CronJob you want a
standalone success-rate tile for; the aggregate error-budget panels below it
already show every CronJob without duplication.

## Methodology reference

The burn-rate math follows Google's SRE Workbook, ["Alerting on SLOs"](https://sre.google/workbook/alerting-on-slo/):
multi-window (short + long) burn-rate alerts trade off fast detection against
false-positive rate better than a single-window threshold does.

## License

MIT
