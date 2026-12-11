# Task 01 — Enforce baseline Pod Security

## Objective

Label a namespace so baseline Pod Security is enforced.

## Time

6 min.

## Requirements

1. Namespace `cks-psa` with enforce/warn/audit labels for **baseline** (latest version label as used in current docs).
2. Attempt to create a Pod that violates baseline (e.g. `hostNetwork: true`) and show it is rejected.
3. Create a compliant Pod that Runs.

## Procedure

Label keys are on [Enforce Pod Security Standards](https://kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-namespace-labels/). Copy them. Do not memorize the prefix.

```bash
kubectl create ns cks-psa
kubectl label ns cks-psa pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/warn=baseline pod-security.kubernetes.io/audit=baseline
```

Dry-run a Pod, set `hostNetwork: true`, apply, and expect a deny. A plain `kubectl run ok --image=nginx:1.25 -n cks-psa` should run. Same labels on the exam.

## Verify

```bash
kubectl get ns cks-psa --show-labels
# privileged-ish Pod rejected; compliant Pod Running
```
