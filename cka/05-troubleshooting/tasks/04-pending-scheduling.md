# Task 04 — Pending Pod (resources)

## Objective

Get Pod `heavy` scheduled and Running.

## Time

5 min.

## Starting state

```bash
kubectl apply -f cka/05-troubleshooting/setup/04-pending.yaml
```

## Requirements

1. Determine why `heavy` in `ts-pend` is Pending (`describe` / Events).
2. Fix resource requests to something realistic for your lab nodes (keep the Pod name).
3. Pod is Running.

## Procedure

Candidate shell. Same on the exam.

```bash
kubectl describe pod heavy -n ts-pend
```

Events say the requests do not fit the node. Resource requests are immutable on a running Pod spec. Export the Pod, lower `resources.requests` to something this node can take, delete, and apply. `kubectl explain pod.spec.containers.resources`. On the exam, read the node allocatable first (`kubectl describe node`) and stay under it.

## Verify

```bash
kubectl -n ts-pend describe pod heavy | grep -A5 Events
kubectl -n ts-pend get pod heavy
```
