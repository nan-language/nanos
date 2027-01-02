# 0257. Starts wait for the random source

Status: accepted

## Context

Chapter 03 has the link open no transport and `keys` generate no key before the kernel's random source has mixed 256 bits from the handoff record, RDSEED and the entropy devices. Nothing told whether the source had (ADR 0030): on a machine whose firmware gives no random bytes, `keys` could draw its first keys from a source that had mixed nothing, as could the runner the keys that vouch for the work of isolated spaces (ADR 0197), drawn at the kernel's start. NaN now gives a kernel RDSEED and lets it overwrite a loader module.

## Decision

- **What seeds the source.** It counts the bytes it mixes, of the three sources alone, and is seeded from 32 on.
- **A start waits, not a draw.** The runner starts an instance whose specification names a `Random` grant, or one held in an isolated space, once the source is seeded. `devices`, `fat`, `supervisor` and the drivers name none, so the drivers of entropy devices start on a machine that depends on them.
- **Keys drawn per instance.** The keys vouching for the work of an instance in an isolated space are drawn when it first starts in one and last as long as it does, since its ports, kept across its incarnations, carry them. An instance that moves to the other kind of space has its ports, Views and gates minted anew.
- **The handoff record cleared.** The kernel overwrites the whole module once it has read it and mixed its entropy.

Alternatives rejected:

- **The supervisor waiting before it starts `keys`:** the instances others create, and those in isolated spaces, would still draw too early.
- **A draw that waits or fails:** `sys::RandomService.fill` can do neither.
- **Waking the starts that wait:** an `hw::Signal` has one waiter; looking again every 20 ms costs nothing once the source is seeded.

## Consequences

- This supersedes ADR 0030 where nothing tells whether the source is seeded and where the handoff record's entropy stays in memory, and ADR 0197 where the keys are drawn at the kernel's start.
- Where none of the three sources gives anything, the base does not start and the kernel halts with `fault.base-not-running`.
