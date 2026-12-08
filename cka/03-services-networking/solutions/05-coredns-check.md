# Solution 05 — CoreDNS check

```bash
kubectl get pods -l k8s-app=kube-dns -n kube-system
kubectl get cm coredns -o yaml -n kube-system
kubectl get svc kube-dns -n kube-system

kubectl run dns-test --rm -it --restart=Never --image=busybox:1.36 -- \
  nslookup kubernetes.default.svc.cluster.local
```

If DNS fails, typical checks: CoreDNS Pod logs (`kubectl logs -l k8s-app=kube-dns -n kube-system`); `kube-dns` Service Endpoints; node `/etc/resolv.conf` / kubelet DNS flags; recent Corefile edits.

Do **not** leave a broken Corefile in a shared lab.
