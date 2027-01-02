# 0255. Capabilities received in messages kept under the component's numbers

Status: accepted

## Context

A capability a message brings ends with the handler call in an isolated space, whose table the kernel empties of the call's arguments, and a component's state, which is encoded, cannot hold one. Chapter 6 gives each instance a table of them, of which nothing existed. A message is also handled again: a dead letter redelivered, a recorded input, the calls of a probation taken back. Its capabilities are then gone, and a stale one cannot cross into an isolated space. Chapter 6 tells a component by a message whether the checkpoint it asked for is durable, which no operation of the runner did.

## Decision

- **A handler keeps a capability it received explicitly, under a number the component chooses**, through an operation of `os` over the runner's capability. An instance keeps at most 64, across hibernations, Env rebuilds and live updates, until its incarnation ends.
- **Six kinds travel in messages**, those whose operations the kernel carries out for an isolated space: `Port`, `View`, `Instances`, `Egress`, `Listen` and `WallClock`. `sys::Clock` is not one: each space reads its own. Admission finds the kinds in the schemas of a bundle's protocols and refuses an operation that takes or gives another.
- **A message handled again carries, for each capability it had, a live one of the same kind that reaches nothing.** Its handler runs as it would with a revoked one, in every space. The records of messages hold the kinds.
- **A fork knows what its instance keeps and does not have it:** a step whose handler takes one is declared, not foreseen.
- **A keyed task of the component waits for the end of a checkpoint** and posts the message its handler gave for it.

Alternatives rejected:

- **Keeping each received capability, its number in the message:** a server given one with each request would have to drop each, or fill its table.
- **Numbers the runner gives:** the component would learn one only in the handler, and could not put a capability in place of another.
- **Refusing to handle such a message again:** one port among a message's arguments would end its redelivery, its recording and its replay.
- **The runner posting the message that tells of a checkpoint:** the message is the component's own, which the runner would have to encode for it.

## Consequences

- A component finds under a number it kept before a restart nothing, and asks again for what it needs.
- The runner holds one live capability of each kind reaching nothing, for all instances.
