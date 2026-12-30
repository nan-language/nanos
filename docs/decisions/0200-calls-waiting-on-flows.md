# 0200. Calls waiting on flows

Status: accepted

## Context

A port a grant mints has at most 64 calls outstanding, and the next one waits until one of them ends. A read of a connection ends only once its peer sends something, and an accept once someone connects, so an instance waiting for bytes on 64 connections could write to none of them: with all its connections open, the link answered nobody.

## Decision

- **A credit for every flow.** The port of a network gate has as many calls as a read and a write waiting on each flow an account may hold, and 64 more, so that no call on a flow waits for those on the others.
- **Short answers.** A read gives at most 64 KiB, the most a write takes, since what its caller has yet to take stays in the memory of `net`.

Alternatives rejected:

- **Leaving the calls that wait for the outside out of the credit**: the runner would have to tell them from the others, and nothing would bound them.
- **One call waiting for all the flows of an instance**: every instance would have to hand what it brings to the readers of its flows, and `sys::Net` reads each connection by itself.

## Consequences

- `net` may hold some 2,000 waiting requests for one gate, each of a few hundred bytes.
