# Task 02 — Secret as volume

## Objective

Mount a Secret as files (preferred over env for many cases).

## Time

6 min.

## Requirements

1. Secret `db-pass` in `cks-psa` with key `password`.
2. Pod mounts it at `/etc/db` read-only.
3. `cat /etc/db/password` works.

## Procedure

```bash
kubectl create secret generic db-pass --from-literal=password=practice -n cks-psa
kubectl run db --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n cks-psa -- sleep 3600 > db.yaml
```

Add a Secret volume at `/etc/db` with `readOnly: true`. Copy from [Secrets as files](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod). `kubectl explain pod.spec.volumes.secret`. Apply. Baseline PSA allows this.

## Verify

```bash
kubectl exec <pod -n cks-psa > -- cat /etc/db/password
```
