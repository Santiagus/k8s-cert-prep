---
name: labs
description: When content belongs in labs/ vs a numbered task file in a domain folder; structure for timed multi-domain practice.
---

# Labs

Load this skill when creating or editing under `labs/`, or when deciding whether a drill is a topic task vs a lab.

## labs/ vs domain task files

| Put it in… | When |
|------------|------|
| `cka/<domain>/NN-name.md` or `cks/<domain>/NN-name.md` | Single domain, focused prompt, short |
| `labs/` | Spans **two or more** domains, timed exam-style, or needs a mini cluster scenario with success criteria |

Do not park single-topic practice under `labs/` just because it is hard.

## Lab structure

Prefer one directory per lab, e.g. `labs/<short-slug>/`:

- `README.md` — goal, timebox, domains touched, success criteria (no full spoilers)
- optional `setup/` or manifests needed to start
- `SOLUTION.md` for an exam sim — worked path, kept separate from the prompt. Use a `solution/` folder only when a lab has more than one solution file.

Keep labs self-contained and small. Link domain notes instead of re-teaching everything.

## Anti-patterns

- Giant “full mock exam” dumps that violate paid-content ToS.
- Labs that require copying kubeconfigs or cloud credentials into the repo.
- Overlapping the same drill as both a topic task and a lab without a clear difference.

## Verification

- Lab README states domains + timebox + success criteria.
- Solution material is clearly separated from the prompt.
- Related single-domain drills stay as numbered files in the domain folder.
