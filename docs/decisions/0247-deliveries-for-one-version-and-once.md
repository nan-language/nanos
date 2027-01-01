# 0247. Deliveries for one version, and once

Status: accepted

## Context

Chapter 14 keeps a plan's irreversible messages in `/sys/outbox` until the health window of their span ends, and sends them again when `link` crashed before their outcome was recorded. Meanwhile an update or a revert can give their target another bundle, and the first sending may have been handled although its outcome was lost. `link` sent each entry as a plain call: a message could reach a version of its target that the preview never ran, and a second sending was carried out twice. A message that an instance sent itself was kept by the instance's driver alone, so a restart of the instance or a crash of `link` lost it.

## Decision

- **A delivery carries a ticket**: the bundle that must handle it, and a key that is the same at each sending.
- **The driver of the target judges the ticket** when the instance would take the call. A delivery for another bundle than the one that runs fails with `port.server-stopped`. One whose key is among the last 64 that the instance handled ends as delivered without reaching it. The driver holds the keys, so they outlive the restarts of the instance.
- **A delivery is complete when its handler returns**, that of a one-way message included, so a handler that traps fails it.
- **An entry holds what a second sending needs**: the message, its delay, and the grants its issuer sends it under, which are judged again before each sending. The runner then needs no memory of the message.
- **A restarted `link` waits up to 30 s for the runner to know a target that the tree specifies**, since `supervisor` starts installed programs after `link`.

Alternatives rejected:

- **Tickets through ports**: every port would carry what only the deliveries of plans need.
- **Keys in the store**: a commit for each delivery would narrow, without closing it, the time in which a power cut hides that a message was handled.
- **An apply that waits for the delay of a message sent with `Cx.after`**: an hour's timer would hold the plan for an hour. The delivery completes once the runner holds the message.

## Consequences

- Across a reboot a delivery whose outcome was not recorded happens at least once: the keys are gone with the machine's memory.
- A target that handles more than 64 deliveries while `link` restarts may handle the oldest again.
- `store`'s `erase` borrows a View that ends with its apply. Sent again, it fails with `port.malformed` unless its key tells that it was handled.
