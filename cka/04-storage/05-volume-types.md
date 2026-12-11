# Task 05 — emptyDir, hostPath, and volume choice

## Objective

Use an emptyDir for scratch data, and state when hostPath, a ConfigMap volume, or a PVC is the right volume.

## Time

6 min.

## Starting state

- Working cluster. Namespace `stor-lab` may already exist.

## Requirements

1. Namespace `stor-lab`.
2. Pod `scratch` (busybox, `sleep 3600`) with an **emptyDir** volume mounted at `/scratch`. `touch /scratch/ok` succeeds.
3. Do not mount a hostPath. In **Gaps** in this folder’s `README.md`, write one line each for hostPath, a ConfigMap volume, and a PVC: what it is for.

## Procedure

Candidate shell. `kubectl run` does not attach an emptyDir. Generate the Pod and add the volume. `kubectl explain pod.spec.volumes.emptyDir`.

```bash
kubectl create ns stor-lab
kubectl run scratch --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n stor-lab -- sleep 3600 > scratch.yaml
```

Add a volume named `scratch` of type `emptyDir`, mounted at `/scratch`. Apply the file.

hostPath mounts a directory of the **node** into the Pod (`kubectl explain pod.spec.volumes.hostPath`). A ConfigMap or Secret volume projects keys as files and is not durable disk. A PVC is the claim on a PV when the data must outlive the Pod (task 01).

## Verify

```bash
kubectl exec scratch -n stor-lab -- touch /scratch/ok
kubectl exec scratch -n stor-lab -- ls /scratch
```
