# 0234. What a handler call is given, recorded

Status: accepted

## Context

A preview's fork, the replay of its call at apply, the re-run of a flight recording and the revert of an update all run a handler that must do again what it did. Handlers never wait, so all that can differ is what the runner hands them at once: clock readings and random words, which a tape records and serves back since ADR 0075, the wall clock's, the caller and the deadline of the header, the number `Cx.postpone` gives, and whether the runner takes a reply, a summary or a request for a checkpoint. The last four were new at each run. An instance that postponed a recorded request answered it, on a re-run, under a number it no longer had; a fork saw refused what its instance would have been granted; and a re-run asking for more than its recording held went on silently.

## Decision

- **The runner's answers on the tape.** `Cx.reply`, `Cx.publish` and `Cx.sync` pass their answer through the instance's tape as a clock read passes its reading, the first 64 of a handler call, kept as Copy values under the tape's lock.
- **The header and the number with the input.** A recording holds the caller, the deadline and the request number of each input. A re-run handles the input under all three; a revert under the caller and the number, and its own deadline, since the messages its handlers send go on afterwards.
- **Forks know the pending requests.** A fork from the live state holds the requests its instance has yet to answer, a re-run's those its recording says were answered.
- **Divergence named.** A re-run fails with `journal.diverged`, naming the first call its recording lacks. The replay of a plan's call does not ask: it goes on with fresh values, and comparing what it gave with what its fork gave catches every difference that matters.
- **In the plan.** The plan's recorded inputs hold every value its calls were given. They hold no read of the store or of `/live`, which no handler makes.

Alternatives rejected:

- **Deriving the answers from the pending requests:** a summary or a checkpoint is refused for other reasons, such as its size or the instance's durability, which another run may not share.
- **Ending the handler at the first call the recording lacks:** only a trap ends a handler, and it would be blamed on the program.

## Consequences

- An input whose handler draws more than 16 words or asks the runner more than 64 times does not re-run.
- A re-run's Env is built from the configuration record as the commit of the recording left it, not as each input found it.
- ADR 0075 stays in force but for the recorded inputs of its forks, and ADR 0134 but for what a recording holds of each input.
