# 0212. One holder for every component

Status: accepted

## Context

A component of the kernel image runs behind a `sys::Stepper`, a bundle's behind a `nanos::Instance`, and each had a holder of its own. The bundles' refused most orders of its driver: they were not paused, replayed, copied or forked, so a preview showed nothing of their starts, and the rules of chapters 06, 10, 14 and 17 held for half of the instances. Only the kernel image's was reached by the tests that run on the host.

NaN gives the two holds the same operations but for three. A `nanos::Instance` takes calls of `pub` operations only: a message its component sent itself through another cannot be handed back to it (nan-language/nan#348). It tells neither the header nor the operation of the message it handled but in its encoding (nan-language/nan#349). A message whose handler trapped is not told (nan-language/nan#351).

A domain can be abandoned at any instruction. What it holds is then lost, and a `task::Cown` it shares is poisoned, while a `hw::SpinLock` taken with interrupts disabled is not.

## Decision

- **One holder over two interfaces.** `runner::Stepping` is what a holder asks of a component, `runner::Inlet` how a call enters its intake. `sys::Stepper` and `nanos::Instance` implement both, and `Holder` holds either: it runs the revert's inputs, resumes the component, carries out orders, keeps checkpoints and steps. The host's tests cover the code every instance runs.
- **Orders wait with the driver.** An order goes to a queue of 65 places the driver shares with the running domain, one of them kept for a stop, and wakes the holder. The holder carries orders out between handler calls. The driver answers what still waits when the domain ends, however it ends, so no order is lost with a trapped domain. An order that finds no place fails with `port.full`.
- **What a component sends itself is kept by the driver.** The messages set aside by a pause, a replay, a hibernation, an Env rebuild or an update go to the driver, which posts each again once it falls due, in whatever incarnation or bundle runs then. An encoding of an operation that is not `pub` enters through the component's own intake.
- **Forks of bundles' starts.** Each activation of a bundle's instance is forked, from the state it would start from and in the space it would run in, and a recording of one re-runs, under the recorded bundle or the one asked. The fork's calls are refused as a kernel component's are.
- **Recorders are armed by an order**, whatever the component, and of an instance that does not run from its next start on.

Alternatives rejected:

- **A holder for each kind, sharing helpers:** the order in which orders, checkpoints, waits and stops interleave is the part that went wrong, and is what could not be shared.
- **Ending the holder by cancellation:** the messages and replies it has taken from the component are lost with it, so a stop is an order.

## Consequences

- A call to a bundle's instance is not forked nor replayed: its step is declared, and a plan carries it out once its span commits, until a holder can hand a component's own messages back to it (nan-language/nan#348).
- A hibernation, an Env rebuild or a live update of a bundle's instance loses the pending messages of its operations that are not `pub`, and a re-run of its recording fails with `port.malformed` past such a message, for the same reason.
- A trap in the handler of a message a bundle's component sent itself leaves no dead letter, and its recording lacks it (nan-language/nan#351).
- Supersedes 0075's decision that a paused instance's holder posts again the messages its component sent itself; 0124's consequence that a hosted instance in probation waits a second at a time and is not suspended; 0125's decision that a bundle's instance refuses holder orders but health probes, and its consequence that a preview cannot fork one; 0134's decisions that a bundle's component is armed by an order left in the recorder, that a revert's replay drops what its steps sent the component, and that another bundle than the recorded one is refused, with its consequences on arming a waiting bundle's component, on re-running its recordings and on the inputs a revert replays; 0163 and 0166 whole; and 0035's consequences that a dead letter of a call over 16 KiB names no operation and that dead letters name no sender.
