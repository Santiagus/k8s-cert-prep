# Task 07 — ResourceQuota and LimitRange

## Objective

Cap a namespace with a ResourceQuota and a LimitRange.

## Time

6 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `quota-lab`.
2. ResourceQuota `team` with a hard pod count of **4** and a hard CPU request of **1**.
3. LimitRange `defaults` that sets a default container CPU request of `100m` and a default CPU limit of `200m`.
4. A Deployment created without its own resources picks up those defaults.

## Procedure

Candidate shell. `kubectl create quota -h`. LimitRange has no create shortcut; copy the shape from [Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/). `kubectl explain limitrange.spec.limits`.

```bash
kubectl create ns quota-lab
kubectl create quota team --hard=pods=4,requests.cpu=1 -n quota-lab
```

Write `limitrange.yaml` with one `Container` limit, `defaultRequest.cpu: 100m`, `default.cpu: 200m`. Apply it, then create a Deployment with no resource fields:

```bash
kubectl apply -f limitrange.yaml
kubectl create deployment limited --image=nginx:1.25 -n quota-lab
```

## Verify

```bash
kubectl describe quota team -n quota-lab
kubectl get pod -o yaml -n quota-lab | grep -A4 resources
```

Expect the Pod CPU request `100m` and limit `200m`.
