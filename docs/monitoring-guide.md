# Prometheus and Grafana Monitoring Runbook

The monitoring/ directory prepares a kube-prometheus-stack deployment. Configuration in Git is not proof that Prometheus, Grafana or AlertManager are currently running.

## Metrics and alert flow

- The three Node.js services expose http_requests_total and http_errors_total at /metrics.
- Prometheus scrapes staging and production endpoints for all three services.
- Ansible installs Node Exporter on the EKS workers; Prometheus discovers Kubernetes nodes and scrapes port 9100.
- kube-state-metrics provides pod restart metrics for the PodRestartHigh alert.
- Grafana dashboard ConfigMaps cover CPU, memory, request rate, error rate and pod restarts.
- AlertManager routes alerts to Slack using a Kubernetes Secret.

The Ansible repository can render a Prometheus configuration from EC2 inventory. That generated file is not automatically mounted into this Helm release; monitoring/kube-prometheus-values.yaml is the scrape configuration used by this runbook.

## 1. Create runtime secrets

Run from Ubuntu WSL only after confirming the intended cluster context. Do not store credentials in Git:

```bash
kubectl config current-context
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -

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

Use the AWS account owner's approval before creating these objects in an AWS cluster. Kubernetes Secrets still require appropriate RBAC and encryption-at-rest controls.

## 2. Install the monitoring stack

The complete stack can be resource-intensive. Check available capacity first. From the root of the GitOps repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install kube-prometheus prometheus-community/kube-prometheus-stack \
  --version 96.2.1 \
  --namespace monitoring \
  --values monitoring/kube-prometheus-values.yaml \
  --wait --timeout 10m

kubectl apply -f monitoring/cluster-overview-dashboard.yaml
kubectl apply -f monitoring/per-service-health-dashboard.yaml
```

The chart version is pinned so the same chart release is installed when this guide is followed. Review chart release notes before deliberately upgrading it.

Node Exporter must already be running on every worker and reachable from Prometheus on TCP 9100. Restrict this port to the monitoring workload. These EC2 worker targets are not present in a plain local Kind cluster.

## 3. Verify

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

Then verify in Prometheus:

- Targets for user-services, product-services, order-services, and node-exporter-workers are UP.
- Query http_requests_total, rate(http_requests_total[5m]), and rate(http_errors_total[5m]).
- Query increase(kube_pod_container_status_restarts_total[5m]).
- The PodRestartHigh rule is loaded.

In Grafana, verify both dashboard ConfigMaps are discovered and panels return data. Send a safe test alert only after the owner approves Slack testing.

## Validation status

The local Prometheus and AlertManager components were previously started, but the local cluster later became unavailable. Grafana never reached Ready. Therefore targets, dashboard imports, alert firing and Slack delivery remain unverified. Do not report these as completed runtime checks until verified.
