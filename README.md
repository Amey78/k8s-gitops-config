# Capstone 5 - GitOps and Monitoring

This repository contains the ArgoCD project and six Applications for the three microservices, plus Prometheus, AlertManager and Grafana configuration.

## Clone

```powershell
git clone https://github.com/Amey78/k8s-gitops-config.git
cd k8s-gitops-config
```

## Repository contents

- argocd/projects/capstone5-project.yaml - restricted AppProject.
- argocd/applications/ - staging and production Applications for all three services.
- argocd/root-application.yaml - App-of-Apps bootstrap.
- monitoring/ - Prometheus scrape/rule values and two Grafana dashboards.
- docs/gitops-workflow.md - GitOps workflow diagram and review flow.
- docs/monitoring-guide.md - monitoring deployment and verification runbook.

The Applications use the Helm charts in [k8s-gitops-platform](https://github.com/Amey78/k8s-gitops-platform). Staging uses values-dev.yaml; production uses values-prod.yaml. Automated sync, pruning and self-healing are enabled.

## Bootstrap ArgoCD

First install ArgoCD in the intended cluster. Then, from this repository root, verify the context and apply the AppProject followed by the Root Application:

```powershell
kubectl config current-context
kubectl apply -n argocd -f .\argocd\projects\capstone5-project.yaml
kubectl apply -f .\argocd\root-application.yaml
```

The Root Application watches argocd/, then manages the project and six child Applications. After bootstrap, make deployment changes through Git and review them before merging.

The AppProject permits only this GitOps repository and the platform repository, and only the argocd, staging, and production namespaces on the in-cluster API. Its resource allowlist is limited to the resources used by the project.

Important: https://kubernetes.default.svc is the cluster where the ArgoCD instance is installed. A Git push can automatically deploy to that cluster. Confirm the target context and obtain the AWS account owner's approval before using an AWS-connected ArgoCD instance.

## Monitoring

The monitoring/ directory contains configuration, not proof of a running monitoring stack. The runbook explains required runtime Secrets, installation, scrape targets, dashboards, alerts and verification. No Slack webhook or Grafana password is stored in Git.

## Validation status

The ArgoCD Applications were previously synchronized successfully on local Kind. The local cluster is currently stopped/unavailable, so current synchronization and monitoring health must be rechecked after the cluster is started. Prometheus/AlertManager configuration and dashboards are committed, but Grafana readiness and Slack delivery were not verified.
