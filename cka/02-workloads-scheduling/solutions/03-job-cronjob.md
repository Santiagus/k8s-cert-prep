# Solution 03 — Job and CronJob

```bash
kubectl create ns batch-lab

kubectl create job pi --image=busybox:1.36 -n batch-lab -- echo done
kubectl wait --for=condition=complete job/pi --timeout=60s -n batch-lab

kubectl create cronjob tick --image=busybox:1.36 \
  --schedule="*/5 * * * *" -n batch-lab -- /bin/sh -c 'date; echo tick'

kubectl get job pi -n batch-lab
kubectl get cronjob tick -o wide -n batch-lab
```

**Failure modes:** Cron schedule quoting; Job image needing a real command (`--` separator).
