# 0254. Capabilities narrowed in their record, by the kernel for isolated spaces

Status: accepted

## Context

Chapters 7, 9 and 16 let a component hand on a capability that does less than its own: a port of fewer operations, an `Egress` of a narrower destination, a View of a subtree, a coarser wall clock. Ports and gates could not be narrowed at all. Views and wall clocks could not be in an isolated space, where `sys::derive` fails because the kernel holds the capability (ADR 0157). An entry of the kernel's capability table lasts as long as the one it derives from (ADR 0252), so a program narrowing one capability again and again would fill the table.

## Decision

- **What a capability is narrowed to lies whole in its record**, a layout of at most 264 bytes: the names of a port's operations, the pattern and ports of a gate, the path, rights and commit of a View, the resolution of a wall clock, the moniker and rights of an `Instances`. A narrowing is asked as such a record, and the capability derived does what both its source's record and the one asked allow.
- **The kernel narrows for a space through one operation of `invoke`**, the same for every kind, and gives the derived capability beside its answer.
- **It gives one capability for each record derived from one root entry, and at most 64 of them.** A space asking the same again gets the same one, or another when that one ended with its source.
- **A narrowed gate has only the flows it could have opened.** Flows are told by number among those of one grant and instance, so `net` compares a flow's destination with what the gate opens at each request on it.

Alternatives rejected:

- **The names of a port's operations kept beside its route:** the core's memory would grow with what programs ask.
- **Hashes of the names in the record:** more operations would fit, but what a port carries would rest on a hash.
- **Counting the capabilities narrowed for a space without keeping them:** a program narrowing for each request would fail after 64 of them.

## Consequences

- This supersedes the part of ADR 0157 by which the operations deriving a View fail in an isolated space.
- The operations a narrowed port names take at most 254 bytes, one more each.
- A program reading at many commits names the commit in each read, as narrowing a View to each would soon reach the 64.
- A narrowed wall clock reads multiples of its source's resolution: the same time read at two resolutions, neither a multiple of the other, would tell more than either.
