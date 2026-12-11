# Task 07 — RoleBinding and ClusterRoleBinding scope

## Objective

Show that a RoleBinding grants a ClusterRole only inside one namespace, and a ClusterRoleBinding grants it in every namespace.

## Time

5 min.

## Starting state

- Working cluster.

## Requirements

1. ClusterRole `secret-reader` can `get` and `list` `secrets`.
2. RoleBinding `secret-reader` in namespace `bind-a` grants that ClusterRole to user `scope-user`.
3. There is no binding in namespace `bind-b`.
4. `scope-user` can list secrets in `bind-a` and cannot list secrets in `bind-b`.
5. Do not add a ClusterRoleBinding for this user.

## Procedure

Candidate shell. Same on the exam. `kubectl create clusterrole -h` and `kubectl create rolebinding -h`.

```bash
kubectl create ns bind-a
kubectl create ns bind-b
kubectl create clusterrole secret-reader --verb=get,list --resource=secrets
kubectl create rolebinding secret-reader --clusterrole=secret-reader --user=scope-user -n bind-a
```

A RoleBinding that names a ClusterRole still applies only in the RoleBinding’s namespace. A ClusterRoleBinding would apply in every namespace. This task stops at the RoleBinding so the scope stays visible.

## Verify

```bash
kubectl auth can-i list secrets --as=scope-user -n bind-a
kubectl auth can-i list secrets --as=scope-user -n bind-b
```

Expect `yes` then `no`.
