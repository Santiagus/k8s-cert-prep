# Task 09 — nodeSelector and pod anti-affinity

## Objective

Pin a Pod with `nodeSelector`, and keep two replicas of another app on different nodes.

## Time

8 min.

## Starting state

- Working cluster with at least two Ready nodes. A one-node cluster cannot satisfy anti-affinity; the object is still what you check.

## Requirements

1. Label one worker `tier=front`.
2. Namespace `place-lab`.
3. Pod `front` (image `nginx:1.25`) with `nodeSelector: tier=front`. It runs on that node.
4. Deployment `spread`, two replicas of `nginx:1.25`, with required pod anti-affinity on label `app=spread` and topology `kubernetes.io/hostname`.

## Procedure

Candidate shell. `kubectl label node <worker> tier=front`. `kubectl run` does not set `nodeSelector`. Generate the Pod and add the field. `kubectl explain pod.spec.nodeSelector`.

```bash
kubectl create ns place-lab
kubectl run front --image=nginx:1.25 --dry-run=client -o yaml -n place-lab > front.yaml
```

Set `spec.nodeSelector.tier: front` and apply `front.yaml`.

`podAffinity` uses the same topology key as anti-affinity when the question wants Pods together. This task uses `podAntiAffinity` so the replicas land on different nodes.

For the Deployment, `kubectl create deployment spread --image=nginx:1.25 --replicas=2 --dry-run=client -o yaml -n place-lab > spread.yaml`. Add label `app: spread` on the Pod template, and required pod anti-affinity from [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/). `kubectl explain pod.spec.affinity.podAntiAffinity`.

```bash
kubectl apply -f spread.yaml
```

kind `cka-prep` has more than one node when the bootstrap script created workers. A single-node cluster leaves the second replica Pending. That Pending Pod is the anti-affinity working.

## Verify

```bash
kubectl get pod front -o wide -n place-lab
kubectl get pods -o wide -l app=spread -n place-lab
```
