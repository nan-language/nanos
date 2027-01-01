# 0249. Checkpoints of what a restart goes on from

Status: accepted

## Context

The state of `net` holds its flows with up to 32 MiB of buffers, since an Env rebuild and a live update carry them, while a restart resets every flow. A checkpoint holds the whole state (0036): while frames move, `net` wrote its buffers to the disk at each epoch, and once they passed 1 MiB each checkpoint failed with `instance.checkpoint-too-large`, so that a crash during a large transfer lost the leases, the accounts of the sessions and the bytes counted against the daily budgets.

## Decision

- **A component of the kernel image may tell what its checkpoints keep.** `runner::Lasting` holds the function that encodes it, as a state of the component's own type, so that a restart restores it like any other. Every other component, and those of bundles, keep their whole state.
- **Hibernation images, Env rebuilds, live updates, forks and recordings hold the whole state**, since the component goes on from it.
- **`net` keeps its secret, its settings, its leases, the accounts of the sessions and the bytes sent**, and has a checkpoint taken whenever `link` tells it the accounts, so that a crash right after the opening of a session does not lift its budget.
- **Each incarnation numbers its flows from the microseconds since the boot.** The last checkpoint may be older than the last flows, whose numbers their holders may still name.

Alternatives rejected:

- **A larger `max_bytes`:** a record holds at most 4 MiB, and the buffers would still reach the disk at each epoch.
- **Flows in the Env:** each change of a grant or a wire would reset every flow.
- **A volatile `net` that writes its own record:** it would start before it has read it.

## Consequences

- Traffic alone costs no write: a checkpoint of an unchanged encoding is not committed (0213).
- The events that `net` had yet to tell the journal at a restart are lost, as at a crash.
