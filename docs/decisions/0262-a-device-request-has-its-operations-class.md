# 0262. A device request has its operation's class

Status: accepted

## Context

Chapter 15 gives each operation of a device protocol its class: reading a block is `none`, writing one `irreversible{erase}`. NaN gives every device access, a volatile call on a register or an access to a DMA buffer, the greatest class whatever it does, unless the function holding the access states a class itself, a premise its trust ledger records. The accesses of a driver do not follow its operations: the functions that queue, issue and complete requests are the same for every request, and a request that waited is issued by the handler of an earlier one's completion. Left to what NaN derives, every operation and every completion had the greatest class, and with them whatever reads a disk.

## Decision

- **Classes stated where requests come in.** Each operation of a device protocol, and of the drivers' protocols serving it, declares the class chapter 15 gives it; the drivers' internal operations declare `traceless`.
- **Premises where accesses lie.** A driver's function that reaches registers or buffers states `limits traceless`: what a request does counts once, at the operation that brings it. The functions writing the real-time clock state `restorable`, as its `set`.
- **One task for the boot volume.** The storage `fat` works on states the classes of `Block`'s operations. One keyed task mounts the volume and holds it for the life of the instance, and the handlers hand it their jobs over a channel, so that no handler has the class of another's job.

Alternatives rejected:

- **Premises at the handlers alone:** a premise covers the accesses of its own function, not those of the functions it calls.
- **A variant of each function per class:** the handler of a completion issues whichever request waits.
- **A keyed task per job on the boot volume:** the handler that starts the next job would have the class of every job.

## Consequences

- A premise is a trust escape: a bundle bringing a driver needs each of its premises sealed by a human's or a vendor's key.
- NaN does not notice a driver's function that has an effect no operation declares: whoever adds an access checks it against the operations that lead to it.
- This supersedes, in 0062, the class of each operation that reaches a register and the first consequence.
