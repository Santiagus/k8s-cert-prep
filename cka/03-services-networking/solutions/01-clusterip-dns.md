# Solution 01 — ClusterIP and DNS

```bash
kubectl create ns net-lab
kubectl create deployment web --image=nginx:1.25 --replicas=2 -n net-lab
kubectl expose deployment web --port=80 --target-port=80 --name=web -n net-lab
kubectl rollout status deploy/web -n net-lab

kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -n net-lab -- wget -qO- http://web
```

**Failure modes:** Service selector labels not matching Pod template labels; testing from wrong namespace without FQDN.
