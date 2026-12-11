# Task 03 — Static PV and PVC

## Objective

Pre-provision a PersistentVolume and bind a matching claim.

## Time

8 min.

## Starting state

- Working cluster. For kind, `hostPath` PVs are acceptable for learning (node-specific).

## Requirements

1. PersistentVolume `static-pv` with capacity **1Gi**, accessModes RWO, reclaimPolicy Retain, hostPath `/mnt/cka-static` (or equivalent), storageClassName **`manual`**.
2. PVC `static-pvc` in `stor-lab` requesting 1Gi RWO with `storageClassName: manual` (no dynamic provisioner for `manual`).
3. PVC binds to `static-pv`.
4. Pod `static-pod` mounts `static-pvc` at `/mnt/data`.

## Procedure

Copy PV and PVC examples from [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/). Set 1Gi, RWO, Retain, `storageClassName: manual`, hostPath `/mnt/cka-static` with `type: DirectoryOrCreate`. `kubectl explain pv.spec`. Pod: dry-run `busybox` sleep and mount the claim, same as task 01.

The PV is created from the candidate shell on the exam too. `DirectoryOrCreate` makes the directory on the node that mounts it. kind has no ssh; that type is enough inside the node container. If an exam question names a path that must already exist, `ssh` that node and `mkdir` it.

## Verify

```bash
kubectl get pv static-pv
kubectl get pvc static-pvc -n stor-lab
# STATUS Bound; VOLUME static-pv
```
