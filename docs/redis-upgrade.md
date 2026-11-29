# Redis 7.4 to 8.12: an upgrade that cannot be rolled back

Dependabot proposed `redis:8.0-alpine`. That tag had not been rebuilt since April 2026, while `8.12-alpine` was rebuilt on
2026-11-24, so the chart moved to 8.12 by hand instead (and the Dependabot PR was closed). Run on 2026-11-29 on the GitOps kind
cluster, through Argo CD, on the same PersistentVolume, with the append-only file on (as the chart runs it).

Honest about method: unlike the chaos experiments, the expectations here were written down in the working notes just before each
run, not committed first. One comparison was invalid and is described below.

## Results

The data was compared by value, not as RDB bytes: `orders:next_id`, `orders:fulfilled`, `LLEN orders:pending` (after the
fulfilment worker had drained it), `orders:revenue`, the `orders:by_product` hash and `DBSIZE`.

| Step | Expected | Measured |
|---|---|---|
| Upgrade 7.4.12 -> 8.12.0 through Argo CD, 60 orders written first | Data kept | **Identical** values; Redis Ready 14 s after the Git push |
| Smoke tests on 8.12 | Pass | **39 of 39** |
| `make redis-restore-drill` on 8.12 (it now restores with the image the StatefulSet runs, not a pinned 7.4) | Identical data | **Identical**, 36.8 s and 21.7 s from deleting the volume to verified |
| Roll back to 7.4 on the same volume | Probably fails: newer Redis writes a newer RDB format | **Fails.** Crash loop: `Can't handle RDB format version 17`. Product browsing kept answering 200 (readiness does not depend on Redis, see the postmortem); orders returned 503 |
| Revert Git to 8.12 again | Argo CD puts 8.12 back | **Not by itself.** The StatefulSet spec said 8.12, but 60 s later the pod still ran 7.4: a StatefulSet does not replace a pod that never became Ready on the bad revision ("forced rollback" in the Kubernetes docs) |
| Delete the stuck pod | 8.12 starts on the same data | 8.12 Ready 3 s later; data **identical** to the snapshot taken just before the rollback; 105 s for the whole episode |

**A comparison I got wrong first.** My first "after" snapshot was taken before the smoke tests and the two restore drills, which
place orders of their own, so comparing it with the state after the rollback showed differences that were not data loss. The
rollback was repeated with a snapshot taken right before it; that is the result in the table.

## What this means for operating it

- **The upgrade is one-way.** Going back to 7.4 needs a backup taken *before* the upgrade (`redis-cli --rdb`, as the restore drill
  does), restored into a 7.4 pod. That path was not tested here.
- **A broken StatefulSet rollout needs a hand.** Reverting the commit is not enough; delete the pod that is stuck on the bad revision.
- **Not covered:** a real Redis HA setup (replica, Sentinel), data bigger than a few keys, Redis 8 features or licence questions
  (Redis 8 is available under AGPLv3 among others; this lab only runs the official image).
