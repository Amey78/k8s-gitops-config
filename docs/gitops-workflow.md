# GitOps Workflow

```mermaid
flowchart LR
  Engineer[Developer] -->|commit workload or Helm change| Platform[k8s-gitops-platform]
  Engineer -->|commit desired apps/monitoring config| Config[k8s-gitops-config]
  Root[One-time Root Application bootstrap] -->|watches argocd/| Config
  Config -->|AppProject and six child Applications| Argo[ArgoCD]
  Platform -->|chart + environment values| Argo
  Argo -->|automated sync| Stage[staging namespace]
  Argo -->|automated sync| Prod[production namespace]
  Argo -->|detect drift and self-heal| K8s[Kubernetes API]
```

## Flow

1. Application code and Helm templates are reviewed and committed to the platform repository.
2. The GitOps repository selects the chart repository/revision/path and environment-specific values.
3. An operator applies the Root Application once to the intended ArgoCD cluster. Root watches this repository's `argocd/` directory and creates the AppProject and six Applications.
4. ArgoCD compares desired Git manifests with the destination cluster and applies approved Git changes automatically.
5. Pruning removes objects deleted from the source; self-healing reconciles supported live drift back to Git.

## Important safety

`https://kubernetes.default.svc` means the Kubernetes cluster where ArgoCD is installed. Always check `kubectl config current-context` and the ArgoCD destination before bootstrap. Do not apply Root Application or merge deployment-affecting changes to `main` if an AWS-connected ArgoCD may watch this repository without the AWS account owner's approval.

The Root Application itself is inside the watched `argocd/` directory, enabling the App-of-Apps pattern. The AppProject allowlists the two repository URLs, three destination namespaces, required namespaced resource kinds, and only the Namespace cluster-scoped resource.

## Demonstrating drift correction

On a disposable local Kind cluster only:

1. Confirm the child Application is Synced and Healthy.
2. Make a harmless temporary drift in a test workload.
3. Observe ArgoCD detect and revert the drift.
4. Revert any local test change through Git.

Do not perform this test on a shared or production cluster.
