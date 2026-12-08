# Solution — 04 storage pvc

## Diagnose

```bash
kubectl get sc
kubectl describe pvc db-data -n sim-store
# storageClassName: fake-storage → no provisioner
kubectl describe pod db -n sim-store
```

## Fix

Point the PVC at the default class from kind-bootstrap (`local-path`), or omit `storageClassName` to use the default.

PVC `storageClassName` is immutable on many versions — delete and recreate the PVC (and Pod if needed):

```bash
kubectl delete pod db -n sim-store
kubectl delete pvc db-data -n sim-store
kubectl apply -f - -n sim-store <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
---
apiVersion: v1
kind: Pod
metadata:
  name: db
  labels:
    app: db
spec:
  containers:
    - name: box
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: db-data
EOF
kubectl wait --for=condition=Ready pod/db --timeout=120s -n sim-store
```

## Verify

```bash
./labs/exam-sim/04-storage-pvc/verify.sh
```
