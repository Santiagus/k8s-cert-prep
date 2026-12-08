# Study guide

This is the document to follow. Other folders are references it points at: concept notes, practice tasks, worked solutions, the local cluster, and timed drills.

**Order inside every domain:** course section (optional) → `notes.md` → `tasks/` → `solutions/` → jot gaps back into `notes.md` → matching exam sim.

Do not start by browsing `resources/`, `labs/`, and `docs/` in parallel. Use the index at the bottom when you need a specific reference.

## What each place is for

| Open this | When |
|-----------|------|
| This file | Deciding what to do next |
| [curriculum.md](curriculum.md) | Checking official domain names and weights |
| [sources.md](sources.md) | Looking up an official doc or an external course |
| [resources/apartment-model.md](../resources/apartment-model.md) | Remembering cluster, node, Pod, Service — and which exam failures sit where |
| [resources/local-clusters.md](../resources/local-clusters.md) | Creating or tearing down the practice cluster |
| `cka/<domain>/notes.md` | Learning the concepts for one domain |
| `cka/<domain>/tasks/` | Doing the exercises (no answers in these files) |
| `cka/<domain>/solutions/` | Checking your work after you have tried |
| [labs/exam-sim/](../labs/exam-sim/) | Timed broken-cluster drill after the tasks |
| [resources/](../resources/) | kubectl speed, YAML habits, exam-day logistics |

## One-time setup

1. Read [resources/local-clusters.md](../resources/local-clusters.md). This repo uses **kind**. That page has the WSL2 install commands for Docker, `kubectl`, and `kind`.
2. From the repo root:

```bash
./labs/kind-bootstrap/create-cluster.sh
kubectl get nodes
```

3. Skim [resources/kubectl-cheatsheet.md](../resources/kubectl-cheatsheet.md) and [resources/yaml-patterns.md](../resources/yaml-patterns.md). Use them while you practice; do not memorize them first.
4. Tear the cluster down when you stop: `./labs/kind-bootstrap/delete-cluster.sh`.

kubeadm install, upgrade, and etcd restore are closer to a VM lab than to kind. That exception is in [local-clusters.md](../resources/local-clusters.md).

## External courses

Use these to hear a concept explained, then come back here and do the tasks. Do not paste course or exam scenarios into this repo.

- [Certified Kubernetes Administrator (CKA) with Practice Tests (Udemy)](https://www.udemy.com/course/certified-kubernetes-administrator-with-practice-tests/learn/lecture/14224074?start=0#overview) — Mumshad Mannambeth / KodeKloud. Lecture `14224074` is one bookmark inside the course; follow the course section that matches the domain you are on.
- [YouTube: Kubernetes CKA lecture](https://www.youtube.com/watch?v=l57xKN6OBhY) — same role: watch the matching section, then practice in this repo.

Official docs stay the source of truth when a video and kubernetes.io disagree. Full link list: [sources.md](sources.md).

## Domain loop

Copy this checklist for each row in the CKA order below.

- [ ] Watch the matching course section (optional).
- [ ] Read that domain’s `notes.md`. Tick the skill checklist. Follow the kubernetes.io links for anything that is still fuzzy.
- [ ] Open `tasks/README.md`. Do the task files in number order. Leave `solutions/` closed.
- [ ] Compare with `solutions/`. Fix the cluster until the task outcome is true.
- [ ] Write what you missed under **Gaps** in `notes.md`.
- [ ] Run the matching exam sim: `setup.sh`, fix under the timebox, `verify.sh`. How sims work: [labs/exam-sim/README.md](../labs/exam-sim/README.md).

## CKA order

Weights are in [curriculum.md](curriculum.md). Suggested calendar (about eight weeks) is in the [repo README](../README.md). The sequence below is the content order; Troubleshooting is last because it reuses the earlier domains, and it is the heaviest weight (30%).

| Step | Domain | Notes | Tasks | After the tasks |
|------|--------|-------|-------|-----------------|
| 1 | Cluster architecture (25%) | [notes](../cka/01-cluster-architecture/notes.md) | [tasks](../cka/01-cluster-architecture/tasks/README.md) | [exam-sim 06 RBAC](../labs/exam-sim/06-rbac-fix/) |
| 2 | Workloads & scheduling (15%) | [notes](../cka/02-workloads-scheduling/notes.md) | [tasks](../cka/02-workloads-scheduling/tasks/README.md) | [exam-sim 02 rollout](../labs/exam-sim/02-workloads-rollout/) |
| 3 | Services & networking (20%) | [notes](../cka/03-services-networking/notes.md) | [tasks](../cka/03-services-networking/tasks/README.md) | [exam-sim 03 networking](../labs/exam-sim/03-networking-endpoints/), [07 NetworkPolicy](../labs/exam-sim/07-networkpolicy/) |
| 4 | Storage (10%) | [notes](../cka/04-storage/notes.md) | [tasks](../cka/04-storage/tasks/README.md) | [exam-sim 04 PVC](../labs/exam-sim/04-storage-pvc/) |
| 5 | Troubleshooting (30%) | [notes](../cka/05-troubleshooting/notes.md) | [tasks](../cka/05-troubleshooting/tasks/README.md) | [exam-sim 01 crashloop](../labs/exam-sim/01-troubleshoot-crashloop/) |
| 6 | Mixed, timed | — | — | [exam-sim 05](../labs/exam-sim/05-mixed-broken-stack/), [cka-mixed-drill](../labs/cka-mixed-drill/) |

Exam-day habits (timeboxing, allowed docs): [resources/exam-tips.md](../resources/exam-tips.md).

### Storage, as the pattern

Your read of storage is the loop for every domain:

1. [cka/04-storage/notes.md](../cka/04-storage/notes.md) — PV/PVC, access modes, reclaim, StorageClass. kind needs the local-path provisioner from the bootstrap script; that is called out in the notes and in [local-clusters.md](../resources/local-clusters.md).
2. [cka/04-storage/tasks/README.md](../cka/04-storage/tasks/README.md) — do `01` through `04` on the cluster.
3. [cka/04-storage/solutions/](../cka/04-storage/solutions/) — only after each attempt.
4. [labs/exam-sim/04-storage-pvc/](../labs/exam-sim/04-storage-pvc/) — timed pass with `verify.sh`.

## After CKA

Same loop under [cks/](../cks/), with tool links in [resources/cks-tools.md](../resources/cks-tools.md) and [sources.md](sources.md). CKA is the prerequisite to schedule CKS; confirm the current rule on the CNCF exam page.
