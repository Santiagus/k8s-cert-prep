# Solution — 06 rbac fix

## Diagnose

```bash
kubectl get sa,role,rolebinding -n sim-rbac
kubectl describe role auditor-role -n sim-rbac
kubectl describe rolebinding auditor-binding -n sim-rbac
kubectl auth can-i list pods --as=system:serviceaccount:sim-rbac:auditor -n sim-rbac
```

## Fix

```bash
kubectl apply -f - -n sim-rbac <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: auditor-role
  namespace: sim-rbac
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: auditor-binding
  namespace: sim-rbac
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: auditor-role
subjects:
  - kind: ServiceAccount
    name: auditor
    namespace: sim-rbac
EOF

kubectl auth can-i list pods --as=system:serviceaccount:sim-rbac:auditor -n sim-rbac
kubectl auth can-i delete pods --as=system:serviceaccount:sim-rbac:auditor -n sim-rbac
```

## Verify

```bash
./labs/exam-sim/06-rbac-fix/verify.sh
```
