# 0250. Operations that end with their effect

Status: accepted

## Context

Chapter 13 has an imperative operation of `supervisor` commit the desired value and end when the instance's status reports `converged` or `failed` for that commit. `stop`, `restart` and `wake` were one-way messages: a caller learnt neither when they took effect nor that they failed. `stop` read the specification and wrote it back, which undid what another commit had changed in between, and did nothing for an instance without a specification. Nothing but a plan step could start a stopped instance again.

## Decision

- **Each operation is a request that a keyed task answers**, once the instance is where the operation brings it or has failed, with the code it failed with.
- **The runner tells when that is.** An order of `Control` waits until the instance is at rest, which is running, hibernated, stopped or failed, under the desired value of a given commit or a later one.
- **The task commits `stopped` and leaves the rest to the reconciling pass**, which follows the probations of the updates it meets. It expects the version of the specification it read, and reads it again when another commit came first.
- **The operation that starts an instance is `launch`**, since NaN reserves `start` for a component's own handler.

Alternatives rejected:

- **Reading `/live/instances` until its status tells the commit**: it costs wake-ups of `supervisor`, and a caller waits for the next reading.
- **A `redeliver` operation**: an operation has one class, whereas redelivering a message has the class of the message. The plan step of that name takes it.
- **A `freeze` operation writing `frozen`**: the console's emergency control writes it in the commit that removes the grants, so that a crash between the two leaves no half of a freeze.

## Consequences

- The apply of a plan that calls one of these operations lasts as long as its effect, and its reply tells a failure.
- The restart of `supervisor` ends the task that would answer, so it is answered first.
