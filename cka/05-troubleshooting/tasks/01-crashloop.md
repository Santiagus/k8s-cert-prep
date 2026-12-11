# Task 01 — CrashLoopBackOff

## Objective

Restore a crashing Pod so it stays Running.

## Time

6 min.

## Starting state

```bash
kubectl apply -f cka/05-troubleshooting/setup/01-crashloop.yaml
```

## Requirements

1. Diagnose why Pod `flaky` in `ts-crash` is not staying up.
2. Fix the Pod so it runs a long-lived process (e.g. sleep) without changing the Pod name or namespace.
3. Pod status becomes `Running` and remains Ready.

## Procedure

Candidate shell. Same on the exam.

```bash
kubectl describe pod flaky -n ts-crash
kubectl logs flaky --previous -n ts-crash
```

The command exits. A Pod container command cannot be edited in place. `kubectl get pod flaky -o yaml -n ts-crash > flaky.yaml`, change `command` to a long sleep, delete the Pod, `kubectl apply -f flaky.yaml`. Keep the name and namespace. `kubectl explain pod.spec.containers.command`.

## Verify

```bash
kubectl -n ts-crash get pod flaky
kubectl -n ts-crash logs flaky
```
