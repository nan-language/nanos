# 0178. Jobs at freeze, weighed proposals and sensitive renders

Status: accepted

## Context

Chapter 19's `freeze agents` cancels the jobs of agents' families with reason `freeze`. Jobs have no specification in `/sys/instances`, only the runner knows the principal a job acts for, and only `supervisor` holds a `Control` grant over every moniker.

A proposal's facts also name each ask of the last 30 days the candidate decides otherwise, and its rules matching no recorded subject or overridden by a stronger one. `policy` keeps only the approvals pending; `/sys/approvals` keeps every record.

The rule of two's sensitive-data leg also holds when a sensitive node's content was rendered to a session of the plan's principal or of an ancestor in the last 24 h. `link` renders; the patterns of `Policy.sensitive` are in `/sys/policy`.

## Decision

- **Jobs at freeze.** `Control`'s action `Freeze` cancels a running job with reason `freeze` when the principal it acts for is of an agent's family, and fails `Invalid` for another instance. `supervisor`'s operation `freeze_jobs`, which only `console` holds, orders it on each instance of `/live/instances` and gives how many it cancelled. `console` runs it after the commit of `freeze agents` and `freeze all`; a freeze's result names the jobs it cancelled.
- **Weighed proposals.** `propose` writes its approval once a keyed task has scanned `/sys/approvals` for the approvals of kind `plan` created in the last 30 days. After the rules the candidate adds, removes and changes, its facts are `decides a<n> as <decision>` for each such approval the candidate decides otherwise than `Ask`, `rule <name> matches no recorded subject` for each candidate rule matching none of their subjects, and `rule <name> overridden by rule <other>` for one deciding none of those it matches.
- **Sensitive renders.** A record showing a node's content names the node. When `link` delivers a block, a shown secret record or a node a pattern of `Policy.sensitive` matches notes the time for the session's principal. `link` holds the patterns, reading them at its start and when `/sys/policy` changes. A plan's sensitive-data leg holds when its principal or an ancestor was shown such a node in the last 24 h, or its read set holds one.

Alternatives rejected:

- **`console` cancelling jobs:** it holds no `Control` grant and cannot tell whom a job acts for.
- **`policy` keeping the subjects of 30 days of asks in its checkpoint:** the checkpoint would grow with every ask that `/sys/approvals` already holds.
- **Reading `/sys/policy` at each render:** one more store read per response.

## Consequences

- A job a plan starts while a freeze runs, after `supervisor` listed `/live/instances`, escapes it.
- A proposal answers only after its scan of `/sys/approvals`.
- A render between a change of `Policy.sensitive` and the link's reading of it is weighed by the patterns it held.
