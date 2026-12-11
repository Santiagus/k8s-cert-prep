# Task 06 — Liveness and readiness probes

## Objective

Add an HTTP liveness probe and a readiness probe to a running Deployment.

## Time

6 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `probe-lab`.
2. Deployment `web`, image `nginx:1.25`, one replica.
3. Container `nginx` has an HTTP readiness probe, an HTTP liveness probe, and an HTTP startup probe on port **80**, path `/`.
4. The Pod becomes Ready.

## Procedure

Candidate shell. `kubectl create deployment` has no probe flags. Generate the object, then add the probe fields from [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/). `kubectl explain deployment.spec.template.spec.containers.readinessProbe`.

```bash
kubectl create ns probe-lab
kubectl create deployment web --image=nginx:1.25 --dry-run=client -o yaml -n probe-lab > web.yaml
```

Under the `nginx` container, set `readinessProbe`, `livenessProbe`, and `startupProbe` to `httpGet` path `/` port `80`. Then:

```bash
kubectl apply -f web.yaml
kubectl rollout status deploy/web -n probe-lab
```

## Verify

```bash
kubectl get deploy web -o yaml -n probe-lab | grep -A6 -e readinessProbe -e livenessProbe -e startupProbe
kubectl get pods -n probe-lab
```
