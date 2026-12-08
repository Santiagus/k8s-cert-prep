# Solution 04 — NetworkPolicy

```bash
kubectl create ns policy-lab
kubectl run backend --image=nginx:1.25 --labels=role=backend -n policy-lab
kubectl expose pod backend --port=80 --name=backend -n policy-lab
kubectl run frontend --image=busybox:1.36 --labels=role=frontend --command -n policy-lab -- sleep 3600
kubectl run other --image=busybox:1.36 --labels=role=other --command -n policy-lab -- sleep 3600
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-frontend
  namespace: policy-lab
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 80
```

```bash
kubectl apply -f /tmp/netpol.yaml
```

**CNI:** Without policy enforcement, both wget calls may succeed — still valid YAML practice. For real deny behavior, install Calico (or similar) on kind.

**Failure modes:** Empty `podSelector: {}` accidentally selecting all pods; forgetting `policyTypes`.
