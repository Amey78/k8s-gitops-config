# GitOps Workflow

```mermaid
flowchart LR
  Developer[Developer] --> Platform[k8s-gitops-platform]
  Developer --> Config[k8s-gitops-config]
  Config --> Root[Root Application]
  Root --> Argo[ArgoCD]
  Platform -->|Helm charts and values| Argo
  Argo --> Stage[Staging]
  Argo --> Prod[Production]
  Argo -->|Drift detection and self-heal| Cluster[Kubernetes]
```

## Workflow

1. Update the service code or Helm chart in k8s-gitops-platform.
2. Update the required Application or environment configuration in k8s-gitops-config.
3. Commit and push the changes to GitHub.
4. ArgoCD reads the Application configuration and compares Git with the cluster.
5. Automated sync applies the desired state. Pruning removes resources deleted from Git, and self-healing corrects supported live drift.

## Initial setup

Install ArgoCD in the target cluster. From the GitOps repository root, check the context and apply the AppProject before the Root Application:

```powershell
kubectl config current-context
kubectl apply -n argocd -f .\argocd\projects\capstone5-project.yaml
kubectl apply -f .\argocd\root-application.yaml
```

The Root Application watches argocd/ and manages the AppProject and six child Applications. The project allows only the two project repositories, the argocd/staging/production namespaces and the resource kinds required by the charts.

## Drift check

On a local test cluster, check an Application's Synced and Healthy status. Make a harmless change to a test resource and observe ArgoCD reconcile it to the Git version. Do not perform this check on a shared or production cluster.

Always check the target context before applying the Root Application. Automated sync acts on the cluster connected to that ArgoCD instance.
