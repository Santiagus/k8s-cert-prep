# Task 01 — RuntimeDefault seccomp

## Objective

Run a Pod with the RuntimeDefault seccomp profile.

## Time

4 min.

## Requirements

1. Namespace `cks-sys`.
2. Pod `seccomp-pod` with `securityContext.seccompProfile.type: RuntimeDefault` at Pod or container level.
3. Pod Running.

## Procedure

`kubectl run` cannot set seccomp. Dry-run, then set the field.

```bash
kubectl create ns cks-sys
kubectl run seccomp-pod --image=nginx:1.25 --dry-run=client -o yaml -n cks-sys > seccomp-pod.yaml
```

Under `spec.securityContext`: `seccompProfile.type: RuntimeDefault`. Copy from [Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) or `kubectl explain pod.spec.securityContext.seccompProfile`. Apply.

## Verify

```bash
kubectl get pod seccomp-pod -o yaml -n cks-sys | grep -A2 seccompProfile
```
