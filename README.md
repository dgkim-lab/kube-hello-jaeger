# kube-hello-jaeger

Minimal GitOps repository for deploying Jaeger all-in-one to an existing k3s
cluster with Argo CD, Traefik, Route53, and cert-manager.

## Prerequisites

- k3s is running and reachable with `kubectl`.
- Argo CD is installed in the `argocd` namespace.
- Traefik is available as the ingress controller.
- cert-manager has a working `ClusterIssuer` named `letsencrypt-route53-prod`.
- DNS for `jaeger.k3s-test.dgkim.net` points to the k3s Traefik entrypoint.
- This repo is pushed to `https://github.com/dgkim-lab/kube-hello-jaeger.git`
  before Argo CD syncs it.

## Deploy

Apply the Argo CD application:

```sh
kubectl apply -f argocd/jaeger.yaml
```

Argo CD syncs the Kubernetes manifests from this repository into the `jaeger`
namespace.

## Verify

Check the Argo CD application:

```sh
kubectl get application jaeger -n argocd
```

Check Jaeger resources:

```sh
kubectl get pods,svc,ingress -n jaeger
kubectl get certificate -n jaeger
```

Open Jaeger:

```text
https://jaeger.k3s-test.dgkim.net
```

## Notes

This repository intentionally deploys Jaeger all-in-one with in-memory storage.
Traces disappear when the pod restarts.

The service exposes the Jaeger UI/query port, collector ports, OTLP ports, and
Zipkin-compatible ingest port inside the cluster. Kiali integration is not
configured here; it should be added in the existing Kiali GitOps repo when
needed.
