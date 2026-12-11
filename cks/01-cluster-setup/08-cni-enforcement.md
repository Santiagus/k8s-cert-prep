# Task 08 — Which CNI enforces NetworkPolicy

## Objective

Identify the CNI and whether it enforces NetworkPolicy.

## Time

4 min.

## Starting state

- Working cluster.

## Requirements

1. Name the CNI DaemonSet.
2. State whether that CNI enforces NetworkPolicy.
3. A default-deny policy from task 01 is still the object the exam grades when the CNI does not enforce it.

## Procedure

Candidate shell. Same on the exam.

```bash
kubectl get ds -A
```

kube-proxy is not the CNI. On kind `cka-prep` the CNI DaemonSet is `kube-system/kindnet`, and kindnet does not enforce NetworkPolicy. Calico, Cilium, and the exam CNI do. The policy object is still applied and checked with `kubectl describe netpol`.

## Verify

```bash
kubectl get ds -n kube-system
```

Write the CNI name and whether it enforces policy under **Gaps** in this folder’s `README.md`.
