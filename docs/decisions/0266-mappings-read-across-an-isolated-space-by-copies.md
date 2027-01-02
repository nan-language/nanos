# 0266. Mappings read across an isolated space by copies

Status: accepted

## Context

Chapter 05 has a reader in an isolated space get the pieces of a mapped blob mapped read-only into its window. NaN gives a kernel no way to do it: a space shares whole frames that the kernel hands it, readable and writable, 32 at most, while the pieces lie in the store's cells. ADR 0038 left `Mapping` out of the kinds that cross, so `map` failed for a program in an isolated space, which had to know where it ran to choose between `map` and `read`.

## Decision

`Mapping` crosses. For the mapping a space holds, the kernel holding the capability tells the range's length and copies the part asked for out of the pieces, at once, 4,000 bytes in an answer, as an answer to a space takes 4 KiB at most. `Mapping.read` and `Mapping.len` ask for it when they cannot reach the pieces, so a program reads a mapping the same way in both kinds of space.

Alternatives rejected:

- **Refusing `map` to isolated spaces with a failure of its own:** programs would be written for the space they run in, which their provenance and the policy decide.
- **Bringing each piece through a call that waits:** a read in place waits for nothing, and a program moved to the shared space would wait where it need not.

## Consequences

- A reader in an isolated space pays a system call and a copy for every 4,000 bytes until NaN maps memory the kernel holds into a space ([N79](../spec/22-nan.md#n79)); `read` brings 1 MiB in one call.
- The pieces a mapping of a space holds count as those of any other mapping, and the mapping goes stale as any other.
- This supersedes the last consequence of ADR 0038: readers of isolated spaces have mappings, and `map` takes `at`.
