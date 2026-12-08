# Solution 06 — logs --previous

```bash
kubectl apply -f cka/05-troubleshooting/setup/01-crashloop.yaml
# wait for a restart
kubectl get pod flaky -w -n ts-crash
# Ctrl+C when Restarts >= 1

kubectl logs flaky -n ts-crash
kubectl logs flaky --previous -n ts-crash | tee flaky-previous.txt

# then fix as in solution 01
kubectl delete pod flaky -n ts-crash
kubectl run flaky --image=busybox:1.36 --restart=Always --command -n ts-crash -- sleep 3600
```

`--previous` fails if the container never restarted — wait for CrashLoopBackOff first.
