# Linux Server Monitoring and Automated Alerting

## Project Overview

An end-to-end Linux monitoring and automated alerting system using Prometheus, Grafana, Node Exporter, Alertmanager, and Slack.

The project monitors system resources, detects infrastructure problems, and automatically sends notifications to Slack.

## Architecture

```mermaid
flowchart TD
    A[Linux Server - WSL Ubuntu] --> B[Node Exporter :9100]
    B -->|System Metrics| C[Prometheus :9090]
    C -->|Metrics| D[Grafana :3000]
    C -->|Alert Rules| E[Alertmanager :9093]
    E -->|Incoming Webhook| F[Slack - devops-alerts]
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Linux / WSL Ubuntu | Server environment |
| Node Exporter | System metrics collection |
| Prometheus | Metrics storage and alert evaluation |
| Grafana | Monitoring dashboards |
| PromQL | Metrics querying |
| Alertmanager | Alert management and routing |
| Slack | Automated notifications |
| YAML | Configuration management |
| systemd | Service management |
| Git and GitHub | Version control |

## Monitoring Dashboard

The Grafana dashboard monitors:

- CPU usage
- Memory usage
- Disk usage
- Network upload and download traffic

![Grafana Dashboard](screenshots/grafana-dashboard.png)

## Prometheus Targets

Prometheus collects metrics from Node Exporter and monitors target availability.

![Prometheus Targets](screenshots/prometheus-targets.png)

## Alert Rules

| Alert | Condition |
|---|---|
| NodeExporterDown | Node Exporter is unreachable |
| HighCPUUsage | CPU usage exceeds 80% |
| HighMemoryUsage | Memory usage exceeds 80% |
| HighDiskUsage | Root filesystem usage exceeds 80% |

![Prometheus Alerts](screenshots/prometheus-alerts.png)

## Slack Integration

Alertmanager sends automated notifications to the Slack channel `#devops-alerts` through an incoming webhook.

- FIRING: A problem has been detected.
- RESOLVED: The alert condition has cleared.

![Slack Notifications](screenshots/slack-alerts.png)

## Project Structure

```text
linux-monitoring-project/
├── alertmanager/
│   └── alertmanager.example.yml
├── grafana/
│   └── dashboard.json
├── prometheus/
│   ├── alert_rules.yml
│   └── prometheus.yml
├── screenshots/
│   ├── grafana-dashboard.png
│   ├── prometheus-alerts.png
│   ├── prometheus-targets.png
│   └── slack-alerts.png
└── README.md
```

## Installation

Install the monitoring components on Ubuntu:

```bash
sudo apt update
sudo apt install prometheus prometheus-node-exporter prometheus-alertmanager
```

Install Grafana using the official Grafana installation instructions.

Copy the Prometheus configuration and alert rules:

```bash
sudo cp prometheus/prometheus.yml /etc/prometheus/
sudo cp prometheus/alert_rules.yml /etc/prometheus/
```

Configure Alertmanager using the example configuration and a private Slack webhook URL.

Import `grafana/dashboard.json` into Grafana and configure the Prometheus data source.

## Configuration Validation

```bash
sudo promtool check config /etc/prometheus/prometheus.yml
sudo promtool check rules /etc/prometheus/alert_rules.yml
sudo amtool check-config /etc/prometheus/alertmanager.yml
```

## Start Services

```bash
sudo systemctl start prometheus-node-exporter
sudo systemctl start prometheus
sudo systemctl start grafana-server
sudo systemctl start prometheus-alertmanager
```

## Service Endpoints

| Service | URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Node Exporter | http://localhost:9100/metrics |
| Alertmanager | http://localhost:9093 |

## Alert Testing

Simulate a service failure:

```bash
sudo systemctl stop prometheus-node-exporter
```

Wait for the alert to fire and verify the Slack notification.

Restore the service:

```bash
sudo systemctl start prometheus-node-exporter
```

Verify the resolved notification.

Test high CPU usage:

```bash
sudo apt install stress
stress --cpu $(nproc) --timeout 420s
```

The stress test automatically stops after seven minutes. Press Ctrl+C to stop it earlier.

## Security

- Slack webhook credentials are not committed to GitHub.
- An example Alertmanager configuration is provided.
- Sensitive credentials must remain in local configuration files.

## Learning Outcomes

- Linux service administration
- Infrastructure monitoring
- PromQL queries
- Grafana dashboard creation
- YAML configuration management
- Automated alerting
- Slack webhook integration
- Incident simulation and recovery
- Monitoring and observability fundamentals

## Author

Masud

DevOps Portfolio Project

