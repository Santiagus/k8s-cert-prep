# Task 01 — Dynamic PVC mounted in a Pod

## Objective

Claim storage via the default StorageClass and mount it in a Pod.

## Time

7 min.

## Starting state

- kind cluster from [labs/kind-bootstrap/](../../../labs/kind-bootstrap/) with default StorageClass.

## Requirements

1. Namespace `stor-lab`.
2. PVC `data-pvc` requesting **1Gi**, access mode **ReadWriteOnce**, using the default StorageClass (omit `storageClassName` or set it explicitly to the default).
3. Pod `data-pod` mounting that PVC at `/data`, image `busybox:1.36`, command `sleep 3600`.
4. PVC `Bound`; Pod `Running`; you can `touch /data/ok` inside the Pod.

## Procedure

Candidate shell. There is no short generator for a sized PVC. Copy a PVC from [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/): 1Gi, ReadWriteOnce, omit `storageClassName` to use the default. `kubectl explain pvc.spec`.

```bash
kubectl create ns stor-lab
kubectl run data-pod --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n stor-lab -- sleep 3600 > data-pod.yaml
```

Add a `persistentVolumeClaim` volume named `data-pvc` mounted at `/data`. Volume shape: `kubectl explain pod.spec.volumes.persistentVolumeClaim` or [Configure a Pod to Use a PersistentVolume](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/). Then apply both files.

kind-bootstrap and a typical exam cluster both have a default StorageClass when the question says dynamic provisioning.

## Verify

```bash
kubectl get pvc data-pvc -n stor-lab
kubectl exec data-pod -n stor-lab -- touch /data/ok
kubectl exec data-pod -n stor-lab -- ls /data
```
