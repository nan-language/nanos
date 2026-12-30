# 0210. Forks under the branch of their preview

Status: accepted

## Context

A preview runs a fork of each instance its plan activates, to find the traps and refusals the apply would meet. The runner knows the specifications and grants of the running system; those the plan writes exist on the preview's branch alone. A fork built from the running ones ran what the plan replaces: a new instance could not run at all, and a wire or a grant the plan adds was missing or wrong only at the apply. The state an activation finds differs with it: a start finds the latest checkpoint, or nothing in a volatile instance, where an update, an Env rebuild and a message find the state the instance has.

## Decision

- **Rewiring.** `link` sends the runner, with each fork it orders, what the branch makes of the specifications and grants that differ from the plan's base. The runner lays them over its own to build the fork's world, an instance the running system has none of included.
- **Checks.** The world is built by the code that builds an instance's, substitutes taking the place of its Views, ports and gates, so what refuses a start refuses the fork with the same code. A preview fails on the codes of wiring, which no retry cures, and shows any other as a fault. An instance that is not forked has its world built all the same.
- **State.** An order names what the fork stands for: a start, a restart, an update, an Env rebuild, a named checkpoint, the next message, or a copy an earlier fork left. The runner takes the state from the running instance at quiescence, from its hibernation image or from its checkpoints, as that activation would.

## Consequences

- A preview shows a missing source, target or protocol before the plan commits.
- `link` reads the branch's specifications and grants for each activation it previews.
