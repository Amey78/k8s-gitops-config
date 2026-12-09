# Capstone 5 - GitOps Configuration

This repository contains the ArgoCD AppProject and declarative Application manifests.

## Structure

- `argocd/projects/capstone5-project.yaml`
- `argocd/applications/*.yaml`
- `argocd/root-application.yaml`
- `monitoring/kube-prometheus-values.yaml`
- `monitoring/*-dashboard.yaml`

## App-of-Apps

`root-application.yaml` watches the `argocd` directory in this repository. It creates the six child Applications that deploy Helm charts from `k8s-gitops-platform`.

Changes should be committed to this repository rather than applied manually with `kubectl` in production.
