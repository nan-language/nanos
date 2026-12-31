# 0231. Commits pinned for plans by the link

Status: accepted

## Context

A revert goes back to the retained recorded commit before the one it reverts. Nothing held the commits a plan needs. Under a strict retention or for want of space, taking a provisional span back failed with `store.thinned`, or, the commits before the span being thinned into it, would have undone their changes too; a plan waiting for its approval lost the base its reads are compared with.

## Decision

`link` pins, with the reason `Plan`, the base of each plan that waits for an approval or its time and, while a health or confirmation window may take a span back, the span's commit. The store holds with such a commit the recorded one before it. `link` computes the commits to hold from the states of its plans and compares them with `/history/pins`, at its start and whenever they change, so that nothing stays pinned after a restart or an interrupted pass. These pins reach the volume with the next index flush: a crash before it loses them with the state of `link`, which pins again.

Alternatives rejected:

- **`policy` pinning for its approvals**: it does not know a plan's base.
- **A pin and an unpin at each change of state**: a restart between the two leaves a pin for good.
- **Keeping commits as young as the oldest running plan**: thinning for want of space would still take them.

## Consequences

- One reason stands for all pins of plans, those of approvals included.
- A plan scheduled far ahead holds the space of its base until then.
