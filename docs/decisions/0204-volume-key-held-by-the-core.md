# 0204. Volume key held by the core

Status: accepted

## Context

`store` mounts an encrypted volume with the key `keys` unseals through the TPM, and `keys` starts with its checkpoint, its admission record and its configuration, which it reads from `store`. At boot, `supervisor` starts `keys` without them first. A `store` that restarted later while `keys` hibernated or restarted too waited for it, `keys` waiting for `store`, until the mount failed and the kernel halted.

## Decision

The core holds the volume key with its sealed blob for the time of a boot, from the first mount or the claim that encrypts the volume. `store` asks `keys` only for a blob the core does not hold.

Alternatives rejected:

- **A `keys` that never hibernates:** its restarts, and those of the TPM's driver, would still meet a restart of `store`.
- **Starting `keys` without `store` whenever `store` does not run:** `keys` would serve no other purpose until it restarted once more.

## Consequences

- A restart of `store` waits for no instance but the driver of its volume.
- The volume key stays in the memory of the shared space, where `store` holds it already, also while `store` restarts.
