# 0205. Budgets counted where consumption is ordered

Status: accepted

## Context

Chapter 09 bounds what a grant's capabilities consume by a budget: bytes written per day through a `Tree` grant, memory limits of the specs created under an `Instance` grant. `link` checks authority from its own reading of the tree, before the step commits, for one plan at a time; instances write and spawn through their own capabilities without it; and a count kept only in memory starts again at a restart, giving a day's budget again.

## Decision

- **`store` counts `Tree` budgets.** Commits already pass one at a time through its sequencer. It draws a commit's bytes from the budget of the grant it is made through, in the transaction that commits it, and keeps the day's counts in an unversioned record of `/state`, written in the same log flush. A preview's branch is checked against what is left and drawn apart, so that previews cost nothing and the steps of one plan add up.
- **The runner counts `Instance` budgets.** It holds every spec and job that runs, whoever ordered it. A plan claims the limits its specs need just before their commit and drops the claims when the commit fails; a creation that a `system` instance orders is never refused, as its spec is already committed.
- **An action uses one grant**, the one asking least: no approval before one, then no budget before one, then the lowest number. A grant with caveats thus never binds a principal that holds a plain one covering the same action.
- **`store` keeps the highest grant number.** Numbers are allocated in commit order and never reused, which the grants left in the tree cannot tell once the last is revoked.

## Consequences

- A commit through a budgeted grant writes one small record more; others cost nothing.
- Bytes are those of values as written, not those the volume takes.
- What several plans claim at once cannot exceed a budget, whichever previews passed.
