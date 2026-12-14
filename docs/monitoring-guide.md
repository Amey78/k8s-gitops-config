# Prometheus and Grafana

This directory contains the Prometheus values, alert rule and Grafana dashboards for the Capstone 5 services.

## Metrics

- Each Node.js service exposes http_requests_total and http_errors_total at /metrics.
- Prometheus scrapes the three services in staging and production.
- Node Exporter provides worker CPU, memory and system metrics on port 9100.
- kube-state-metrics provides pod restart metrics.
- Grafana dashboards show CPU, memory, request rate, error rate and pod restarts.
- AlertManager routes the PodRestartHigh alert to Slack.

The Ansible Prometheus template generates a separate configuration file. The Helm monitoring release uses monitoring/kube-prometheus-values.yaml.

## Create monitoring secrets

Create the monitoring namespace:

```bash
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
```

Create the Grafana Secret with a password chosen for the cluster:

```bash
kubectl -n monitoring create secret generic grafana-admin --from-literal=admin-user=admin --from-literal=admin-password='<GRAFANA_PASSWORD>'
```

Create the AlertManager Secret with the Slack incoming webhook URL:

```bash
kubectl -n monitoring create secret generic alertmanager-slack --from-literal=api_url='<SLACK_WEBHOOK_URL>'
```

Replace the placeholders before running the commands. Do not commit passwords or webhook URLs to Git.

## Install the monitoring stack

Run from the GitOps repository root:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install kube-prometheus prometheus-community/kube-prometheus-stack --version 96.2.1 --namespace monitoring --values monitoring/kube-prometheus-values.yaml --wait --timeout 10m
```

Apply the dashboard ConfigMaps:

```bash
kubectl apply -f monitoring/cluster-overview-dashboard.yaml
kubectl apply -f monitoring/per-service-health-dashboard.yaml
```

Node Exporter must be running on the worker nodes and reachable by Prometheus on TCP 9100. The monitoring values disable the chart's Node Exporter because Ansible manages this service on the EC2 workers.

## Verify

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
```

In Prometheus, check that user-services, product-services, order-services and node-exporter-workers targets are UP. Useful queries:

```promql
http_requests_total
rate(http_requests_total[5m])
rate(http_errors_total[5m])
increase(kube_pod_container_status_restarts_total[5m])
```

Check that PodRestartHigh is loaded under Alerts. In Grafana, open the Cluster Overview and Per-Service Health dashboards and confirm that the panels return data.
