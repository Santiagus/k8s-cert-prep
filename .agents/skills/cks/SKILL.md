---
name: cks
description: CKS domain folder map and how to add notes and tasks for Certified Kubernetes Security Specialist prep. The task file includes the procedure.
---

# CKS

Load this skill when editing under `cks/` or when the task is CKS-specific.

## Domain map

Weights and folders: [`docs/curriculum.md`](../../../docs/curriculum.md). Index: [`cks/README.md`](../../../cks/README.md).

| Folder | Domain (weight) |
|--------|-----------------|
| `cks/01-cluster-setup/` | Cluster Setup (10%) |
| `cks/02-cluster-hardening/` | Cluster Hardening (15%) |
| `cks/03-system-hardening/` | System Hardening (15%) |
| `cks/04-minimize-microservice-vulns/` | Minimize Microservice Vulnerabilities (20%) |
| `cks/05-supply-chain/` | Supply Chain Security (20%) |
| `cks/06-monitoring-logging-runtime/` | Monitoring, Logging and Runtime Security (20%) |

## Adding content

1. Pick **one** topic folder from the map above.
2. Expand the `## NOTES` section of that folder’s `README.md` with short original notes and official docs (Kubernetes, Falco, Trivy, OPA/Gatekeeper, CIS as relevant — see `docs/sources.md`). Link each skill-checklist item to the task that practices it.
3. Add a numbered task file in that folder. The procedure and verify commands live in that same file (`notes-and-tasks`). List it in the folder `README.md`.
4. Assume CKA foundations; link to `shared/` or a CKA topic instead of duplicating basic kubectl notes.

## Anti-patterns

- Duplicating full CKA notes inside CKS folders.
- Committing proprietary CIS PDF text or paid lab dumps — link official pages instead.
- Mixing cluster-setup networking drills that span many domains into a single topic — prefer `labs/` when multi-topic.

## Verification

- Files land under the correct numbered folder.
- Curriculum weight cited matches `docs/curriculum.md`.
- Security tooling examples stay illustrative and free of real cluster secrets.
- The task file is enough to perform and check the drill. No `tasks/` or `solutions/` folder under the topic.
