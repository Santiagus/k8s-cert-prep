# cks/05-supply-chain

Supply Chain Security (20%). Numbered files are the tasks.

- [01-trivy-scan.md](01-trivy-scan.md) — Trivy image scan — 5 min
- [02-kyverno-registry-policy.md](02-kyverno-registry-policy.md) — registry allowlist — 10 min
- [03-image-digest-pin.md](03-image-digest-pin.md) — digest pin — 5 min
- [04-gatekeeper-allowed-repos.md](04-gatekeeper-allowed-repos.md) — Gatekeeper repos — 10 min
- [05-cosign-signing-notes.md](05-cosign-signing-notes.md) — Cosign — 8 min
- [06-disallow-latest-policy.md](06-disallow-latest-policy.md) — block `:latest` — 8 min
- [07-trivy-config-sbom.md](07-trivy-config-sbom.md) — config scan and SBOM — 6 min
- [08-image-pull-secret.md](08-image-pull-secret.md) — imagePullSecret — 5 min

**Total: 57 min.**

## NOTES

Competencies: minimize base images; SBOM / CI; allowed registries and signed artifacts; static analysis (Trivy, admission).

### Skill checklist

- [ ] Trivy image scan; act on HIGH/CRITICAL — [01-trivy-scan.md](01-trivy-scan.md)
- [ ] Pin by digest; avoid `:latest` — [03-image-digest-pin.md](03-image-digest-pin.md), [06-disallow-latest-policy.md](06-disallow-latest-policy.md)
- [ ] Kyverno or Gatekeeper registry / tag / signature policy — [02-kyverno-registry-policy.md](02-kyverno-registry-policy.md), [04-gatekeeper-allowed-repos.md](04-gatekeeper-allowed-repos.md), [05-cosign-signing-notes.md](05-cosign-signing-notes.md)
- [ ] SBOM (Trivy or Syft) and why CI gates matter — [07-trivy-config-sbom.md](07-trivy-config-sbom.md)
- [ ] Cosign / Sigstore verify before admit — [05-cosign-signing-notes.md](05-cosign-signing-notes.md)
- [ ] Dockerfile and YAML static checks (Trivy config, Kubesec) — [07-trivy-config-sbom.md](07-trivy-config-sbom.md)
- [ ] `imagePullPolicy` `IfNotPresent` vs `Always` with digests — [07-trivy-config-sbom.md](07-trivy-config-sbom.md), [08-image-pull-secret.md](08-image-pull-secret.md)
- [ ] Private registries and imagePullSecrets — [08-image-pull-secret.md](08-image-pull-secret.md)

### High-value commands

```bash
trivy image nginx:1.25
trivy image --severity HIGH,CRITICAL nginx:1.25
trivy config deploy.yaml
kubectl set image deploy/web web=nginx@sha256:<digest> -n supply
cosign verify --key cosign.pub <image>
```

### Mental model

```
Build → scan (Trivy) → sign (Cosign) → registry
                          ↓
Admission (Kyverno/Gatekeeper) → only allowed / verified images
                          ↓
Cluster runtime
```

### Doc / tool links

- [Trivy](https://aquasecurity.github.io/trivy/)
- [Kyverno](https://kyverno.io/) · [Kyverno policies](https://kyverno.io/policies/)
- [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/)
- [Gatekeeper library](https://github.com/open-policy-agent/gatekeeper-library)
- [Cosign](https://docs.sigstore.dev/cosign/system_config/installation/) · [Sigstore](https://docs.sigstore.dev/)
- [Kubesec](https://kubesec.io/)
- [Syft (SBOM)](https://github.com/anchore/syft)
- Repo aid: [resources/cks-tools.md](../../resources/cks-tools.md)

### Gaps

<!-- after practice: record HIGH/CRITICAL counts for images you scan — not CVE dumps -->
