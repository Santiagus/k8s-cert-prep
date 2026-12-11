# Task 04 — NetworkPolicy

## Objective

Restrict ingress so only Pods with label `role=frontend` can reach `role=backend` on TCP 80.

## Time

8 min.

## Starting state

- Namespace `policy-lab`.
- CNI that enforces NetworkPolicy preferred; if using default kindnet, still author a correct policy and note enforcement limits.

## Requirements

1. Create namespace `policy-lab`.
2. Pod `backend` labeled `role=backend`, image `nginx:1.25`.
3. Pod `frontend` labeled `role=frontend`, image `busybox:1.36` (sleep).
4. Pod `other` labeled `role=other`, image `busybox:1.36` (sleep).
5. NetworkPolicy `backend-allow-frontend` selecting `role=backend`, policyTypes Ingress, allowing from `role=frontend` on TCP 80 only.
6. With an enforcing CNI: frontend can wget backend; other cannot.

## Procedure

There is no `kubectl create` for NetworkPolicy. Copy a policy from [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) and change the namespace, `role=backend` selector, `role=frontend` peer, and TCP 80. `kubectl explain networkpolicy.spec`.

```bash
kubectl create ns policy-lab
kubectl run backend --image=nginx:1.25 --labels=role=backend -n policy-lab
kubectl run frontend --image=busybox:1.36 --restart=Never --labels=role=frontend -n policy-lab -- sleep 3600
kubectl run other --image=busybox:1.36 --restart=Never --labels=role=other -n policy-lab -- sleep 3600
kubectl expose pod backend --port=80 -n policy-lab
kubectl apply -f netpol.yaml
```

kindnet does not enforce NetworkPolicy. The exam CNI does. Here, a correct object still completes the task. The wget checks only pass with an enforcing CNI.

## Verify

```bash
kubectl -n policy-lab get netpol
# with enforcing CNI:
kubectl -n policy-lab exec frontend -- wget -qO- --timeout=2 http://backend
kubectl -n policy-lab exec other -- wget -qO- --timeout=2 http://backend   # should fail
```

Create a ClusterIP Service named `backend` if you use the Service DNS name.
