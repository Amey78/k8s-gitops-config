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

## Prepare the local Kind cluster and images

Follow the platform repository's deployment guide through step 4 only: create/start the capstone5 Kind cluster, run the lightweight service checks, build the three images and load them into Kind.

When testing ArgoCD, skip step 5 and later manual Helm deployment commands in that guide. ArgoCD should be the only tool managing the six staging/production releases.

## Install ArgoCD on the local Kind cluster

Set and confirm the local context:

```powershell
kubectl config use-context kind-capstone5
kubectl config current-context
```

Install the pinned ArgoCD v3.1.1 manifest:

```powershell
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.1.1/manifests/install.yaml
kubectl wait --for=condition=Available deployment/argocd-server -n argocd --timeout=300s
kubectl get pods -n argocd
```

Do not install or bootstrap this against an AWS-connected cluster unless the AWS account owner has approved it.

## Bootstrap the GitOps applications

Apply the AppProject before the Root Application:

```powershell
kubectl apply -n argocd -f .\argocd\projects\capstone5-project.yaml
kubectl apply -f .\argocd\root-application.yaml
```

The Root Application watches argocd/, then manages the project and six child Applications. After bootstrap, make deployment changes through Git and review them before merging.

The AppProject permits only this GitOps repository and the platform repository, and only the argocd, staging, and production namespaces on the in-cluster API. Its resource allowlist is limited to the resources used by the project.

Important: https://kubernetes.default.svc is the cluster where the ArgoCD instance is installed. A Git push can automatically sync to that cluster. Confirm the target context before bootstrapping or merging deployment-affecting changes.

## Monitoring

The monitoring/ directory contains configuration, not proof of a running monitoring stack. The runbook explains required runtime Secrets, installation, scrape targets, dashboards, alerts and verification. No Slack webhook or Grafana password is stored in Git.

## Validation status

The ArgoCD Applications were previously synchronized successfully on local Kind. The local cluster is currently stopped/unavailable, so current synchronization and monitoring health must be rechecked after the cluster is started. Prometheus/AlertManager configuration and dashboards are committed, but Grafana readiness and Slack delivery were not verified.
