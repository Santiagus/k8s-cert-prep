# Task 10 — kubectl top

## Objective

Read node and Pod CPU and memory with `kubectl top`.

## Time

4 min.

## Starting state

- Working cluster. The exam cluster has metrics-server. This kind cluster often does not.

## Requirements

1. `kubectl top nodes` prints CPU and memory for each node.
2. `kubectl top pods -A` prints at least the `kube-system` Pods.

## Procedure

Candidate shell. Same on the exam.

```bash
kubectl top nodes
kubectl top pods -A
```

kind `cka-prep` often has no metrics-server, so these commands error with `Metrics API not available`. That install is not the exam step. On the exam, `top` is the command.

## Verify

On a cluster with metrics-server, both commands print millicores and MiB. On this kind cluster, the error names the metrics API, which is the signal that metrics-server is absent.
