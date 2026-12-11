# Task 05 — Taints, tolerations, and node affinity

## Objective

Schedule a Pod onto a tainted worker using a matching toleration and a node label affinity.

## Time

8 min.

## Starting state

- kind cluster with at least one worker node (bootstrap lab).

## Requirements

1. Pick one **worker** node. Label it `disk=ssd`.
2. Taint that node `dedicated=storage:NoSchedule`.
3. Namespace `sched-lab`.
4. Pod `ssd-pod` (image `nginx:1.25`) that:
   - tolerates `dedicated=storage` with effect `NoSchedule`
   - requires node affinity for `disk=ssd` (requiredDuringSchedulingIgnoredDuringExecution)
5. Pod reaches Running on the labeled/tainted node.

## Procedure

Candidate shell for the API objects. The exam names the node. On this kind cluster, pick a worker (`kubectl get nodes`).

```bash
kubectl label node <worker> disk=ssd
kubectl taint node <worker> dedicated=storage:NoSchedule
kubectl create ns sched-lab
kubectl run ssd-pod --image=nginx:1.25 --dry-run=client -o yaml -n sched-lab > ssd-pod.yaml
```

Add the toleration and required node affinity in that file. Do not memorize the blocks. Copy from [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) and [Assign Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/). `kubectl explain pod.spec.tolerations` and `kubectl explain pod.spec.affinity.nodeAffinity`. Then `kubectl apply -f ssd-pod.yaml`.

When finished: `kubectl taint node <worker> dedicated=storage:NoSchedule-`.

## Verify

```bash
kubectl -n sched-lab get pod ssd-pod -o wide
# NODE should be the worker you labeled
```

Cleanup when done: remove the taint so other drills are not blocked.
