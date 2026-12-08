# Solution 02 — ImagePullBackOff

```bash
kubectl apply -f cka/05-troubleshooting/setup/02-imagepull.yaml
kubectl describe pod bad-image -n ts-pull
# Failed to pull image … not found
```

```bash
kubectl delete pod bad-image -n ts-pull
kubectl run bad-image --image=nginx:1.25 -n ts-pull
```

Or `kubectl set image` on a Deployment — here the object is a bare Pod, so recreate/replace.
