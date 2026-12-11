# Task 08 — kubeadm upgrade and certificates

## Objective

Run the kubeadm upgrade check and list the cluster certificate expiry.

## Time

8 min.

## Starting state

- kubeadm control plane. kind `cka-prep` has no `kubeadm` and no SSH.

## Requirements

1. On the control-plane host, `kubeadm upgrade plan` runs.
2. `kubeadm certs check-expiration` lists the API server, etcd, and front-proxy certificates.
3. You can state the apply command for the version `upgrade plan` recommends. Do not upgrade this shared cluster unless it is disposable.

## Procedure

Exam: `ssh` the control-plane host named in the question, then `sudo -i`.

kind `cka-prep` has no SSH and no `kubeadm` binary. The commands below are the exam commands.

```bash
kubeadm upgrade plan
kubeadm certs check-expiration
```

Apply only on a disposable control plane, using the version from `upgrade plan`:

```bash
kubeadm upgrade apply <version>
```

`kubeadm upgrade apply -h` shows the flags. Certificate renewal, when a date is actually due, is `kubeadm certs renew -h`.

## Verify

- `upgrade plan` prints the current version and a target version.
- `certs check-expiration` prints a residual time for `apiserver` and `etcd-server`.
