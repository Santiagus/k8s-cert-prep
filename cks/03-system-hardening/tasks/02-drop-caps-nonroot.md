# Task 02 — Non-root and drop capabilities

## Objective

Harden a Pod securityContext.

## Time

6 min.

## Requirements

1. Pod `hardened` in `cks-sys` using an image that can run as non-root (e.g. `nginxinc/nginx-unprivileged:1.25` or configure nginx image appropriately).
2. `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`.
3. Pod Running (pick an image that works with these constraints).

## Procedure

Same security-context doc as task 01. Do not memorize the three fields. `kubectl explain pod.spec.containers.securityContext`.

```bash
kubectl run hardened --image=nginxinc/nginx-unprivileged:1.25 --dry-run=client -o yaml -n cks-sys > hardened.yaml
```

On the container: `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`. The unprivileged image is what lets this start. Stock `nginx` as root will fail `runAsNonRoot`. Apply.

## Verify

```bash
kubectl -n cks-sys get pod hardened
kubectl -n cks-sys get pod hardened -o jsonpath='{.spec.containers[0].securityContext}'
```
