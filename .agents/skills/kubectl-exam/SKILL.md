---
name: kubectl-exam
description: CKA/CKS exam-terminal procedure — ssh to the node, etcdctl on the control-plane host, imperative kubectl, namespace flag at the end, and what not to memorize. Use when solving or writing a cert task, not kind-only workarounds.
---

# kubectl exam habits

Load this skill when solving a CKA/CKS task in chat or when writing exam-oriented notes, tasks, solutions, or labs.

## Exam terminal

Show the procedure the exam terminal uses. Name which shell each command runs in.

- The candidate starts in a shell with `kubectl`. Switch context when the question names one.
- Finding a Pod by listing and filtering is fine: `kubectl get pods -A | grep <name>`.
- `kubectl exec` runs a command inside an application container. It is the wrong tool for a file the grader checks on a node.
- Node filesystem work is a second shell: `ssh` to the host the question names, then `sudo -i` when the task needs root. Static Pod manifests live in `/etc/kubernetes/manifests/`. PKI lives in `/etc/kubernetes/pki/`.
- etcd snapshot, on that control-plane host, using the path from the question:

```bash
ETCDCTL_API=3 etcdctl snapshot save /opt/etcd-backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

kind can host everyday `kubectl` drills. For a node-local exam command that the kind image cannot run, say that in one line and still give the exam command. Do not substitute `docker exec`, `crictl`, or `kubectl exec` into the etcd Pod.

## Namespace flag

Put `-n` or `--namespace` at the end of every command that takes a namespace. That includes `kubectl`, `helm`, and any other CLI with the same flag. Do this in chat and in repo files.

```bash
kubectl get pods -n helm-lab
helm status web -n helm-lab
```

When the line contains `--`, that separator ends the client flags and the rest is the program the client runs (a container command for `kubectl exec` or `kubectl run`). The namespace flag is the last client flag, immediately before `--`.

```bash
kubectl exec nginx -n app -- printenv
```

## Imperative-first

- Prefer `kubectl run`, `create`, `expose`, `set`, `scale`, `rollout`, `autoscale` when they produce the object faster than hand-written YAML.
- Drop to YAML when the resource cannot be expressed cleanly with imperatives (NetworkPolicy, complex Deployment, RBAC bindings, etc.).

## Dry-run YAML

- Generate then edit: `kubectl … --dry-run=client -o yaml > file.yaml`.
- Apply from file after a quick review: `kubectl apply -f file.yaml`.
- Keep example manifests in the task **Procedure** minimal — fields you would actually type under time pressure.

## Timeboxing

- Read the whole question; note namespace and name constraints first.
- Skip and flag stuck items; return if time remains (troubleshooting domains reward triage).
- Verify with `kubectl get/describe/logs` before moving on — partial credit comes from a working result.

## What not to memorize

- Full API schemas — use `kubectl explain <resource>[.<field>]` and docs.
- Long YAML boilerplate — generate with dry-run.
- Vendor-specific paid lab answer keys — practice the pattern, not the dump.
- Exact flag order trivia when `--help` is available in the exam environment.

## Anti-patterns

- Solving a node-local exam task with `docker exec`, `crictl`, or `kubectl exec` into a static Pod.
- Placing `-n` / `--namespace` before the verb, or anywhere except the end of the client flags.
- Teaching only hand-written YAML for objects that imperatives cover.
- Notes that require memorizing every field of common resources.
- Solutions that skip verification commands.

## Verification

- Exam-oriented notes mention dry-run / `kubectl explain` where relevant.
- Tasks state namespace and success check; solutions show a fast path, not a novel.
