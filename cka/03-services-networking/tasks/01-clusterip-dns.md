# Task 01 — ClusterIP Service and DNS

## Objective

Expose a Deployment over ClusterIP and resolve it via in-cluster DNS.

## Time

5 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `net-lab`.
2. Deployment `web` with 2 replicas of `nginx:1.25`.
3. ClusterIP Service `web` selecting those Pods, port **80**.
4. From a throwaway Pod in `net-lab`, resolve `web.net-lab.svc.cluster.local` and fetch HTTP from `http://web`.

## Procedure

Candidate shell. Same on the exam. `kubectl expose` defaults to ClusterIP. `kubectl expose -h`.

```bash
kubectl create ns net-lab
kubectl create deployment web --image=nginx:1.25 --replicas=2 -n net-lab
kubectl expose deployment web --port=80 -n net-lab
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -n net-lab -- wget -qO- http://web
```

## Verify

```bash
kubectl -n net-lab get svc web
kubectl -n net-lab run tmp --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- http://web
```
