# Task 01 — Disable SA token automount

## Objective

Run a Pod without an auto-mounted ServiceAccount token.

## Time

4 min.

## Requirements

1. Namespace `cks-hard`.
2. Pod `notoken` using image `busybox:1.36` (sleep) with `automountServiceAccountToken: false`.
3. Confirm `/var/run/secrets/kubernetes.io/serviceaccount` is absent (or mount fails / empty as expected).

## Procedure

Candidate shell. Same on the exam. `kubectl run` has no flag for this field.

```bash
kubectl create ns cks-hard
kubectl run notoken --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n cks-hard -- sleep 3600 > notoken.yaml
```

Set `spec.automountServiceAccountToken: false`. `kubectl explain pod.spec.automountServiceAccountToken`. Then `kubectl apply -f notoken.yaml`.

## Verify

```bash
kubectl exec notoken -n cks-hard -- ls /var/run/secrets/kubernetes.io/serviceaccount
# expect failure / no directory
```
