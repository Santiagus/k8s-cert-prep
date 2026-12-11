# Task 07 — Verify platform binaries

## Objective

Check a Kubernetes release binary against its published checksum before trusting it.

## Time

5 min.

## Starting state

- Candidate shell with `curl` and `sha256sum`.

## Requirements

1. Download the checksum file for the stable `kubectl` Linux amd64 binary from `dl.k8s.io`.
2. Show the checksum of the local `kubectl` **or** of a freshly downloaded binary.
3. Say which kubeadm and kubelet binaries you would check the same way on a node before `kubeadm init`.

## Procedure

Candidate shell. Same check on the exam for a binary the question names. Replace `amd64` if the question names another architecture.

```bash
curl -fsSL -o /tmp/kubectl.sha256 "https://dl.k8s.io/release/$(curl -fsSL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
sha256sum "$(command -v kubectl)"
cat /tmp/kubectl.sha256
```

The two hashes match only when the local `kubectl` is that stable release. If they differ, download the binary next to the checksum and run `sha256sum -c` on that file. Do not replace a working `kubectl` on this machine as part of the task.

kubeadm and kubelet use the same `dl.k8s.io` path with `kubeadm` or `kubelet` in place of `kubectl`. On the exam those files are checked on the node that will run them.

## Verify

- `/tmp/kubectl.sha256` is a single hex string.
- You compared it to a local binary hash.
