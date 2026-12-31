# 0216. What draws on the core's memory

Status: accepted

## Context

A draw that the core pool or NaN's boot heap refuses traps a task of the core, and that halts the machine. The runner drew from the core pool the states, messages, checkpoints, dead letters, recordings and streams it moves between instances and the store, in sizes that they decide, and nothing refused an instance before that memory was exhausted. An instance's code also left things in tables the core reads, under locks and cowns. A trap poisons the cowns its domain holds, which traps the core at its next use of them, and NaN frees at the end of a domain the memory and the channel ends its tasks moved into a lock of another domain ([nan#357](https://github.com/nan-language/nan/issues/357)).

## Decision

- **The core pool grows with the machine**: 4 MiB + 256 KiB per CPU + RAM ÷ 256, cut from the top of the range that holds the node pool of the node with the most memory.
- **What others size comes from the pools.** The core draws it from the cell of the instance it works for or from a node pool. NaN offers no refusable form of some draws, as those of decoding a record, so work that makes them runs *contained*: in a domain of its own, on a cell of at most 128 MiB, once the pool is seen to have room, its trap standing for a refusal. One such domain on a job's cell serves the job's streams and files.
- **What a component declares is bounded at its admission**, to 256 operations and 32 KiB of names and schemas, and its published summary to 4 KiB, since the core pool holds them.
- **Refusal comes before exhaustion.** The core takes no other instance, job or fork while its pool or the boot heap has an eighth of its size free or less. An instance of the tree so refused shows as `failed`, and the runner tries again only when its specification or settings change or on a `restart`, as retrying on a timer would load a machine that has no memory left.
- **Half a watermark of each pool is the core's.** Instances, sessions, contained work, recordings and hibernation images split from a cell that lends the rest. The tasks relaying an isolated space's calls draw from the pool itself, as a refusal there would trap the core. What outlives a restart of `store` has a cell of its own.
- **In a lock the core shares with an instance, the instance writes Copy values only**, and no cown is shared between them. What has memory or a channel end reaches the core by a channel, a message or an arena, and a task of the core keeps it: the senders waiting for a port's credit at one desk, the subscriptions of the store, the names of callers, the journal's backlog, an instance's ingress labels.

Alternatives rejected:

- **A domain of the core around each incarnation, for all that the runner does for it:** each holds at least 64 KiB of the core pool, which halted the test machine at its start.
- **The runner's records in a cell of a node pool:** what any instance draws could then halt the core.
- **Senders waiting on places of the port's own table:** the table lies in the core pool and is sized by the credit of every port, though almost none is ever waited for.

## Consequences

- This replaces what 0025 says of the core pool's region and size, and what 0078 and 0086 say of the cell the others split from.
- An instance's crash, at whatever point, no longer stops the core or leaves it a table it cannot use.
- An armed flight recorder takes nothing of its instance's limit, and stops when the pool has no room.
- A machine of 512 MiB gives 2 MiB more to the core.
