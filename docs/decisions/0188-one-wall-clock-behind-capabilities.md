# 0188. One wall clock behind capabilities

Status: accepted

## Context

Chapter 08 has `clock` correct the wall time while the machine runs, from `set` and from network time sources, and give it through `WallClock` capabilities. Every base instance and the core stamp records and judge expiries by it, some from handlers that cannot wait for a call to `clock`. A replay must see the time its recording saw ([0075](0075-message-forks-and-replays-with-recorded-inputs.md)), and a step makes a timer armed for a wall time fire at the wrong moment.

## Decision

- **One timing.** The core holds the machine's timing, an offset from monotonic time with its uncertainty, first from the RTC. `clock` alone holds the capability that moves it, which it uses from a keyed task, so that a fork of it moves nothing. A `WallClock` reads the timing and computes the time from it, without a call.
- **By grant.** A `WallClock` grant puts such a capability in its holder's Env, through a root entry of its own; `store`, `journal`, `policy`, `net`, `link` and `console` hold one.
- **Taped.** The readings of an instance's capability pass through its tape, as those of its monotonic clock do: a recorded call keeps the timing its handler read, which a replay serves back.
- **Awaited by the minute.** Work awaiting a wall time, the expiry of a grant, an approval, a child principal, a session or a reservation, or the time of a scheduled plan, sleeps at most a minute before it compares the time again. Telling every waiter of a correction would need a list of them in the core.

## Consequences

- Each expiry awaited wakes the machine once a minute.
- Records written before a step keep the times they were given.
