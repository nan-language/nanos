# 0174. Approvals

Status: accepted

## Context

Chapter 19 has `policy` record a plan's ask as an approval at `/sys/approvals/a<n>` when an apply or a `call` meets `Ask`, reusing a pending or allowed approval of the same plan hash, take decisions signed by human and owner principals or taken at a dedicated console, expire approvals, bound each family's asks, and keep its counters in its checkpoint. `link` holds `decide`, `ask`, `approve` and `withdraw`, keeps the plans, and answers `apply` with `pending` while its approval is; a `call` fails with `policy.approval-required`. `policy` has no port to `link`, and its handlers never wait while a store commit or a signature check is under way.

## Decision

- **Records.** `policy` keeps the approvals pending or allowed in its state, numbered after the highest `/sys/approvals` holds when it starts, and writes each record they change through its View of `/sys/approvals`. One keyed task commits the records changed since the last write in one commit, then emits their events and audit entries; the replies of the requests that changed them wait for that commit.
- **Asks.** `ask` decides the subjects again, so the requirements are `policy`'s own, and gives the approval with whether it allows the apply: an allow covering one apply is consumed, or held while the plan is scheduled, its expiry then waiting for the scheduled apply.
- **Decisions.** `approve` takes a decision with its channel: the console, an independent session, or a shared one. A decision counts for each asking rule whose approvers match its principal and whose channel accepts it; an allow completes the approval once every rule has its quorum, and covers applies for the least pending time of its rules, or for the time of `HashFor`. A signed decision's signature is checked through `keys` before it counts.
- **Channels at the link.** In `dev` mode a session on serial decides as the console; elsewhere a session decides independently when its connection carries only owner and human sessions.
- **Expiry.** Each pending or allowed approval arms a timer at its end; every handler first expires the approvals whose time passed.
- **Following approvals.** `link` subscribes to `/sys/approvals`. An apply meeting `Ask` writes its plan's record at `/sys/plans` and ends its task with the plan awaiting the approval, its request staying pending; when the subscription tells of a change, a keyed task reads the approvals the kept plans await, and an allow starts the waiting apply again, which `ask` then lets through, or makes a `call`'s plan previewed again for an `apply`. A deny, an expiry, a lapse and a withdrawal end the plan with their codes and delete its record.
- **Approvers' view.** `get` of an approval prints it as chapter 19's example does, its plan and read-set hashes among its header's hashes, so `--fields hash` gives what a decision signs.

Alternatives rejected:

- **`policy` telling `link` of each decision:** it would need a port to `link`, whose plans depend on `policy`.
- **An apply's task polling its approval:** a pending approval would cost a wake-up per poll instead of a timer.

## Consequences

- A pending approval does not lapse when its plan's read set changes; its apply, resumed once allowed, fails with `plan.stale`.
- The transcripts sign as principals do through the `client` host program.
