# Task 03 — Falco rule sketch

## Objective

Write a minimal Falco rule that detects a shell spawned in a container.

## Time

8 min.

## Requirements

1. Author a local `falco-shell.yaml` (or `.rules`) fragment with rule / desc / condition / output / priority.
2. Condition should match common shell binaries (`bash`, `sh`) under a container (use Falco macros/fields from current docs — do not invent proprietary exam rules).
3. Optional: install Falco on kind ([Falco docs](https://falco.org/docs/)) and trigger with `kubectl exec … -- sh`.
4. Record in Gaps where alerts appear (stdout / stdout+k8s enrichment).

## Procedure

Copy a shell-in-container rule from [Falco rules](https://falco.org/docs/rules/). Keep `rule`, `desc`, `condition`, `output`, `priority`. Match `bash` and `sh` with the macros on that page. Do not invent field names.

Installing Falco is optional and local. The exam may already have Falco, or it may only grade the rule file the question names. Trigger, if it is installed: `kubectl exec <pod> -n <ns> -- sh`. Note where the alert prints.

## Verify

Rule YAML is valid per Falco docs; optional alert fires on exec.
