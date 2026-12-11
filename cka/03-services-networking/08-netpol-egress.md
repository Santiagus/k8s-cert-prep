# Task 08 — Egress NetworkPolicy with a namespace selector

## Objective

Allow egress from one namespace only to Pods in a second namespace, on TCP 80.

## Time

8 min.

## Starting state

- Working cluster. kindnet does not enforce the policy. The exam CNI does.

## Requirements

1. Namespaces `client-ns` and `api-ns`.
2. Pod `caller` in `client-ns` (busybox sleep) and Pod `api` in `api-ns` (nginx), labeled `app=api`.
3. NetworkPolicy `allow-api` in `client-ns`: policyTypes **Egress**, empty `podSelector` (all Pods in the namespace), egress to namespace `api-ns` and Pods `app=api` on TCP **80**.
4. The object exists. With an enforcing CNI, `caller` can reach `api` on port 80 and cannot reach an unlabeled Pod.
5. NetworkPolicy `block-metadata` in `client-ns` selects all Pods, policyTypes Egress, and uses an `ipBlock` of `0.0.0.0/0` with `except: ["169.254.169.254/32"]`.

## Procedure

No `kubectl create` for NetworkPolicy. Copy the egress example from [Declare Network Policy](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/) and set `namespaceSelector` plus `podSelector`. `kubectl explain networkpolicy.spec.egress`.

```bash
kubectl create ns client-ns
kubectl create ns api-ns
kubectl run caller --image=busybox:1.36 --restart=Never --command -n client-ns -- sleep 3600
kubectl run api --image=nginx:1.25 --labels=app=api -n api-ns
kubectl apply -f allow-api.yaml
```

`kubernetes.io/metadata.name` is set on the namespace by the apiserver. Use that label in the `namespaceSelector`.

`block-metadata` is a second file. `ipBlock.cidr` `0.0.0.0/0` with `except` drops only the link-local metadata address. `kubectl explain networkpolicy.spec.egress.ports` and `kubectl explain networkpolicy.spec.egress.to.ipBlock`.

kindnet does not enforce NetworkPolicy. The objects are still what this task checks.

## Verify

```bash
kubectl describe netpol allow-api -n client-ns
```

Expect policy type Egress, a namespace selector, a pod selector `app=api`, and port 80.
