# cka/04-storage

Storage (10%). Numbered files are the tasks.

| # | File | Focus | Time |
|---|------|--------|------|
| 01 | [01-pvc-pod.md](01-pvc-pod.md) | Dynamic PVC mounted in a Pod | 7 min |
| 02 | [02-storageclass.md](02-storageclass.md) | Custom StorageClass | 8 min |
| 03 | [03-static-pv.md](03-static-pv.md) | Static PV bind | 8 min |
| 04 | [04-reclaim-access.md](04-reclaim-access.md) | Access mode and reclaim | 5 min |
| 05 | [05-volume-types.md](05-volume-types.md) | emptyDir, hostPath, ConfigMap vs PVC | 6 min |
| | | **Total** | **34 min** |

## NOTES

Competencies: StorageClasses and dynamic provisioning; volume types, access modes, reclaim policies; PV / PVC management.

### Skill checklist

- [ ] PersistentVolume / PersistentVolumeClaim binding — [01-pvc-pod.md](01-pvc-pod.md), [03-static-pv.md](03-static-pv.md)
- [ ] Access modes: RWO, ROX, RWX — [04-reclaim-access.md](04-reclaim-access.md)
- [ ] Reclaim policies: Retain, Delete, Recycle (legacy) — [04-reclaim-access.md](04-reclaim-access.md)
- [ ] StorageClass parameters and the default-class annotation — [02-storageclass.md](02-storageclass.md)
- [ ] Mount a PVC into a Pod — [01-pvc-pod.md](01-pvc-pod.md)
- [ ] emptyDir and hostPath — [05-volume-types.md](05-volume-types.md)
- [ ] ConfigMap/Secret volumes versus PVCs — [05-volume-types.md](05-volume-types.md), [../02-workloads-scheduling/02-configmap-secret.md](../02-workloads-scheduling/02-configmap-secret.md)

### High-value commands

```bash
kubectl get sc,pv,pvc -A
kubectl describe pvc <name>
kubectl get events --field-selector involvedObject.name=<pvc>
```

### Doc links

- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Configure a Pod to Use a PersistentVolume for Storage](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/)
- [Dynamic Volume Provisioning](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/)

### Lab notes

- kind-bootstrap installs **local-path** as the default StorageClass. Dynamic PVC drills need it.
- RWO mounted by replicas on different nodes returns a Multi-Attach error. Use one replica for RWO tests.

### Gaps

<!-- after practice -->
