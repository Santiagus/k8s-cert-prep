# Task 05 — CoreDNS health check

## Objective

Confirm CoreDNS is healthy and that cluster DNS resolution works.

## Time

5 min.

## Starting state

- Working cluster.

## Requirements

1. Show CoreDNS Pods in `kube-system` are Ready.
2. Show the CoreDNS ConfigMap exists and contains a valid Corefile (do not break it).
3. From a test Pod in `default`, `nslookup kubernetes.default.svc.cluster.local` succeeds.
4. List one symptom you would check if DNS failed (e.g. kube-dns Service ClusterIP, CoreDNS logs) — add it under **Gaps** in this folder’s `README.md`.

## Procedure

Candidate shell. Do not edit the CoreDNS ConfigMap.

```bash
kubectl get pods -l k8s-app=kube-dns -n kube-system
kubectl get cm coredns -o yaml -n kube-system
kubectl run dns-test --rm -it --restart=Never --image=busybox:1.36 -- nslookup kubernetes.default.svc.cluster.local
```

If lookup fails, check Service `kube-dns` in `kube-system`, then `kubectl logs -l k8s-app=kube-dns -n kube-system`. Same order on the exam. Write the one failure symptom into notes.

## Verify

```bash
kubectl get pods -l k8s-app=kube-dns -n kube-system
kubectl get cm coredns -n kube-system
kubectl run dns-test --rm -it --restart=Never --image=busybox:1.36 -- nslookup kubernetes.default.svc.cluster.local
```
