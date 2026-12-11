# Task 05 — Expand audit policy for Secrets + exec

## Objective

Extend the task 01 audit sketch with namespace narrowing and stage awareness.

## Time

6 min to extend the file. The apiserver edit is the same extra as task 01.

## Requirements

1. Local `audit-policy.yaml` (do not commit real cluster paths with secrets).
2. Secrets at `Metadata` for all namespaces.
3. `pods/exec` and `pods/portforward` at `RequestResponse`.
4. A catch-all `level: None` or low-noise rule for noisy read-only verbs if you understand the tradeoff (document it).
5. List apiserver flags again: policy file + log path.

## Procedure

Extend the task 01 file from the same [Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/) examples. Add `pods/portforward` at `RequestResponse`. A last rule `level: None` drops everything else — rules are first match, so it must be last. Note that tradeoff.

Exam vs kind is the same as task 01: this file stays local. On the exam the policy is on the control-plane host and the apiserver flags point at it.

## Verify

Policy validates against [Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/) schema.
