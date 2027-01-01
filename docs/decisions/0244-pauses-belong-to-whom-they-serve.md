# 0244. Pauses belong to whom they serve

Status: accepted

## Context

Chapter 14 has an apply pause the instances it replays steps on, and chapter 20 has a frozen machine keep every instance paused. Applies of different plans run at once, a freeze may come in the middle of one, and `link`, which applies them, may crash. A pause that is a mere state of the instance ends for all with whoever resumes it first, and for nobody when the one who would resume it is gone.

## Decision

- **An instance is paused while anyone holds it.** The runner keeps one pause for each plan and one for the freeze, and each ends its own.
- **Plans take turns.** The pause of a plan holds once those of the plans before it have ended, so its replays find no state another plan is still changing.
- **What a replay keeps belongs to its plan.** An apply pauses, replays, releases, drops and resumes under one cause, by which the runner tells the messages and keyed tasks of one plan from those of another.
- **The pauses of a plan end with the domain that ordered them.** An order names the grant of the `Control` it came through. Once the domain of an instance holding such grants has ended, the runner ends the pauses ordered through them and drops what the replays kept, and the next domain of that instance waits for it.
- **The freeze is a state of the runner.** `supervisor` has it follow its configuration record, naming the commit that wrote it, so that an order of an earlier commit changes nothing. An instance created meanwhile starts paused, whoever creates it.

Alternatives rejected:

- **`link` resuming at its start the instances of the plans it was applying**: they would stay paused while it is stopped or has failed.
- **`supervisor` pausing each instance it lists**: it lists none of those other instances create, and one would run between its creation and its pause.
- **Refusing the pause of a second plan**: a plan would fail for another that ends within a second.

## Consequences

- A crash of `link` between the commit of a span and its release drops the messages the instances of the span sent themselves in its replays.
- The delivery of an outbox entry to a frozen instance waits for the end of the freeze.
- The instances below `devices` run while the machine is frozen: the store and the console need their drivers.
