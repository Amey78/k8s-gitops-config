# GitOps Security Notes

- AppProject source repositories are restricted to the platform and GitOps repositories.
- Destinations are limited to `argocd`, `staging`, and `production` on the in-cluster API.
- The only cluster-scoped resource allowed is Namespace creation; namespaced kinds are allowlisted.
- Prometheus and Grafana credentials are supplied through Kubernetes Secrets at runtime, not Git.
- Prometheus node-exporter traffic uses private worker addresses and port 9100; restrict network access to the monitoring workload.
- A Git push is not a human approval gate when automated sync is enabled. Confirm which ArgoCD instance watches `main` before merging deployment-impacting changes.
