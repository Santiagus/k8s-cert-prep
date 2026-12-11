# Task 07 — Node conditions

## Objective

Read node conditions and know the kubelet check the exam uses when a node is NotReady.

## Time

5 min.

## Starting state

- Working cluster. Do not stop kubelet on a node you still need.

## Requirements

1. For one node, record Ready, MemoryPressure, DiskPressure, and PIDPressure.
2. State the exam command that shows why kubelet is not posting Ready: `journalctl` on that node, after `ssh`.

## Procedure

Candidate shell for the node object. Same on the exam.

```bash
kubectl get nodes
kubectl describe node <name>
```

Read the Conditions block. Ready `False` with a kubelet reason is a node problem, not an app problem.

Exam: `ssh` the node named in the question, then:

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

kind `cka-prep` has no SSH. Do not stop kubelet to manufacture NotReady. The `describe` output on a Ready node is the practice; the `journalctl` line is the exam command.

## Verify

```bash
kubectl get nodes
```

You can point at the condition that would be `False` if the kubelet stopped posting status.
