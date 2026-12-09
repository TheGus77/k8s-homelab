# 01-basics — Kubernetes fundamentals

| Folder | What it shows |
|---|---|
| [`01-pod/`](01-pod/) | A bare Pod, and why Pods are not created by hand |
| [`02-deployment/`](02-deployment/) | Deployment → ReplicaSet → Pods: scaling, rolling update, rollback |

## What I verified on the cluster

- **Container restart vs Pod recreation.** Killing nginx inside a bare Pod: the kubelet
  restarts the container in place (same Pod name, same IP, `RESTARTS` goes to 1),
  because of the default `restartPolicy: Always`. Deleting the bare Pod: it is gone for
  good, no controller brings it back.
- **Self-healing.** Deleting a Pod owned by a Deployment: the ReplicaSet immediately
  creates a *new* Pod (new name, new IP, same `pod-template-hash`).
- **Scaling** (`replicas: 1 → 3` in Git, then `kubectl apply`) grows the existing
  ReplicaSet. Changing the image creates a new ReplicaSet, because the hash is computed
  from the Pod template only.
- **Rolling update** with `maxSurge: 1`, `maxUnavailable: 0`: never more than 4 Pods,
  old ReplicaSet scaled to 0 but kept for rollback.
- **Rollback drift.** `kubectl rollout undo` fixes the cluster but not the repo: the next
  `kubectl apply` would silently re-deploy the bad version. `kubectl diff` exposes it;
  the GitOps fix is `git revert` + `apply`.

## How I debugged a CrashLoopBackOff

**Scenario.** A teammate ships a "small improvement" to the nginx Deployment. Shortly
after, the app stops responding.

**Symptoms.**

```
$ kubectl get rs,pods
replicaset.apps/nginx-59b667b7bf   0   0   0     # old version, scaled down to zero
replicaset.apps/nginx-66c8797978   3   3   0     # new version, zero Pods ready
pod/nginx-66c8797978-5prvs   0/1   CrashLoopBackOff   6 (4m3s ago)
pod/nginx-66c8797978-b48cz   0/1   CrashLoopBackOff   6 (4m8s ago)
pod/nginx-66c8797978-bnfcn   0/1   CrashLoopBackOff   6 (4m20s ago)
```

A new `pod-template-hash` means the Pod template changed. The Deployment even reported
the rollout as complete:

```
Progressing=True   NewReplicaSetAvailable
Available=False    MinimumReplicasUnavailable
```

**Investigation.**

1. `kubectl describe pod` → `Last State: Terminated`, **exit code 0**. The container
   is not failing: it finishes successfully, and `restartPolicy: Always` restarts it
   with an increasing back-off.
2. `kubectl logs --previous` (the logs of the *dead* instance) shows no error, but the
   PID changes halfway through:

   ```
   [notice] 1#1: nginx/1.27.5
   [notice] 7#7: start worker processes
   ```

   PID 1 forked a new master process (PID 7) and exited.
3. The Pod spec confirms it: the change added
   `command: ["nginx", "-g", "daemon on;"]`.

**Root cause.** With `daemon on` nginx behaves like a classic Unix daemon: it forks into
the background and the foreground process exits. In a container, PID 1 exiting *is* the
container exiting. (Same failure as running a forking daemon under systemd with
`Type=simple`.)

**Why the rolling update did not protect us.** `maxUnavailable: 0` keeps old Pods until
new ones are *Ready*. Without a readiness probe, "Ready" just means "the container is
running", and each new container ran for a few milliseconds before exiting. That was
enough for the Deployment to count it as available and scale the old ReplicaSet down.

**Fix.** Remove the `command` line entirely. The image already defaults to
`nginx -g 'daemon off;'`, and `command` overrides the image `ENTRYPOINT`, which also
skipped `/docker-entrypoint.sh`. After the fix the Deployment went back to the original
ReplicaSet (`59b667b7bf`): same template, same hash.

**What would have prevented it.**

- A **readiness probe** (and `minReadySeconds`): the rollout would have stalled on the
  first broken Pod while the old Pods kept serving traffic.
- **Review and CI** before `apply`: `kubectl diff` plus a deploy to a dev namespace.
- In an emergency, restore service first (`kubectl rollout undo`), then fix the repo
  (`git diff` / `git revert`) so that the cluster and Git agree again.
