# Task 03 — Enforce restricted Pod Security

## Objective

Tighten a namespace from baseline to **restricted** and land a compliant Pod.

## Time

8 min.

## Requirements

1. Namespace `cks-psa-restricted` (new) with enforce/warn/audit = `restricted`.
2. Attempt a Pod that only meets baseline (e.g. runs as root) and show rejection.
3. Create Pod `ok` that satisfies restricted (non-root, drop ALL, RuntimeDefault seccomp, allowPrivilegeEscalation false). Use an image that works (`nginxinc/nginx-unprivileged:1.25` or `registry.k8s.io/pause:3.9` with runAsUser).
4. Pod `ok` Running.

## Procedure

Same label page as task 01. Values are `restricted` on namespace `cks-psa-restricted`.

A root nginx Pod is rejected. For `ok`, dry-run `nginxinc/nginx-unprivileged:1.25` and set the restricted fields from [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/): `runAsNonRoot`, drop `ALL`, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`. Copy that combination from the page. Do not memorize it.

## Verify

```bash
kubectl get ns cks-psa-restricted --show-labels
kubectl -n cks-psa-restricted get pod ok
```
