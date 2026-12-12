# Prometheus and Grafana Monitoring Guide

The files in `monitoring/` prepare a lightweight kube-prometheus-stack deployment. They are configuration, not evidence that the monitoring stack is currently installed or receiving metrics.

## Metrics sources and data path

- Each Node.js Service exports `http_requests_total` and `http_errors_total` at `/metrics`.
- Prometheus static scrape targets cover both environments for all three services.
- An additional Kubernetes node-discovery scrape rewrites each node's kubelet address to port 9100, where the Ansible-managed Node Exporter listens.
- kube-state-metrics provides `kube_pod_container_status_restarts_total`.
- The stack's Node Exporter DaemonSet is disabled because Ansible installs Node Exporter on those same EC2 workers; running both agents on port 9100 would conflict.
- Prometheus evaluates `PodRestartHigh`; AlertManager routes it to Slack.
- Grafana dashboard ConfigMaps request metrics for CPU, memory, request rate, error rate and pod restarts.

The Ansible repository also renders a Prometheus config file using EC2 inventory. That generated file is not automatically mounted into this Helm release; the `monitoring/kube-prometheus-values.yaml` file is the current Helm scrape configuration. Keep them consistent if either changes.

## Secret setup

Run in Ubuntu WSL Bash against a local test cluster or an explicitly approved destination namespace. Never use a real secret in source control:

```bash
read -rsp "Grafana admin password: " GRAFANA_ADMIN_PASSWORD
echo
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$GRAFANA_ADMIN_PASSWORD" \
  --dry-run=client -o yaml | kubectl apply -f -

read -rsp "Slack incoming webhook: " SLACK_WEBHOOK_URL
echo
kubectl -n monitoring create secret generic alertmanager-slack \
  --from-literal=api_url="$SLACK_WEBHOOK_URL" \
  --dry-run=client -o yaml | kubectl apply -f -
unset GRAFANA_ADMIN_PASSWORD SLACK_WEBHOOK_URL
```

Kubernetes Secrets are not automatically protected from cluster administrators or anyone with Secret-read RBAC. Use an encrypted-at-rest/managed secret solution and tightly scoped access in a real environment. These commands create runtime objects and do not write credentials to Git; avoid shell tracing and shared terminals.

## Install (only after capacity and context checks)

The full stack can be heavy for a 2.77 GB Docker memory allocation. Verify available memory and destination context first. Install the chart from the upstream repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update prometheus-community
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
helm upgrade --install kube-prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values monitoring/kube-prometheus-values.yaml \
  --wait --timeout 10m
kubectl apply -f monitoring/cluster-overview-dashboard.yaml
kubectl apply -f monitoring/per-service-health-dashboard.yaml
```

The Ansible Node Exporter must already be running on all worker nodes and reachable by Prometheus over TCP 9100. Security groups/network policy should restrict this port to the monitoring source. For local Kind, the EKS EC2 Ansible targets do not exist; do not claim those targets are live locally.

## Verification

1. `kubectl get pods -n monitoring` shows the Prometheus operator, Prometheus, AlertManager, Grafana and kube-state-metrics ready.
2. Open Prometheus Targets and verify the three service jobs and `node-exporter-workers` are UP.
3. Query `http_requests_total`, `rate(http_requests_total[5m])`, `rate(http_errors_total[5m])`, and `increase(kube_pod_container_status_restarts_total[5m])`.
4. Confirm the two Grafana dashboards were discovered and have data.
5. In Prometheus Alerts, confirm `PodRestartHigh` is loaded. Test Slack routing only with approval and a safe test alert.

The last observed local environment had a Helm repository timeout and the Kind API subsequently became unavailable. Therefore installation, targets, dashboards and Slack delivery still require runtime verification.
