# Task 05 — Prefer emptyDir over hostPath

## Objective

Replace a dangerous hostPath pattern with emptyDir for scratch data.

## Time

4 min.

## Requirements

1. Namespace `cks-psa` (or `cks-psa-restricted` if still labeled baseline-friendly).
2. Pod `scratch` mounting an `emptyDir` at `/data` (not hostPath).
3. Write a file in `/data` via `kubectl exec` to prove it works.
4. In Gaps: one sentence on why hostPath expands blast radius to the node.

## Procedure

```bash
kubectl run scratch --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n cks-psa -- sleep 3600 > scratch.yaml
```

Add an `emptyDir` volume at `/data`. `kubectl explain pod.spec.volumes.emptyDir`. If `cks-psa` is still baseline, this Pod is allowed. Restricted would also need the task 03 securityContext. One Gaps sentence: hostPath mounts the node filesystem into the container.

## Verify

```bash
kubectl get pod scratch -o jsonpath='{.spec.volumes[*]}{"\n"}' -n cks-psa
kubectl exec scratch -n cks-psa -- sh -c 'echo hi > /data/x && cat /data/x'
```
