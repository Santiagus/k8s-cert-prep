# Task 04 — EncryptionConfiguration sketch

## Objective

Author a minimal at-rest encryption config for Secrets (paper/lab file — do not commit real keys).

## Time

8 min for the local file. On the exam, writing it on the control plane and setting the apiserver flag is about 12 min.

## Requirements

1. Create a local file `encryption-config.yaml` (keep it out of git or use a clearly fake key).
2. Use `aescbc` (or `aesgcm`) provider for `secrets` with an identity fallback.
3. Note the kube-apiserver flag `--encryption-provider-config=` and that **all** control-plane API servers need the same config.
4. List the high-level rotate-key steps from official docs (link, do not paste long quotes).

## Procedure

This task is a local file only. On the exam you `ssh` the control plane, write the file on that host, and add `--encryption-provider-config` to `/etc/kubernetes/manifests/kube-apiserver.yaml`. Do not edit the kind static Pod for this sketch.

Copy the `aescbc` provider plus `identity` fallback from [Encrypting Secret Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/). Use a fake key. Rotation (new key first, re-encrypt, drop the old key) is on that page. Do not commit the file.

## Verify

File matches the schema in [Encrypting Secret Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/); flags noted in Gaps.
