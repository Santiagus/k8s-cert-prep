# Task 07 — Trivy config scan and SBOM

## Objective

Scan a Kubernetes manifest with Trivy and produce an SBOM for an image.

## Time

6 min.

## Starting state

- Trivy available locally or via the `aquasec/trivy` image (task 01).

## Requirements

1. A small Deployment manifest `pinned.yaml` for image `nginx:1.25`.
2. `trivy config` runs against that file. Record the count of misconfigs under **Gaps** in this folder’s `README.md`, not the full report.
3. An SBOM for `nginx:1.25` is written to `/tmp/nginx-sbom.cdx.json` in CycloneDX format.
4. `imagePullPolicy: IfNotPresent` with a digest does not re-check the registry every start. `Always` does. A digest already pins the bytes either way. Write that under Gaps.

## Procedure

```bash
kubectl create deployment pinned --image=nginx:1.25 --dry-run=client -o yaml > pinned.yaml
trivy config pinned.yaml
trivy image --format cyclonedx --output /tmp/nginx-sbom.cdx.json nginx:1.25
```

If the `trivy` binary is absent, `docker run --rm -v "$PWD:/work" aquasec/trivy:latest config /work/pinned.yaml` is the local runner. The exam command is `trivy config` and `trivy image`.

Kubesec (`kubesec scan pinned.yaml`) is the other static check named in this domain. Use it when the question names Kubesec. Trivy config covers the same idea for this task.

An SBOM lists the packages in the image. CI fails the build when the scan or the SBOM policy fails, before the image is admitted.

## Verify

```bash
test -s /tmp/nginx-sbom.cdx.json && echo sbom-ok
```
