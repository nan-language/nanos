# 0268. Number of grants bounded by validity

Status: accepted

## Context

The core holds every live grant: an instance's Env, a child's rights and each revocation are judged without asking the store. It holds them in the core pool, and a draw the core pool refuses halts the machine. Nothing bounded their number. An agent delegates to as many children as it likes without approval, each with at least two grants, and a program holding `Instances` confers grants on the instances it specifies.

## Decision

Chapter 09's rules of validity, which every grant a plan, a delegation or an instance writes passes, take a last one: the tree holds fewer than 4,096 grants, and the last 1,024 are for the children of a `Machine` grant. As many grants take about 2 MiB of the core pool, which has 7 MiB on the sandbox's machine of 512 MiB.

Alternatives rejected:

- **A limit per principal:** it must count those of its children, of its instances and of theirs, and the sum over principals stays unbounded.
- **A budget for the grants outside the core pool:** a commit whose grants it refuses would be in the store without being in force.
- **Refusing while the core's memory is short, as creations of instances are:** the grants would take the memory the instances need before any is refused.
- **A refusal by the store:** it would have to read the grants of each commit, and its failure names no rule of chapter 09.

## Consequences

- A principal that exhausts its share keeps the others from delegating until grants are revoked or expire, but not the owner, whose grants come from a `Machine` grant.
- The grants the core and `devices` write for base instances and drivers pass no rule and are not refused, but they count.
