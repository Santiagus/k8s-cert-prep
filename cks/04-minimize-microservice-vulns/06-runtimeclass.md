# Task 06 — RuntimeClass for a sandbox runtime

## Objective

Create a RuntimeClass that selects a gVisor or Kata handler.

## Time

5 min.

## Starting state

- Working cluster. This kind cluster has no `runsc` or Kata handler.

## Requirements

1. RuntimeClass `gvisor` with handler `runsc`.
2. A second RuntimeClass is not required. You can say that Kata’s handler name is `kata`.
3. Do not leave a Pod stuck Pending by scheduling it onto a missing handler.

## Procedure

Candidate shell. RuntimeClass has no `kubectl create` shortcut. `kubectl explain runtimeclass --api-version=node.k8s.io/v1`.

```bash
kubectl apply -f - << 'EOF'
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
EOF
```

A Pod opts in with `spec.runtimeClassName: gvisor`. gVisor’s handler is `runsc`. Kata’s handler is `kata`. The node must have that runtime installed or the Pod stays Pending. This cluster does not, so stop at the RuntimeClass.

## Verify

```bash
kubectl get runtimeclass gvisor
```

Expect handler `runsc`.
