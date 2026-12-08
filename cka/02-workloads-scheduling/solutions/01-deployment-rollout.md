# Solution 01 — Deployment rollout and rollback

```bash
kubectl create ns work-lab
kubectl create deployment web --image=nginx:1.25 --replicas=3 -n work-lab
kubectl rollout status deploy/web -n work-lab

kubectl set image deploy/web nginx=nginx:1.26 -n work-lab
kubectl rollout status deploy/web -n work-lab
kubectl rollout history deploy/web -n work-lab

kubectl rollout undo deploy/web -n work-lab
kubectl rollout status deploy/web -n work-lab
kubectl get pods -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}' -n work-lab
```

**Failure modes:** Wrong container name in `set image` (default is often `nginx` when created via `create deployment`); not waiting for rollout.
