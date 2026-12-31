# 0235. The call's own deadline in its handler's header

Status: accepted

## Context

ADR 0105 has a call run under the earliest deadline among it and the calls queued behind it, and gave its handler a header holding that deadline. `net` reads the header to know when its caller stops waiting: a long read without a deadline, dispatched while a call with one waited, ended with `net.timeout` at the other call's deadline.

## Decision

- **Two deadlines.** The handler's header holds its message's own deadline. The earliest of the intake only paces the step that serves the call, where the scheduler reads it.

Alternative rejected:

- **Both deadlines in the header:** the inherited one means nothing to a program, and the header has no room for it.

## Consequences

- The tasks a handler spawns and the messages it sends carry the call's own deadline.
- ADR 0105 stays in force but for the header of a dispatch.
