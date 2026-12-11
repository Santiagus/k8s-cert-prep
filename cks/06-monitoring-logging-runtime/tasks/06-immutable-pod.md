# Task 06 — Immutable container combo

## Objective

Combine runtime hardening fields into one Pod that still Runs.

## Time

7 min.

## Requirements

1. Namespace `cks-runtime`.
2. Pod `immutable` with:
   - `readOnlyRootFilesystem: true`
   - `allowPrivilegeEscalation: false`
   - `capabilities.drop: ["ALL"]`
   - `seccompProfile.type: RuntimeDefault` (Pod or container)
3. Use `emptyDir` mounts if the image needs writable `/tmp`.
4. Pod Running.

## Procedure

One dry-run Pod. Set the four fields from [Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/). Do not memorize them: `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile.type: RuntimeDefault`.

```bash
kubectl run immutable --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n cks-runtime -- sleep 3600 > immutable.yaml
```

Add an `emptyDir` only if the image writes (`busybox` sleep does not). `kubectl explain pod.spec.containers.securityContext`. Apply.

## Verify

```bash
kubectl -n cks-runtime get pod immutable -o jsonpath='{.spec.containers[0].securityContext}'
```
