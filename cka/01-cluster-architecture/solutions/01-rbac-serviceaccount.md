# Solution 01 — RBAC for a deployer ServiceAccount

```bash
kubectl create ns rbac-lab
kubectl create sa deployer -n rbac-lab

kubectl create role deployer \
  --verb=get,list,watch,create,update,patch,delete \
  --resource=pods,deployments,deployments/scale -n rbac-lab

kubectl create rolebinding deployer \
  --role=deployer \
  --serviceaccount=rbac-lab:deployer -n rbac-lab

kubectl auth can-i create deployments --as=system:serviceaccount:rbac-lab:deployer -n rbac-lab
# yes
kubectl auth can-i create deployments --as=system:serviceaccount:rbac-lab:deployer -n default
# no
```

**Failure modes:** Binding the wrong SA namespace; using ClusterRole when the requirement is namespaced; forgetting `deployments` in `apps` API group — `kubectl create role` handles the API group for standard resources.
