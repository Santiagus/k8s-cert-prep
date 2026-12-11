# Task 01 — Deployment rollout and rollback

## Objective

Perform a rolling update and roll back to the previous revision.

## Time

5 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `work-lab`.
2. Deployment `web` with **3** replicas of `nginx:1.25`.
3. Update the container image to `nginx:1.26` and wait until the rollout finishes.
4. Confirm rollout history shows at least 2 revisions.
5. Roll back to the previous revision so running Pods use `nginx:1.25` again.
6. Scale the Deployment to **4** replicas, then back to **3**.

## Procedure

Candidate shell. Same on the exam. `kubectl set image -h` and `kubectl rollout -h`.

```bash
kubectl create ns work-lab
kubectl create deployment web --image=nginx:1.25 --replicas=3 -n work-lab
kubectl set image deployment/web nginx=nginx:1.26 -n work-lab
kubectl rollout status deployment/web -n work-lab
kubectl rollout undo deployment/web -n work-lab
kubectl scale deploy/web --replicas=4 -n work-lab
kubectl scale deploy/web --replicas=3 -n work-lab
```

`kubectl create deployment web` names the container `nginx`. If a question uses another name, read it with `kubectl get deploy web -o jsonpath='{.spec.template.spec.containers[0].name}' -n work-lab` before `set image`.

## Verify

```bash
kubectl rollout history deploy/web -n work-lab
kubectl get pods -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}' -n work-lab
# expect nginx:1.25 after rollback
kubectl get deploy web -n work-lab
# expect 3/3
```
