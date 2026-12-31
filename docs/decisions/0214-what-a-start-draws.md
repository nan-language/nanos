# 0214. What a start draws

Status: accepted

## Context

The core draws a part of what an instance runs on before the instance's domain exists: the stack of its first task, the storage of its trap report and the capabilities of its world. NaN draws them on the task that starts the domain, through the domain's allocator, so a draw the allocator refuses traps in the core and halts the machine. The mere preview of an instance with a memory limit of 64 KiB did. A job's part of the core read its bundle's image the same way.

In an isolated space, the core's tasks that relay an instance's calls draw through the allocator given to the space until the space has let go of the instance, which comes after the end of its domain when the instance is abandoned. An allocator exhausted or closed by then traps in the core too (nan-language/nan#352): stopping an isolated instance at its handler limit halted the machine.

## Decision

- **A limit that cannot hold a start refuses it.** A start needs the stack of the instance's handlers, 128 KiB, and for each grant and wire the name of its field and 512 bytes. The runner compares the limit with that sum before it draws the cell. The refusal is a refused draw, which chapter 06 handles as a trap: its report gives `trap.exhausted` with the limit and the sum, and a preview shows it.
- **A job's part of the core runs in a domain on the job's cell**, so what the limit cannot hold ends the job as `Trapped`.
- **The relays of an isolated space draw on the node pool** that the cell was split from, and are charged to no instance until nan-language/nan#352 is released.
- **An incarnation ends once its space has let go of it.** Its cell and its account close as soon as its domain has ended, and its driver hears of the end once nothing in the core serves it any more, 5 s later at most, so that a restart finds its frames and its loan free.

Alternatives rejected:

- **A domain of the core around each incarnation:** each domain takes at least one chunk of 64 KiB of the core pool, which holds 5 MiB for the whole machine.
- **A budget of the core pool for the relays:** it has no room for one per instance either.
- **A domain on trial before each start:** it draws the stacks twice for what a sum decides.

## Consequences

- No instance starts under a memory limit below 384 KiB.
- Supersedes 0153's decision that a space is made on the cell of the instance's domain.
