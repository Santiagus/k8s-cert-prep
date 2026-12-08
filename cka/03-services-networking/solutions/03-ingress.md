# Solution 03 — Ingress

Install controller first (kind example — see kind ingress docs):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl rollout status deploy/ingress-nginx-controller -n ingress-nginx
```

```bash
kubectl create deployment web --image=nginx:1.25 -n net-lab 2>/dev/null || true
kubectl expose deployment web --port=80 -n net-lab 2>/dev/null || true
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ing
  namespace: net-lab
spec:
  # ingressClassName: nginx   # set if your controller requires it
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

```bash
kubectl apply -f /tmp/web-ing.yaml
kubectl get ing web-ing -n net-lab
```

**Failure modes:** Missing IngressClass; controller not Ready; wrong Service name/port.
