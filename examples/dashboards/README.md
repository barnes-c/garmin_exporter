# Dashboards

Grafana dashboards for `garmin_exporter`, provisioned automatically by the
[`prometheus/`](../prometheus) and [`otlp/`](../otlp) examples.

| Dashboard                 | grafana.com ID                                         | Shows                                                                                       |
| ------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| [Today](today.json)       | [26175](https://grafana.com/grafana/dashboards/26175/) | Garmin's morning report: readiness, sleep, HRV, Body Battery, goals and exporter health     |
| [Health](health.json)     | [26176](https://grafana.com/grafana/dashboards/26176/) | Sleep, overnight vitals against your baseline, stress, daytime vitals and body measurements |
| [Training](training.json) | [26174](https://grafana.com/grafana/dashboards/26174/) | Training status and load, VO2 max and other fitness scores, activities and personal records |

## Today

![Today dashboard](screenshots/today.png)

## Health

![Health dashboard](screenshots/health.png)

## Training

![Training dashboard](screenshots/training.png)

## Import

To use them in your own Grafana, go to Dashboards → New → Import and enter
the grafana.com ID from the table above, or upload the JSON file. Each asks
for a Prometheus data source, and the **Exporter** variable
picks the `garmin_exporter` instance, so one Grafana can show several accounts.
They need garmin_exporter 2.0 or later.
