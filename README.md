# Capstone 5 - GitOps and Observability Configuration

This repository contains the declarative ArgoCD project and Applications for six service/environment releases, plus prepared Prometheus, AlertManager and Grafana configuration.

## Repository map

- `argocd/projects/capstone5-project.yaml` - source, destination and resource allowlists.
- `argocd/applications/` - three services deployed to `staging` and `production`.
- `argocd/root-application.yaml` - App-of-Apps bootstrap; ArgoCD must apply this once.
- `monitoring/kube-prometheus-values.yaml` - resource-conscious kube-prometheus-stack values, scrape targets, restart alert and Slack routing.
- `monitoring/*dashboard.yaml` - Grafana dashboard ConfigMaps.
- `docs/gitops-workflow.md`, `docs/monitoring-guide.md`, and `docs/security-notes.md` - operator guides.

Child Applications use Helm charts from [`k8s-gitops-platform`](https://github.com/Amey78/k8s-gitops-platform). Staging uses `values-dev.yaml`; production uses `values-prod.yaml`. Automated sync, pruning and self-healing are enabled.

## App-of-Apps bootstrap

Storing Application YAML in Git does not make ArgoCD watch it. Confirm the target context and ensure ArgoCD is installed first. Then apply the AppProject before the Root Application, because the root refers to project `capstone5`:

```powershell
kubectl config current-context
kubectl apply -n argocd -f .\argocd\projects\capstone5-project.yaml
kubectl apply -f .\argocd\root-application.yaml
```

The Root Application watches this repository's `argocd/` directory, then manages the AppProject and six child Applications. After bootstrap, change application configuration through Git rather than manually editing production workloads.

Check the current destination cluster before applying or syncing. `https://kubernetes.default.svc` means the Kubernetes cluster where that ArgoCD instance is installed; never apply this bootstrap to an AWS-connected ArgoCD instance without the account owner's explicit deployment approval.

## Monitoring configuration

The monitoring directory is prepared configuration, not proof that Prometheus/Grafana/AlertManager are installed. See [docs/monitoring-guide.md](docs/monitoring-guide.md) for installation, secure credentials, target checks and dashboard queries. No real Slack URL or Grafana password is stored here.

## Security status

- The current `main` AppProject still contains broad wildcard source/resource permissions from the initial configuration.
- A least-privilege AppProject update is prepared on the [security-hardening branch](https://github.com/Amey78/k8s-gitops-config/tree/security-hardening). It allowlists the two project repositories, required namespaces and kinds, with Namespace as the only cluster-scoped resource.
- Review that branch and obtain approval before merging if any ArgoCD instance may watch `main`.
- Slack webhook and Grafana admin credentials must be created as Kubernetes Secrets out-of-band.
- Dashboard and monitoring configuration files contain no credentials.

## Validation and local cluster

Validate YAML locally and confirm the target context before applying:

```powershell
kubectl config current-context
kubectl apply --dry-run=client -f .\argocd\projects\capstone5-project.yaml
kubectl apply --dry-run=client -f .\argocd\applications
```

Actual ArgoCD synchronization and monitoring installation were not verified in the final local environment. For project-wide instructions see the platform repository's [README](https://github.com/Amey78/k8s-gitops-platform).
