# 0191. Gates and wall clocks of isolated instances

Status: accepted

## Context

An agent's bundle runs in an isolated space, where a capability of its Env works only when its kind crosses ([0157](0157-kinds-crossing-and-keys-alone.md), [0165](0165-capabilities-in-calls-of-isolated-instances.md)). A gate's operations are calls of `net`'s protocol that carry the gate itself. A wall clock reads the core's timing without a call, for handlers that cannot wait ([0188](0188-one-wall-clock-behind-capabilities.md)). Chapter 08 gives each clock a resolution, which has to hold where a program computes the time itself.

## Decision

- **Gates relay their calls.** A gate crosses as a View does: its calls go up as their bytes, and the kernel makes them with its own gate first. `net` keeps every flow and sees the same gate whichever space calls.
- **The timing crosses, not the time.** A wall clock of an isolated space asks the core at once for the timing and the resolution, and computes the time from the space's own monotonic clock. The timing changes only when `clock` corrects it, so it tells no finer time than that clock.
- **Resolution in the capability.** A wall clock's capability records its resolution, which an attenuation only coarsens. A reading cuts the time to it and counts it in the uncertainty. An incarnation whose monotonic clock is coarse gets its wall clocks at the same resolution.

## Consequences

- Each reading of the wall clock from an isolated space is a system call, and each read or write of a flow a call of the core.
- The core decodes and encodes every call of an isolated instance's gate once more than a shared one's.
