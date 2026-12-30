# 0209. Fault reports, handler limits and escalation

Status: accepted

## Context

Chapters 06, 07 and 17 list what each event and dead letter tells, bound each handler call, and make the failure of an instance one of its supervisor. The runner bounded batches of calls, abandoned an instance over its limit as for a stop, numbered dead letters by listing the store at each abandonment, and never escalated; fault records had no report. A ring record holds 72 bytes, an event at most three more records; a trap report takes kilobytes.

## Decision

- **Events carry facts, faults their report.** An event's payload is packed in its ring record and its continuations. The fault's report, at most 4 KiB, goes to `journal` beside the event, through the backlog the core holds for it, and `journal` writes the fault record from it.
- **The limit bounds a call.** The holder marks each call it makes of the component, `start` and the system interfaces included, and a watchdog reads the marks. A call past `handler_s` abandons the domain as a fault of its own kind, on which the restart policy, a probation and a health window act as on a trap.
- **The driver numbers dead letters.** It reads the highest number kept at its first, and counts from there, so that two abandonments close in time never share one.
- **What follows a stop is one value.** Every stop of an incarnation says what comes after it: nothing, a failure, a restart, an update, another try at one, an abandonment's policy, or the wait for the supervisor. An order that arrives meanwhile replaces it or waits, and a trap during the stop changes nothing of it.
- **A move to another bundle waits for its description** in the driver. The specification that names the bundle, its commit and the description are taken together once the instance runs or has no domain, and given up for a later specification.
- **Escalation is carried out by the supervisor's driver.** It has its descendants wait, deepest first, stops as for a checkpoint, applies its policy or reverts its update, and lets them go once it runs. Only a failure an abandonment caused escalates: one of a start the specification makes impossible would stop the family again at each try.

## Consequences

- The parts of 0018, 0035 and 0055 on batches, escalation, the numbers and senders of dead letters, and empty reports no longer hold.
- A report of a breach of an isolated channel names neither the channel nor the field, which NaN's trap does not give.
- The backlog holds a bounded number of reports, and counts those past it as lost.
