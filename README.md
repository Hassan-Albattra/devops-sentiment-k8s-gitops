# GitOps delivery for a sentiment analysis API

This repository contains the Kubernetes deployment and monitoring configuration for a FastAPI sentiment service. Argo CD watches the production Kustomize overlay. Prometheus collects service metrics and Grafana displays them.

**My contribution** · I worked on deploying the API to Kubernetes with Argo CD and monitoring releases with Prometheus and Grafana. This is my fork of the [team repository](https://github.com/Mazen-Bahgat/devops-sentiment-k8s-gitops). The API source, image build and CI pipeline live outside this repository.

## Deployment flow

```mermaid
flowchart LR
  A[Git repository] --> B[Argo CD]
  B --> C[Production overlay]
  C --> D[Kubernetes service]
  D --> E[Prometheus]
  E --> F[Grafana]
```

| Files | Purpose |
| --- | --- |
| [Application](argocd-application.yaml) | Sets the Git source, target revision, destination and sync policy. |
| [Base](apps/ml-sentiment-app/base) | Shared application manifests. |
| [Production overlay](apps/ml-sentiment-app/overlays/production) | Environment-specific settings applied to the base. |
| [Monitoring](monitoring) | A ServiceMonitor and a Grafana dashboard ConfigMap managed separately from the app overlay. |

## Inspect locally

With Git and a recent version of `kubectl` installed, render both sets of manifests without connecting to a cluster.

```bash
git clone https://github.com/Hassan-Albattra/devops-sentiment-k8s-gitops.git
cd devops-sentiment-k8s-gitops
kubectl kustomize apps/ml-sentiment-app/overlays/production
kubectl kustomize monitoring
```

Check the resulting image reference, replica count, service ports and labels. Compare the ServiceMonitor selector with the service labels to understand which target Prometheus will discover.

## Before deploying to another cluster

1. Set `spec.source.repoURL` to a repository your Argo CD instance can read. The checked-in URL points to the original team's local Gitea service.
2. Review the destination namespace, image registry and image pull access. Use a dedicated test namespace for a first run.
3. Check the sync policy. The example enables automated sync, pruning and self-healing. Review the rendered changes and disable automatic sync for a manual first deployment.
4. Verify that your cluster supports `ServiceMonitor` resources and that Grafana discovers the dashboard ConfigMap. The Argo CD application watches only the production overlay.

A successful deployment should show a synced, healthy application, a ready service, a discovered metrics target and a populated dashboard once requests reach the API.
