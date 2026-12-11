# Task 01 — Scan an image with Trivy

## Objective

Run Trivy against a public image and capture a summary.

## Time

5 min when `trivy` is on PATH. A first image pull can add a few minutes.

## Requirements

1. Install Trivy locally (or use the official container image).
2. Scan `nginx:1.25` (or another image you deploy in lab).
3. Record count of HIGH/CRITICAL findings in your notes Gaps (do not paste full CVE dumps into the repo).

## Procedure

`trivy image -h` when the binary is on `PATH`. The Trivy docs site is not on the CKS allow list unless that question's Quick Reference links it.

```bash
trivy image --severity HIGH,CRITICAL nginx:1.25
```

This host may not have `trivy`. Local stand-in: `docker run --rm aquasec/trivy:latest image --severity HIGH,CRITICAL nginx:1.25`. Note the counts in Gaps. Do not paste the CVE table into the repo.

## Verify

Trivy exits and prints a vulnerability table; you noted HIGH/CRITICAL counts.
