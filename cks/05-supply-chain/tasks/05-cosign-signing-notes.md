# Task 05 — Image signing with Cosign (notes + optional verify)

## Objective

Practice the Sigstore/Cosign mental model used on CKS supply-chain items.

## Time

8 min.

## Requirements

1. Install Cosign locally **or** use the official container image.
2. Record the difference between key-based (`cosign generate-key-pair` + `sign`/`verify`) and keyless (OIDC) flows — short bullets in Gaps.
3. Optionally sign a local/test image you control; do **not** commit private keys.
4. Note how admission (Kyverno/Gatekeeper + Cosign) can require signatures before Pods start — link official docs, no paid dumps.

## Procedure

`cosign version` and `cosign -h`. sigstore.dev is not on the CKS allow list unless that question's Quick Reference links it.

Locally, install from the [Cosign install page](https://docs.sigstore.dev/cosign/system_config/installation/) or use the published image. Key-based vs keyless is on the [Cosign overview](https://docs.sigstore.dev/cosign/overview/). Write short Gaps bullets from that page. Do not memorize the OIDC flow. Do not commit keys.

A signature check before a Pod starts is a Kyverno or Gatekeeper policy. Those sites are for this lab, not the exam browser, unless the question links them.

## Verify

You can explain sign → registry → verify/admit; optional `cosign verify` succeeds on your test image.
