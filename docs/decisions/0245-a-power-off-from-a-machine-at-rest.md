# 0245. A power off from a machine at rest

Status: accepted

## Context

Chapter 08 has a power off and a reboot pause the instances, keep the checkpoints that are due, flush the store's index and stop the watchdog, then write the registers the firmware names, and take all of it back when the machine still runs 5 s later. ADR 0054 left all but the writes to the sandbox's exit port and to the FADT's reset register. `power` holds no right over other instances, and is itself one of those that pause; the sleep type of `\_S5` comes from the AML evaluator, which forgot the firmware's tables when it restarted.

## Decision

- **The core brings the machine to rest.** The task of the core that carries out the switch's orders runs beside the body of the runner, whose `Core.rest` pauses the instances, has them keep their checkpoints and has the store flush its index, and whose `Core.reopen` lets them go on. An order holds the channel on which `power` hears that the machine still runs, so that `power` neither times the steps nor takes part in them. Alternatives rejected: a `Control` capability by which `power` orders the pauses, as it would have to hold `lifecycle` rights over every instance and would pause before its own last step; stopping the instances instead of pausing them, as a failed power off would have to start each again.
- **A pause of its own.** The rest is a third pauser beside a plan and the freeze (ADR 0244): a failed power off wakes neither a frozen instance nor one a plan holds. `store`, `keys`, `journal` and the instances below `devices` go on, as the checkpoints and the flush pass through them.
- **Plans come first.** An instance that a plan holds keeps its checkpoint only once the plan lets it go, since what the plan's replays changed is in no commit before. The keyed task applying the plan goes on while `link` is paused, so most plans end meanwhile.
- **Half a minute at most.** A handler that does not return, a plan that waits for an activation or a disk that does not answer would otherwise hold the power off for ever. What is left undone is what a power failure leaves, which every part recovers from.
- **The exit port, then the sleep registers.** Only the sandbox decodes the exit port, where a write ends the run with its exit status; on a machine it changes nothing. The PM1 control registers take the sleep type first and the bit that starts the sleep in a second write, register A before register B, and keep their other bits. `_PTS` is not evaluated, as it reaches operation regions, which the evaluator refuses.
- **The evaluator is given its tables at each start.** The task of `devices` that discovered the devices goes on following `devices.aml`, as those of the volume views do, and has it hold the tables again. Alternatives rejected: a checkpoint of the evaluator, whose start would wait for a store that waits for the drivers it describes; a capability by which it reads the tables itself, as it evaluates untrusted code and holds none.

## Consequences

- `off` and `reboot` are carried out as chapter 08 states on x86_64, in place of the first consequence of ADR 0054; PSCI is left to the port to AArch64.
- On a machine whose firmware describes no `\_S5` the evaluator can read, `off` fails with `fault.power-failed` after its 5 s and the machine goes on.
