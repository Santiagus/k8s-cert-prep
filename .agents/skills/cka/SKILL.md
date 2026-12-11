---
name: cka
description: CKA domain folder map and how to add notes and tasks for Certified Kubernetes Administrator prep. The task file includes the procedure.
---

# CKA

Load this skill when editing under `cka/` or when the task is CKA-specific.

## Domain map

Weights and folders: [`docs/curriculum.md`](../../../docs/curriculum.md). Index: [`cka/README.md`](../../../cka/README.md).

| Folder | Domain (weight) |
|--------|-----------------|
| `cka/01-cluster-architecture/` | Cluster Architecture, Installation & Configuration (25%) |
| `cka/02-workloads-scheduling/` | Workloads & Scheduling (15%) |
| `cka/03-services-networking/` | Services & Networking (20%) |
| `cka/04-storage/` | Storage (10%) |
| `cka/05-troubleshooting/` | Troubleshooting (30%) |

## Adding content

1. Pick **one** topic folder from the map above.
2. Expand the `## NOTES` section of that folder’s `README.md` with short original notes and kubernetes.io links (see `notes-and-tasks`). Link each skill-checklist item to the task that practices it.
3. Add a numbered task file in that folder. The procedure and verify commands live in that same file (`notes-and-tasks`). List it in the folder `README.md`.
4. Prefer studying CKA domains before CKS (CKA is a CKS sit prerequisite).
5. Write the procedure with the exam terminal steps in the `kubectl-exam` skill.

## Anti-patterns

- Editing every CKA topic in one PR.
- Copying paid simulator scenarios into the tree.
- Putting multi-domain timed drills here — those belong in `labs/`.
- Teaching a kind-only command path for a task the exam runs on the node.

## Verification

- Files land under the correct numbered folder.
- Curriculum weight cited matches `docs/curriculum.md` (re-check CNCF if updating weights).
- The task file is enough to perform and check the drill. No `tasks/` or `solutions/` folder under the topic.
