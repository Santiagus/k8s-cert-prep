# Task 02 — Registry allowlist (Kyverno or Gatekeeper)

## Objective

Write (and optionally apply) a policy that only allows images from `registry.k8s.io/` and `docker.io/library/`.

## Time

10 min.

## Requirements

1. Author a Kyverno ClusterPolicy **or** Gatekeeper ConstraintTemplate+Constraint (YAML in your scratch dir).
2. Document how a Pod using `evil.example/malware:latest` would be blocked.
3. Installing the admission controller on kind is optional but recommended once.

## Procedure

Kyverno and Gatekeeper sites are not on the CKS allow list. Use them in this lab. On the exam, open a template only if that question's Quick Reference links one. Do not memorize the policy.

Local start: Kyverno catalog policy "restrict image registries", or Gatekeeper [allowedrepos](https://github.com/open-policy-agent/gatekeeper-library/tree/master/library/general/allowedrepos). Change prefixes to `registry.k8s.io/` and `docker.io/library/`. `evil.example/malware:latest` matches neither, so admission denies it.

Installing the controller is optional here. On the exam, apply only if the question says the controller is already installed.

## Verify

Policy YAML validates conceptually; if controller installed, evil image Pod is denied.
