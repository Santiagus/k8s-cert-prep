# Task 01 — Default-deny NetworkPolicy

## Objective

Lock down a namespace so Pods cannot receive unexpected ingress.

## Time

5 min.

## Requirements

1. Namespace `cks-setup`.
2. Pod `web` (nginx:1.25) labeled `app=web`.
3. NetworkPolicy `default-deny-ingress` selecting all Pods, policyTypes Ingress, with **no** ingress rules (deny all ingress).
4. NetworkPolicy `allow-dns-egress` optional if you also deny egress — at minimum ingress deny is required.

## Procedure

No `kubectl create` for NetworkPolicy. Copy the default-deny ingress example from [Declare Network Policy](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/): empty `podSelector`, `policyTypes: [Ingress]`, no ingress rules. Name it `default-deny-ingress`.

```bash
kubectl create ns cks-setup
kubectl run web --image=nginx:1.25 --labels=app=web -n cks-setup
kubectl apply -f netpol.yaml
```

kindnet does not enforce the policy. The exam CNI does. The object is still what this task checks.

## Verify

```bash
kubectl get netpol -n cks-setup
kubectl describe netpol default-deny-ingress -n cks-setup
```
