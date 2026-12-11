# Task 02 — Custom StorageClass

## Objective

Create a non-default StorageClass and bind a PVC to it.

## Time

8 min.

## Starting state

- Cluster with local-path provisioner (kind-bootstrap) **or** another provisioner you document.

## Requirements

1. StorageClass `cka-local` using the same provisioner as `local-path` (or your lab's dynamic provisioner), reclaimPolicy **Retain**, VolumeBindingMode **WaitForFirstConsumer**.
2. Ensure `cka-local` is **not** the default class.
3. PVC `retain-pvc` in `stor-lab` requesting 500Mi RWO with `storageClassName: cka-local`.
4. Pod that mounts `retain-pvc` so binding can complete (WaitForFirstConsumer).
5. PVC becomes Bound.

## Procedure

Copy the lab's dynamic StorageClass and edit it. Do not memorize the provisioner string. On this cluster it is `local-path`. On the exam, read it with `kubectl get sc`.

```bash
kubectl get sc local-path -o yaml > cka-local.yaml
```

Set `name: cka-local`, `reclaimPolicy: Retain`, `volumeBindingMode: WaitForFirstConsumer`. Delete the default-class annotation and the resourceVersion fields. `kubectl explain storageclass`.

PVC `retain-pvc` in `stor-lab`: 500Mi, RWO, `storageClassName: cka-local` (same PVC template as task 01). A Pod must mount it or it stays Pending. That wait is the same on the exam.

## Verify

```bash
kubectl get sc cka-local -o yaml
kubectl get pvc retain-pvc -n stor-lab
```
