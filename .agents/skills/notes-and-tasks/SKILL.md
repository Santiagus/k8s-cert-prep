---
name: notes-and-tasks
description: Format for a domain README (task index plus a NOTES section) and numbered task files — the task file is the guide (objective, procedure, verify); short notes; link kubernetes.io.
---

# Notes and tasks

Load this skill when writing or restructuring study content under any topic folder.

## README NOTES

The domain `README.md` lists the tasks, then a `## NOTES` section. Do not add a `notes.md`.

- Short original bullets: concepts, commands, gotchas — not a textbook reprint.
- Link primary docs ([kubernetes.io](https://kubernetes.io/docs/home/), API / kubectl reference) instead of long quotes.
- The skill checklist lives in NOTES. Each item links the task file that practices it.
- Capture gaps after attempting tasks (what you missed), under **Gaps** in that same NOTES section. The procedure stays in the task file.

## Task files

Numbered markdown files sit in the domain folder (`01-etcd-backup.md`). Do not add a `tasks/` or `solutions/` subdirectory.

The file is the guide you follow.

Sections, in order:

1. **Objective** — what must be true when you finish.
2. **Time** — exam-pace target.
3. **Starting state** — cluster and any setup command.
4. **Requirements** — names, namespaces, and the outcome.
5. **Procedure** — exam-terminal commands and the manifests you would type (`kubectl-exam`). For node-local work, show `ssh` to the named host, then the command on that host. Mention kind only when this cluster cannot run that command, in one line, and still give the exam command.
6. **Verify** — commands that show the outcome.

Call out a common failure in the procedure when it changes what you type. Do not paste paid exam answers.

Timed exam sims under `labs/exam-sim/` stay different: the lab README is the prompt, and the worked fix stays in that lab’s `SOLUTION.md` until the timer ends.

## Shared habits

- Relative links only.
- Prefer imperative kubectl in the procedure when that matches exam style (see `kubectl-exam`).
- Put `-n` / `--namespace` at the end of `kubectl`, `helm`, and any other command that takes a namespace (see `kubectl-exam`).
- Update `docs/sources.md` when a new durable official/public link is worth keeping.

## Verification

- A task file can be followed start to finish without another document.
- Notes stay skimmable; heavy detail lives in linked official docs.
- New files sit in the domain folder beside the other numbered tasks, and the README checklist links them.
- Domain topic folders have no `tasks/` or `solutions/` directory.
