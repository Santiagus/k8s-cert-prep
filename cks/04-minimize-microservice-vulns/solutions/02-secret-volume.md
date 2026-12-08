# Solution 02 — Secret volume

```bash
kubectl create secret generic db-pass --from-literal=password=changeme -n cks-psa
kubectl run secret-pod --image=busybox:1.36 --dry-run=client -o yaml --command -n cks-psa -- sleep 3600 > /tmp/sp.yaml
# add volumeMount + secret volume; apply
```
