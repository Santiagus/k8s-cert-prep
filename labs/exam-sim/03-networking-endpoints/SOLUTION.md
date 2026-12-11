# Solution — 03 networking endpoints

## Diagnose

```bash
kubectl get pods --show-labels -n sim-net
kubectl get svc api -o yaml -n sim-net | grep -A5 selector
kubectl get endpoints api -n sim-net
# Pods: app=api ; Service: app=api-v2 → no endpoints
```

## Fix

Align selector (fastest):

```bash
kubectl patch svc api -p '{"spec":{"selector":{"app":"api"}}}' -n sim-net
kubectl get endpoints api -n sim-net
```

Or relabel Pods (worse if Deployment keeps rewriting labels) — prefer fixing the Service.

## Verify

```bash
./labs/exam-sim/03-networking-endpoints/verify.sh
```
