# 0213. Checkpoints while tasks run

Status: accepted

## Context

Chapter 06 has the runner checkpoint an instance one epoch after a handler call made it dirty, whenever none of its handlers runs, while its keyed tasks may run, so that a crash loses at most the state changes of one epoch. 0036 kept a checkpoint once the stepper was idle, lest a restored state wait for what its tasks no longer post. An instance with a task that never ends, a timer always pending or a constant load was then checkpointed only when it stopped, and a crash lost all it had done since.

## Decision

- **A checkpoint due is kept between two handler calls**, whatever waits in the intake, waits for its time or runs in keyed tasks.
- **An unchanged state is not written again.** The holder keeps the BLAKE3 of the last encoding it kept in its incarnation, and a checkpoint of the same encoding ends there, the instance no longer dirty.

Alternatives rejected:

- **Waiting for idleness up to a bound:** what a crash loses would depend on the instance's load.

## Consequences

- A component whose state counts on a task or a timer starts it again in its `resume`, as chapter 06 asks of every restart.
- Supersedes 0036's decision that a checkpoint waits until the stepper is idle, its rejection of checkpoints while keyed tasks run, and its consequence on an instance whose keyed tasks never end.
