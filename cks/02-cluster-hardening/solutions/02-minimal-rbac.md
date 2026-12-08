# Solution 02 — Minimal RBAC

```bash
kubectl create ns cks-hard 2>/dev/null || true
kubectl create sa cm-reader -n cks-hard
kubectl create role cm-reader --verb=get,list --resource=configmaps -n cks-hard
kubectl create rolebinding cm-reader --role=cm-reader --serviceaccount=cks-hard:cm-reader -n cks-hard
kubectl auth can-i get configmaps --as=system:serviceaccount:cks-hard:cm-reader -n cks-hard  # yes
kubectl auth can-i create pods --as=system:serviceaccount:cks-hard:cm-reader -n cks-hard     # no
```
