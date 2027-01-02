# 0267. Isolated work on the first thread of a core

Status: accepted

## Context

Chapter 08 keeps the code of two principals from running at the same time on the hardware threads of one core, which share its caches and execution units. NaN's scheduler asks the kernel's policy where a task made ready goes; a CPU then runs the first task of its queue, and no hook has a CPU wait for its sibling or stop it.

## Decision

The policy places isolated work, the tasks running the spaces and those of the accounts of the instances, jobs and forks in them, on the first hardware thread of each core alone, and no steal moves it: a steal names a queue, not the tasks it takes. One thread of a core runs all the isolated code the core runs, so it runs one principal's at a time. As an idle CPU takes none of this work, each wake and each end of a slice takes it to the first thread with the least to do. An executor's class says that its work is isolated. The runner states it for the instances in isolated spaces, and for `admission` and the `nan` job, as a run of the toolchain goes on the executor of the work that asks for it, whose account it is charged to.

`latency` reservations are admitted on the same CPUs: an isolated instance could not use one on another, and reservations on two threads of a core would promise the core twice.

Alternatives rejected:

- **Stopping a core's other threads while isolated code runs:** every entry to user mode would interrupt the siblings and wait for them, which costs the shared space more than the threads isolated work leaves.
- **Giving both threads to the spaces of one principal:** the policy would have to keep the queues of every other principal off the core meanwhile, and work that finds no core free of others would wait without bound.

## Consequences

- On a machine with SMT, isolated work has one CPU per core, and a core holds the reservations of one CPU.
- Work of the shared space may run beside isolated code on a core: what the core's threads share is a channel between them, as chapter 09 states of every shared resource.
- On a machine without SMT every CPU is the first thread of its core, so nothing changes.
