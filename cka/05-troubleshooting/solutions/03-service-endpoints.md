# Solution 03 — Empty Endpoints

```bash
kubectl apply -f cka/05-troubleshooting/setup/03-service-endpoints.yaml
kubectl get endpoints store -n ts-svc
# empty — Service selector app=storefront vs Pods app=store
```

Fix the Service selector:

```bash
kubectl patch svc store -p '{"spec":{"selector":{"app":"store"}}}' -n ts-svc
kubectl get endpoints store -n ts-svc
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -n ts-svc -- wget -qO- http://store
```

**Failure modes:** Changing Pod labels without updating Deployment selector (immutable); patching the wrong field.
