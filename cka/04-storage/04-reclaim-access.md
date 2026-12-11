# Task 04 — Reclaim policy and access modes quiz-in-cluster

## Objective

Demonstrate understanding of reclaim policy after deleting a PVC bound to a Retain PV.

## Time

5 min.

## Starting state

- Complete task 03 (static PV with Retain) or recreate equivalent objects.

## Requirements

1. With `static-pvc` Bound to a Retain PV, delete the PVC.
2. Observe PV status (expect **Released**, not automatically Available).
3. Document in notes what you must clear/edit on the PV before it can bind a new claim (claimRef).
4. State which access mode you would pick for a shared NFS-style read/write mount across nodes (**ReadWriteMany**) vs single-node database (**ReadWriteOnce**) — add one line to notes Gaps.

## Procedure

Candidate shell. Same on the exam.

```bash
kubectl delete pvc static-pvc -n stor-lab
kubectl get pv static-pv
```

Phase becomes `Released`. `spec.claimRef` is still set. To bind a new claim, `kubectl edit pv static-pv` and clear `claimRef`. The Retain section of [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) shows that field. Add one notes line: ReadWriteMany for shared NFS-style mounts, ReadWriteOnce for a single-node volume.

## Verify

```bash
kubectl get pv static-pv
# Phase: Released after PVC delete (Retain)
```
