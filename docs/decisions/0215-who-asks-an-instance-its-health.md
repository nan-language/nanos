# 0215. Who asks an instance its health

Status: accepted

## Context

Chapters 06, 10, 14 and 15 have `Health` asked by the health windows and probations covering an instance and by the binding of a driver, a trap or an `Unhealthy` reply being a failed check. The holder asked it at every start, and an instance that answered `Unhealthy` after an Env rebuild ended for good, under a code no chapter names: a grant given to an ailing instance stopped it. Nothing answered a window begun over an instance already in `failed`, which has no domain to ask, and nothing would have answered one over a job, which has no `health` to call. `devices` bound a driver without asking.

## Decision

- **Of the starts, only an update's asks**, once the state has resumed and before any message: `Unhealthy` reverts the update. After any other start an instance runs on whatever its health, for its windows, its probation and its binding to judge.
- **The driver answers for what has no domain to ask.** An instance in `failed` fails the check, and a job passes it.
- **`Control.health` gives the answer to who asks:** healthy or not, or none within 1 s. `devices` asks a driver it has just started until it tells or 5 s have passed since the start.

Alternatives rejected:

- **`link` reading `/live/instances` for an instance in `failed`:** the window could begin between the fault and its publication, as 0208 found for the other faults.

## Consequences

- A plan whose window begins over an instance in `failed` is reverted.
- An instance that is not healthy is shown as `running`: only who asked knows.
