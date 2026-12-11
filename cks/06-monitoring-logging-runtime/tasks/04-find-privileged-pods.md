# Task 04 — Hunt privileged / hostNetwork Pods

## Objective

Practice investigation commands you will need under time pressure.

## Time

6 min.

## Requirements

1. In any namespace (or create `cks-runtime`), deploy one **deliberately bad** Pod `risky` with `privileged: true` **or** `hostNetwork: true` (tear down after).
2. Use `kubectl get pods -A -o json` + `jq` **or** `kubectl get pods -o jsonpath=…` to list privileged and hostNetwork Pods cluster-wide.
3. Delete `risky` when done.
4. Note one remediation: delete Pod, fix controller template, or enforce PSA/Gatekeeper.

## Procedure

Create `cks-runtime` without a restricted Pod Security label, or kind will reject the bad Pod. The exam hunt is the same `kubectl`/`jq` command. `jq` is on the exam shell.

```bash
kubectl run risky --image=nginx:1.25 --dry-run=client -o yaml -n cks-runtime > risky.yaml
```

Set `hostNetwork: true` or `privileged: true`, apply, then:

```bash
kubectl get pods -A -o json | jq '.items[] | select(.spec.hostNetwork==true or .spec.containers[].securityContext.privileged==true) | .metadata.name'
```

Delete `risky` after. One note: delete the Pod and fix the controller, or enforce PSA so it cannot come back.

## Verify

Your hunt command prints `risky`; after delete it is gone.
