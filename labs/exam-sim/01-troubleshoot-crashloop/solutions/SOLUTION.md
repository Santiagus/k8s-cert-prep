# Solution — 01 troubleshoot crashloop

## Diagnose

```bash
kubectl get pod web -n sim-crash
kubectl describe pod web -n sim-crash
kubectl logs web -n sim-crash
# expect: boom / exit 1 → CrashLoopBackOff
```

## Fix

Replace the command with a process that stays alive (exam style: delete+recreate or edit).

```bash
kubectl delete pod web --force --grace-period=0 -n sim-crash
kubectl apply -f - -n sim-crash <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  restartPolicy: Always
  containers:
    - name: web
      image: busybox:1.36
      command: ["sh", "-c", "echo ok; sleep 3600"]
EOF
kubectl wait --for=condition=Ready pod/web --timeout=60s -n sim-crash
```

Alternatively keep an HTTP server:

```bash
# image nginx:1.25 with no custom command also works if you recreate the Pod
```

## Verify

```bash
./labs/exam-sim/01-troubleshoot-crashloop/verify.sh
```

## Common misses

- Fixing only with `kubectl logs` and not changing the spec.
- Editing a field that kubelet ignores without recreating an immutable Pod field incorrectly — prefer delete + apply for Pods.
