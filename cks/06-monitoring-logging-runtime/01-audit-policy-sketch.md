# Task 01 — Audit policy sketch

## Objective

Write a minimal audit policy that logs Secret metadata access at Metadata level and Pod exec at RequestResponse.

## Time

8 min for the local file. On the exam, placing it on the control plane and setting the apiserver flags is about 12 min.

## Requirements

1. Create file `audit-policy.yaml` locally (do not commit cluster secrets).
2. Include rules for `secrets` (Metadata) and `pods/exec` (RequestResponse).
3. Note which kube-apiserver flags point at the policy file and log path (from official auditing docs).

## Procedure

This task is a local file. On the exam you `ssh` the control plane, write the policy on that host, and set `--audit-policy-file` and `--audit-log-path` on `/etc/kubernetes/manifests/kube-apiserver.yaml`. Do not edit the kind apiserver for this sketch.

Copy a Policy from [Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/). Two rules: `secrets` at `Metadata`, `pods/exec` at `RequestResponse`. `kubectl explain --api-version=audit.k8s.io/v1 policy` works without applying. Flag names are on that page.

## Verify

Policy YAML is valid against the documented schema; flags listed in your notes.
