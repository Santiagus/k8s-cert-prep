# Task 03 — Pod-to-Pod allow NetworkPolicy

## Objective

Allow only labeled clients to reach a backend while keeping a default-deny baseline.

## Time

6 min.

## Requirements

1. Namespace `cks-setup` (reuse or create).
2. Pods: `backend` labeled `app=backend`, `client` labeled `app=client` (any simple image).
3. Keep or create `default-deny-ingress` selecting all Pods.
4. NetworkPolicy `allow-client-to-backend` selecting `app=backend`, Ingress from `app=client` on TCP port 80.

## Procedure

Copy an allow-from-pod example from [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/). Select `app=backend`, ingress from `app=client`, TCP 80. Keep the default-deny policy from task 01. `kubectl explain networkpolicy.spec.ingress`.

```bash
kubectl run backend --image=nginx:1.25 --labels=app=backend -n cks-setup
kubectl run client --image=busybox:1.36 --restart=Never --labels=app=client -n cks-setup -- sleep 3600
kubectl apply -f allow-client.yaml
```

kindnet does not enforce this. The exam CNI does.

## Verify

```bash
kubectl get netpol allow-client-to-backend -o yaml -n cks-setup
kubectl describe netpol allow-client-to-backend -n cks-setup
```
