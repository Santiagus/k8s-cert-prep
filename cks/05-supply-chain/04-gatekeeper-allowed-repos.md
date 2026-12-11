# Task 04 — Gatekeeper allowed repos sketch

## Objective

Author a Gatekeeper-style ConstraintTemplate + Constraint that allows only approved registries (paper task; install optional).

## Time

10 min.

## Requirements

1. Write YAML for a ConstraintTemplate that validates Pod image strings (Rego can be minimal / illustrative).
2. Write a Constraint listing allowed prefixes: `registry.k8s.io/`, `docker.io/library/`.
3. Document the denial message for `evil.example/malware:1.0`.
4. Optional: install Gatekeeper on kind and apply; otherwise keep YAML in scratch and compare to [gatekeeper-library](https://github.com/open-policy-agent/gatekeeper-library) patterns.

## Procedure

Paper task unless you install Gatekeeper. The Gatekeeper library is not on the CKS allow list. Use it here: [allowedrepos](https://github.com/open-policy-agent/gatekeeper-library/tree/master/library/general/allowedrepos). On the exam, copy the template only from that question's Quick Reference. Do not memorize the Rego.

Set prefixes `registry.k8s.io/` and `docker.io/library/`. Denial text for `evil.example/malware:1.0` is the message in the Constraint. Apply on the exam only when the question says Gatekeeper is installed.

## Verify

YAML is coherent; if installed, evil image Pod is denied and allowlisted image admitted.
