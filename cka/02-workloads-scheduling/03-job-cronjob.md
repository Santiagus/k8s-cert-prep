# Task 03 — Job and CronJob

## Objective

Run a one-shot Job and a scheduled CronJob.

## Time

5 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `batch-lab`.
2. Job `pi` that runs a short command (e.g. `busybox:1.36` with `echo done`) and completes successfully (`completions=1`).
3. CronJob `tick` that runs every 5 minutes with image `busybox:1.36` and command that prints the date; suspend is **false**.
4. Confirm Job pods succeeded; CronJob exists with the correct schedule.

## Procedure

Candidate shell. Same on the exam. `kubectl create job -h` and `kubectl create cronjob -h` (`--schedule`).

```bash
kubectl create ns batch-lab
kubectl create job pi --image=busybox:1.36 -n batch-lab -- echo done
kubectl create cronjob tick --image=busybox:1.36 --schedule="*/5 * * * *" -n batch-lab -- date
```

## Verify

```bash
kubectl get job pi -n batch-lab
kubectl get cronjob tick -o wide -n batch-lab
```
