# 0222. Plans that wait are kept and watched

Status: accepted

## Context

A plan may wait a day for its approval, or longer for its time. `link` held such a plan in its memory alone: a restart lost it, though its record, its schedule and its approval stayed in the tree. What the preview had read could change meanwhile, which only the apply found out, after a person had approved. The grants the preview had used were not looked at again, so a plan could apply what its principal had lost the right to do. A plan also ended with the session that asked for it, half applied.

## Decision

- **A waiting plan is kept whole.** `link` writes what it holds of the plan to `/state/link/plans` as the plan starts to wait, and takes it back from there when it starts. The record at `/sys/plans` tells people what waits; it lacks what applying needs, which the preview alone finds.
- **The grants are compared, not judged again.** The preview keeps the grants its steps used, as they were. Before each commit each must still be live, be held by the same principal and cover what it covered.
- **The link follows what the plan read.** Two subscriptions for each branch with waiting plans, over `/sys` and `/data`, tell it of changes; a plan one of them touches is checked and ends with `plan.stale` at once, so nobody approves what cannot apply.
- **A plan outlives its session.** Once the session is closed, the plan goes on under its principal on an account of its own.
- **The store and the journal remember how a plan ended.** Each span commit carries the request key, and each end emits an event. An `apply` sent again after `link` forgot the plan is answered from them.

Alternatives rejected:

- **Judging each step again at the apply:** what a step may do depends on what its forked run did, which only another preview would tell, and that preview is not the one approved.
- **A subscription for each plan:** an instance has 128, and waiting plans mostly read the same few dirs.
- **A record of each ended plan:** one more commit per plan for the rare client whose answer was lost.

## Consequences

- A plan writing a secret is not kept, since `/state/link/plans` would hold the secret in the clear: a restart interrupts it.
- A grant rewritten to say the same leaves its plans valid; one narrowed below what the preview used ends them, even where the plan needed less.
