# 0211. Env rebuilds

Status: accepted

## Context

Chapter 06's reconciliation table maps each change of a running instance's specification to its effect: a restart for its principal, component, placement or reserved budget, an Env rebuild for its wiring, its grants or its configuration record, the next start for its memory limit and laziness, the next quiescence for its share and other fields. `supervisor` reconciles `/sys/instances` with starts, stops and creations. NaN changes an account's share while its tasks run. An Env is built with the domain that holds it, whose allocations, ports and tasks end with it.

## Decision

- **Order.** `Control.specify` gives the runner an instance's specification. Each reconciling pass of `supervisor` gives it every specification, creating the instance only when the runner holds none, then starts or stops it; for a changed configuration record it orders a rebuild. The runner orders one itself for a grant live again after a revocation.
- **Rebuild.** The instance's domain stops as for a live update, handing its state at quiescence and the messages it sent itself for later, and a new domain resumes from them with the reason `Rewired`. The driver keeps the incarnation, the intake and the postponed requests, and shows `running` throughout. A domain that lingers past the grace of a stop is abandoned once its state is handed. An order to stop or restart that arrives meanwhile takes the rebuild's place, a rebuild ordered during an update waits for its end, and one that comes during a probation ends it as a restart does, since its recording replays on the Env the update began with.
- **Exceptions.** An instance holding a device restarts: its state describes rings and buffers that settle with its domain. So do the base instances whose keyed tasks do work their state does not describe, all but `clock`, `keys`, `net` and `policy`.
- **Share.** A changed share of a running incarnation ends its CPU reservation, admits the new share's, and has its watch reshare its account at the next quiescence. The runner keeps every other field for where it reads it next: its memory limit, durability and handler limits at the next start, its restart policy at the next abandonment.
- **Previews.** An activation shows as `Rebuild` or `Restart` by the same rule, a function of the moniker and the devices its grants name.

## Consequences

- A component takes a changed configuration in its `resume`, not in its `start` alone.
- `policy` keeps in its state what its keyed tasks do for requests and writes, which its `resume` starts again.
- A running instance whose new share's reservation fits on no CPU runs without one until its next start, which fails with `budget.over-reservation`.
- The runner receives each instance's specification at every pass, and compares it with the one it holds.
