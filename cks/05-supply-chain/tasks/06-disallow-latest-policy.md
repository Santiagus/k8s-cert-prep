# Task 06 — Disallow `:latest` tag (policy sketch)

## Objective

Write a Kyverno (or Gatekeeper) policy that blocks container images ending in `:latest` or lacking a tag digest.

## Time

8 min.

## Requirements

1. Author a ClusterPolicy / Constraint YAML in scratch (minimal original policy).
2. State two test cases: `nginx:latest` (deny) and `nginx:1.25` or `@sha256:…` (allow — depending on your rule strictness).
3. Optional apply on kind if Kyverno/Gatekeeper is installed.

## Procedure

Same doc rule as the registry task. Kyverno and Gatekeeper sites are for this lab. On the exam, use the Quick Reference link if the question gives one. Do not write the pattern from memory.

Locally, copy the catalog policy "disallow latest tag" (or the Gatekeeper equivalent) into a scratch file. Test cases: `nginx:latest` denied, `nginx:1.25` or `nginx@sha256:…` allowed. Apply on kind only if the controller is already installed.

## Verify

Policy logic is clear; if applied, `:latest` Pod create fails.
