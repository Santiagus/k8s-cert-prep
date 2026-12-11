# Task 10 — Helm upgrade and rollback

## Objective

Upgrade a Helm release and roll it back to the previous revision.

## Time

6 min.

## Starting state

- Release `web` in namespace `helm-lab` from task 05. If it is missing, install it with that task first.

## Requirements

1. Upgrade release `web` in `helm-lab` (same chart, a changed value or a newer chart version).
2. History shows at least two revisions.
3. Roll back to the previous revision.
4. Release status is `deployed`.

## Procedure

Candidate shell. Same on the exam. `helm upgrade -h` and `helm rollback -h`.

```bash
helm upgrade web bitnami/nginx --set replicaCount=2 -n helm-lab
helm history web -n helm-lab
helm rollback web -n helm-lab
```

Use the chart name you installed in task 05 if it is not `bitnami/nginx`. `--reuse-values` keeps the previous values when you only change the chart version.

## Verify

```bash
helm history web -n helm-lab
helm status web -n helm-lab
```
