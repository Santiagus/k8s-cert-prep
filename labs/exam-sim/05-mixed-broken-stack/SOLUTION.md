# Solution — 05 mixed broken stack

## Triage order (suggested)

1. PVC / StorageClass (blocks Pod scheduling when volume pending).
2. Image tag.
3. Replicas → 1 (RWO PVC + multi-replica is painful).
4. ConfigMap env.
5. Service selector.

## Fix sketch

```bash
NS=sim-mixed

# PVC: storageClassName often immutable → recreate
kubectl delete deploy checkout -n "$NS"
kubectl delete pvc checkout-data -n "$NS"
kubectl apply -f - -n "$NS" <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: checkout-data
  namespace: sim-mixed
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
EOF

kubectl apply -f - -n "$NS" <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout
  namespace: sim-mixed
spec:
  replicas: 1
  selector:
    matchLabels:
      app: checkout
  template:
    metadata:
      labels:
        app: checkout
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
          env:
            - name: APP_ENV
              valueFrom:
                configMapKeyRef:
                  name: checkout-cfg
                  key: APP_ENV
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: checkout-data
EOF

kubectl patch svc checkout -p '{"spec":{"selector":{"app":"checkout"}}}' -n "$NS"
kubectl rollout status deploy/checkout --timeout=120s -n "$NS"
```

## Verify

```bash
./labs/exam-sim/05-mixed-broken-stack/verify.sh
```
