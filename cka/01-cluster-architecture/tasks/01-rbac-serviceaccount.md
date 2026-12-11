# Task 01 — RBAC for a deployer ServiceAccount

## Objective

Grant a ServiceAccount permission to manage Deployments and Pods in one namespace only.

## Time

6 min.

## Starting state

- Working cluster (kind `cka-prep` is fine).
- No objects from this task exist yet.

## Requirements

1. Create namespace `rbac-lab`.
2. Create ServiceAccount `deployer` in `rbac-lab`.
3. Create a Role that allows `get`, `list`, `watch`, `create`, `update`, `patch`, `delete` on `pods` and `deployments` (include `deployments/scale` if you use scale subresource) in `rbac-lab`.
4. Bind that Role to ServiceAccount `deployer`.
5. Prove authorization: as that ServiceAccount, `create` of Deployments in `rbac-lab` should be allowed; the same check in namespace `default` should be denied.

## Procedure

Candidate shell. Same on the exam. `kubectl create role -h` lists `--verb` and `--resource`.

```bash
kubectl create ns rbac-lab
kubectl create sa deployer -n rbac-lab
kubectl create role deployer --verb=get,list,watch,create,update,patch,delete --resource=pods,deployments,deployments/scale -n rbac-lab
kubectl create rolebinding deployer --role=deployer --serviceaccount=rbac-lab:deployer -n rbac-lab
```

Then the Verify `auth can-i` lines. Expect `yes` in `rbac-lab` and `no` in `default`.

## Verify

```bash
kubectl get sa deployer -n rbac-lab
kubectl get role,rolebinding -n rbac-lab
kubectl auth can-i create deployments --as=system:serviceaccount:rbac-lab:deployer -n rbac-lab
kubectl auth can-i create deployments --as=system:serviceaccount:rbac-lab:deployer -n default
```

Expect: `yes` then `no`.
