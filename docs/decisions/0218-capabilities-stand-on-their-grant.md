# 0218. Capabilities stand on their grant

Status: accepted

## Context

Chapter 09 has a revocation take effect before the commit removing the grant is acknowledged. Until now the core dropped the grant from its live table, then asked each instance's driver to revoke what it had minted, without waiting: a driver can wait on the store, which waits on the core. A capability therefore served calls after the acknowledgement. A grant rewritten under its number changed nothing for a running instance, which kept what the former grant gave, and the clocks and random sources of a component's fields could not be revoked at all, their minters covering every grant of the instance.

## Decision

- **A standing per live grant.** The runner's directory holds, beside each live grant, a shared flag that says whether it stands. Every `Port`, `Control`, `Device` and `WallClock` minted from a grant reads the flag before each call and answers as revoked once it has fallen. The directory lowers the flag when it takes the grant away, so nothing minted from it serves a call after the commit is acknowledged; the drivers' revocation then frees the entries.
- **A replaced grant is another grant.** A write that changes a live grant's record lowers the former one's flag, and its holder's Env is rebuilt from the new one.
- **A minter per grant.** The clocks and random sources of an Env have one minter per grant, so that revoking one leaves the others.

Alternatives rejected:

- **Revokers held by the directory:** NaN's revokers are linear and belong to the driver whose domain minted them.
- **Waiting for the drivers:** a driver waiting on the store would block the commit it waits for.

## Consequences

- A capability of a removed or replaced grant is refused at once. This supersedes the consequence of [ADR 0123](0123-live-grants-follow-the-records.md) that it stays usable until its driver takes the revocation, but for the clocks and random sources of `sys`, whose tables belong to the driver: those go stale when it takes it.
