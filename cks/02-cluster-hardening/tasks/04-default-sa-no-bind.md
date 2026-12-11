# Task 04 — Do not privilege the default SA

## Objective

Run a workload with a dedicated SA and prove `default` stays unprivileged.

## Time

7 min.

## Requirements

1. Namespace `cks-hard`.
2. SA `app-sa`; Role allowing `get/list` on `configmaps`; RoleBinding to **`app-sa` only**.
3. Pod `app` that sets `serviceAccountName: app-sa` and `automountServiceAccountToken: true` (needs API) **or** false if unused — pick one and document.
4. Show `auth can-i` as `default` SA cannot get configmaps; `app-sa` can.

## Procedure

Bind the Role to `app-sa` only. Do not add `default` to the binding.

```bash
kubectl create sa app-sa -n cks-hard
kubectl create role app-cm --verb=get,list --resource=configmaps -n cks-hard
kubectl create rolebinding app-cm --role=app-cm --serviceaccount=cks-hard:app-sa -n cks-hard
kubectl run app --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n cks-hard -- sleep 3600 > app.yaml
```

Set `serviceAccountName: app-sa`. `kubectl explain pod.spec.serviceAccountName`. Apply. Leave automount true if the Pod needs the API, false if it does not, and note which you picked.

## Verify

```bash
kubectl auth can-i get configmaps --as=system:serviceaccount:cks-hard:app-sa -n cks-hard
kubectl auth can-i get configmaps --as=system:serviceaccount:cks-hard:default -n cks-hard
kubectl -n cks-hard get pod app -o jsonpath='{.spec.serviceAccountName}{"\n"}'
```
