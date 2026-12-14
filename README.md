# Capstone 5 - GitOps and Monitoring

This repository contains the ArgoCD AppProject, six Applications and the monitoring configuration for the three microservices.

## Clone

```powershell
git clone https://github.com/Amey78/k8s-gitops-config.git
cd k8s-gitops-config
```

## Repository structure

- argocd/projects/ - Capstone 5 AppProject.
- argocd/applications/ - staging and production Applications for each service.
- argocd/root-application.yaml - Root Application for the App-of-Apps setup.
- monitoring/ - Prometheus values, alert rules and Grafana dashboards.
- docs/gitops-workflow.md - GitOps workflow.
- docs/monitoring-guide.md - monitoring setup and checks.

The Applications use the Helm charts from k8s-gitops-platform. Staging uses values-dev.yaml and production uses values-prod.yaml. Automated sync, pruning and self-healing are enabled.

## Prepare Kind and images

Follow the platform deployment guide through the image build/load step. For an ArgoCD deployment, do not install the six releases manually with Helm. ArgoCD should manage those releases.

## Install ArgoCD

Select the local Kind context:

```powershell
kubectl config use-context kind-capstone5
kubectl config current-context
```

Install ArgoCD v3.1.1:

```powershell
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.1.1/manifests/install.yaml
kubectl wait --for=condition=Available deployment/argocd-server -n argocd --timeout=300s
kubectl get pods -n argocd
```

## Bootstrap the Applications

Apply the AppProject first, then the Root Application:

```powershell
kubectl apply -n argocd -f .\argocd\projects\capstone5-project.yaml
kubectl apply -f .\argocd\root-application.yaml
```

The Root Application watches argocd/ and creates the AppProject and six child Applications. ArgoCD then syncs the service charts to staging and production.

The AppProject limits source repositories, destination namespaces and resource kinds. Check the current kubectl context and ArgoCD destination before applying changes because automatic sync can deploy Git changes to the connected cluster.

## Monitoring

Prometheus values, alert rules and two Grafana dashboard ConfigMaps are in monitoring/. Follow [docs/monitoring-guide.md](docs/monitoring-guide.md) for installation and verification. Grafana and AlertManager credentials are supplied as Kubernetes Secrets at deployment time; no credentials are stored in Git.
