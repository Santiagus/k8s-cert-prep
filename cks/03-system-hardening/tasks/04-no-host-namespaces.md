# Task 04 — Reject hostNetwork / hostPID pattern

## Objective

Practice spotting and fixing Pods that share host namespaces.

## Time

5 min.

## Requirements

1. Namespace `cks-sys`.
2. Create Pod `isolated` that explicitly sets `hostNetwork: false`, `hostPID: false`, `hostIPC: false` (or omits them — default false) and Runs.
3. Show a **dry-run** or rejected attempt of a Pod with `hostNetwork: true` under a baseline PSA namespace **or** document why that Pod is dangerous (blast radius) if PSA is not labeled yet.
4. Prefer linking PSA task in domain 04 for the admission rejection path.

## Procedure

```bash
kubectl run isolated --image=nginx:1.25 -n cks-sys
```

Omitting `hostNetwork`, `hostPID`, and `hostIPC` leaves them false. That is the exam default too.

For the bad pattern, dry-run a Pod with `hostNetwork: true`. kind without a Pod Security label will admit it. On the exam, a baseline-enforced namespace rejects it (domain 04 task). If you do not apply the bad Pod, write one line on blast radius: the container shares the node network.

## Verify

```bash
kubectl get pod isolated -o jsonpath='{.spec.hostNetwork} {.spec.hostPID} {.spec.hostIPC}{"\n"}' -n cks-sys
# expect empty/false
```
