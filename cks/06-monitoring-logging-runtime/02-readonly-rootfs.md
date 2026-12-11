# Task 02 — Immutable root filesystem

## Objective

Run a Pod with `readOnlyRootFilesystem: true` and an emptyDir for temp writes if needed.

## Time

5 min.

## Requirements

1. Namespace `cks-runtime`.
2. Pod that starts successfully with read-only root FS (choose a compatible image/command).
3. Confirm securityContext in the live Pod object.

## Procedure

```bash
kubectl create ns cks-runtime
kubectl run ro --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n cks-runtime -- sleep 3600 > ro.yaml
```

Set `readOnlyRootFilesystem: true` on the container. `kubectl explain pod.spec.containers.securityContext.readOnlyRootFilesystem`. If the process needs a writable dir, add an `emptyDir` (for nginx, the security-context docs show `/tmp` and cache mounts). `busybox` sleep needs none. Apply.

## Verify

```bash
kubectl get pod <name -n cks-runtime > -o jsonpath='{.spec.containers[0].securityContext.readOnlyRootFilesystem}'
# true
```
