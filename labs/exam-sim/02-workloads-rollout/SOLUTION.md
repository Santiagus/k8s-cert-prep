# Solution — 02 workloads rollout

## Diagnose

```bash
kubectl get deploy,pods -n sim-wl
kubectl describe pod -l app=shop -n sim-wl | head -80
# ImagePullBackOff on nginx:1.25-does-not-exist; replicas=1; no SHOP_MODE
```

## Fix

```bash
kubectl set image deploy/shop nginx=nginx:1.25 -n sim-wl
kubectl scale deploy/shop --replicas=3 -n sim-wl
kubectl set env deploy/shop SHOP_MODE- -n sim-wl
kubectl patch deploy shop --type=json -p='[
  {"op":"add","path":"/spec/template/spec/containers/0/env","value":[
    {"name":"SHOP_MODE","valueFrom":{"configMapKeyRef":{"name":"shop-cfg","key":"MODE"}}}
  ]}
]' -n sim-wl
kubectl rollout status deploy/shop --timeout=120s -n sim-wl
```

If `env` already exists, prefer edit / replace via dry-run YAML:

```bash
kubectl get deploy shop -o yaml -n sim-wl > /tmp/shop.yaml
# set image nginx:1.25, replicas: 3, and:
# env:
# - name: SHOP_MODE
#   valueFrom:
#     configMapKeyRef:
#       name: shop-cfg
#       key: MODE
kubectl apply -f /tmp/shop.yaml -n sim-wl
```

## Verify

```bash
./labs/exam-sim/02-workloads-rollout/verify.sh
kubectl exec deploy/shop -n sim-wl -- printenv SHOP_MODE
```
