# Week 14: Monitoring Dashboard and Incident Drill

## Project Overview
This project demonstrates server monitoring, application availability checks, alerting, and incident recovery using Docker, Prometheus, Grafana, Node Exporter, Blackbox Exporter, and Alertmanager.

## Architecture
- Prometheus: collects and evaluates monitoring metrics.
- Node Exporter: exposes EC2 server metrics.
- Blackbox Exporter: checks HTTP application availability.
- Grafana: displays CPU, memory, disk, and availability metrics.
- Alertmanager: receives alerts from Prometheus.
- Nginx lab application: disposable application used for the incident drill.

## Dashboard
The Grafana dashboard monitors:
1. CPU usage
2. Memory usage
3. Disk usage
4. Node Exporter availability

The exported dashboard configuration is in `dashboard/week14-dashboard.json`.

## Alert Rule
Alert: `ApplicationDown`

Expression:
`probe_success == 0`

Pending duration: 30 seconds.

Severity: critical.

First troubleshooting check:
Run `docker ps` and inspect the `lab-app` container.

The CPU alert is also configured in `config/prometheus/alerts.yml`.

## Incident Drill
A controlled outage was simulated by stopping the disposable Nginx container.

1. Baseline: `probe_success = 1`.
2. Failure: `docker stop lab-app`.
3. Detection: `probe_success = 0`; ApplicationDown entered FIRING.
4. Recovery: `docker start lab-app`.
5. Resolution: `probe_success = 1`; ApplicationDown returned to INACTIVE.

## Evidence
Screenshots are provided in the `evidence/` directory.

## Incident Report
The one-page incident report is provided in `report/`.

## Security
Monitoring web interfaces were accessed through SSH tunnels. No AWS credentials, private keys, passwords, or access tokens are included in this repository.
