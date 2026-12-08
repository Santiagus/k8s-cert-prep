# Solution 05 — Cordon and drain

```bash
kubectl create ns ts-drain
kubectl create deployment move --image=nginx:1.25 --replicas=3 -n ts-drain
kubectl rollout status deploy/move -n ts-drain

NODE=$(kubectl get pods -o jsonpath='{.items[0].spec.nodeName}' -n ts-drain)
echo "$NODE"

kubectl cordon "$NODE"
kubectl get node "$NODE"   # SchedulingDisabled

kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data
kubectl get pods -o wide -n ts-drain

kubectl uncordon "$NODE"
```

**Failure modes:** Draining the only node; forgetting `--ignore-daemonsets`; leaving the node cordoned.
