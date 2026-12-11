# AGENTS.md

Operating rules for AI coding agents in this repository.
This file is loaded into every agent session — keep it short. Put topic detail in skills under `.agents/skills/`.

## Project

Personal **CKA + CKS** certification prep: original notes, practice tasks (procedure in the same file), multi-topic labs, and curated links — not a product monorepo.

Layout overview and authoring rules for humans: [`.agents/README.md`](.agents/README.md).

## Context loading (mandatory)

Load, in order:

1. this file;
2. discover skills with `grep -H '^description:' .agents/skills/*/SKILL.md` and load **only** skills whose description matches the task;
3. read **only** the cert domain folder(s) / files needed for the task (e.g. one `cka/0N-*/` topic, or one lab under `labs/`).

Do **not** read all of `cka/`, `cks/`, `docs/`, or every domain README. Prefer `ls` / targeted reads over tree-wide dumps. Consult [`docs/curriculum.md`](docs/curriculum.md) only when mapping domains or weights; consult [`docs/sources.md`](docs/sources.md) only when adding or checking links.

## Scope discipline

- One domain or one task at a time unless the user asks for more.
- Prefer small, reviewable PRs. Do not invent parallel study tracks or reorganize the tree without being asked.
- Decide routine formatting autonomously. Stop and ask when a change would move folders, rename domains, or alter curriculum mappings.

## Study-domain protocol

When adding or editing prep content:

1. Identify the cert (`cka` / `cks`) and the topic folder from [`docs/curriculum.md`](docs/curriculum.md).
2. Load matching skills (`repository`, `cka` or `cks`, `notes-and-tasks`, and `labs` / `kubectl-exam` when relevant).
3. Edit only that topic (or one lab / shared resource). Put the exam procedure in the task file. Timed lab prompts under `labs/exam-sim/` stay spoiler-free; their worked fixes stay in that lab’s `SOLUTION.md`.
4. Link kubernetes.io (or other official docs) instead of pasting long quoted material.

## Public-repo security

Never commit secrets, kubeconfigs, tokens, `.env` files, or personal cluster details.

Do not dump paid exam content, killer.sh scenarios, or other material that violates vendor ToS. Prefer **original** notes and **official** doc links (`docs/sources.md`).

## Path-agnostic and portable

Never use machine-specific absolute paths in docs, links, or scripts. Use paths relative to the repository root.

## Exam procedure

Solve CKA and CKS tasks the way the exam terminal does. Load the `kubectl-exam` skill before writing those steps.

The candidate shell has `kubectl`. Work on a node's filesystem (etcd snapshot, static Pod manifests, PKI) only after `ssh` to the host named in the question, then run the command there. The graded file is that path on the node.

kind is only the local cluster. When a kind node cannot run the exam command, say so in one line and still give the exam command. Do not replace it with `docker exec`, `crictl`, or `kubectl exec` into a static Pod.

## Namespace flag

Put `-n` or `--namespace` at the end of every command that takes a namespace (`kubectl`, `helm`, and any other CLI with that flag). When the line contains `--`, put the flag immediately before it so the command after `--` does not receive it.

```bash
kubectl get pods -n helm-lab
helm status web -n helm-lab
kubectl exec nginx -n app -- printenv
```

## Validation and commits

Before proposing a commit: inspect the diff for secrets, absolute paths, and spoilers in timed lab READMEs. Prefer Conventional Commits with a short scope, e.g. `docs(cka): expand etcd backup notes`, `feat(labs): add networkpolicy drill`. Keep commits atomic and PRs small.
