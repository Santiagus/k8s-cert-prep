# Solution 01 — CrashLoopBackOff

```bash
kubectl apply -f cka/05-troubleshooting/setup/01-crashloop.yaml
kubectl describe pod flaky -n ts-crash
kubectl logs flaky -n ts-crash
# command exits 1 → CrashLoopBackOff
```

Fix (delete/recreate or replace Pod — immutable command field):

```bash
kubectl delete pod flaky -n ts-crash
kubectl run flaky --image=busybox:1.36 --restart=Always --command -n ts-crash -- sleep 3600
# or apply a corrected Pod YAML with the same name
```

**Failure modes:** Editing a live Pod's command via `kubectl edit` may be rejected; use replace/delete+create.
