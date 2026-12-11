# Task 03 — Forbid privilege escalation

## Objective

Ensure a container cannot gain more privileges than its parent process.

## Time

4 min.

## Requirements

1. Namespace `cks-sys`.
2. Pod `no-escalation` with container `securityContext.allowPrivilegeEscalation: false`.
3. Also set `capabilities.drop: ["ALL"]` on that container.
4. Pod Running.

## Procedure

```bash
kubectl run no-escalation --image=nginxinc/nginx-unprivileged:1.25 --dry-run=client -o yaml -n cks-sys > no-escalation.yaml
```

On the container securityContext: `allowPrivilegeEscalation: false` and `capabilities.drop: ["ALL"]`. Same doc and `kubectl explain` as task 02. Apply.

## Verify

```bash
kubectl -n cks-sys get pod no-escalation -o jsonpath='{.spec.containers[0].securityContext}'
```
