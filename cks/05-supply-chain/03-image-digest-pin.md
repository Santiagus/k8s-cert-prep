# Task 03 — Pin an image by digest

## Objective

Deploy with an immutable image reference instead of a floating tag.

## Time

5 min.

## Requirements

1. Namespace `cks-supply`.
2. Resolve a digest for `nginx:1.25` (crane, docker inspect, or Trivy/registry) **or** use any known `nginx@sha256:…` you trust from your local pull.
3. Deployment `pinned` with container image set to `nginx@sha256:…` (not `:1.25` alone).
4. Note in Gaps why `:latest` is dangerous on exams and in prod.

## Procedure

The exam often prints the digest in the question. Locally, resolve it after a pull. Do not memorize a hash.

```bash
docker image inspect nginx:1.25 --format '{{index .RepoDigests 0}}'
kubectl create ns cks-supply
kubectl create deployment pinned --image=nginx@sha256:<digest> -n cks-supply
```

Use the full `nginx@sha256:…` string, not `:1.25`. One Gaps line: `:latest` moves and is not what you scanned.

## Verify

```bash
kubectl get deploy pinned -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}' -n cks-supply
# must contain @sha256:
```
