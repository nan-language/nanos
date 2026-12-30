# 0208. Health windows blamed in the runner

Status: accepted

## Context

Chapter 14 reverts the commit of the span to blame when an activated instance fails in its health window, and chapter 10 an update in probation. `link` inferred both from `/live/instances`, which it read every 250 ms: it saw that an instance had restarted or ran another bundle, but neither an unhealthy one, nor an update refused before its window began, nor which of two windows a fault concerned. `supervisor` committed the specification of a reverted update back at once, which made the revert `link` then committed conflict. Only an instance's driver sees each of its faults as it happens and knows the commit whose update the fault ends.

## Decision

- **A window is an order to the runner**, answered when the runner blames it. `link` opens one over each instance a span activates, before the commit for an update, whose abort may precede the end of the activations, and after them for any other. It names the commit once made, begins the window and closes it, through a record it shares with the driver.
- **One fault, one window.** The driver blames the window of the commit whose update the fault reverts, begun or not, else the latest one begun.
- **`link` asks for each probe**, at the start and every 10 s, and the driver counts an answer that takes more than 1 s as a failure. A probe asked while another is unanswered adds nothing.
- **The runner says who restores the specification.** The outcome of a probation tells `supervisor` whether the plan of the update's commit was blamed, which then reverts that commit. Otherwise `supervisor` writes the specification that preceded the commit, or only its bundle when another commit wrote the specification since. It does so after 60 s for a plan that has not, as when its revert conflicts.
- **A reconciling pass waits for no instance.** It orders each to its specification, and the runner names the commit in `/live` once the instance rests there: one waiting out its backoff holds back no other.

## Consequences

- The parts of 0066, 0068 and 0124 where `link` reads the outcome of windows from `/live/instances`, and where `supervisor` commits every reverted specification, no longer hold.
- The updates reverted together are read from the commit that wrote them, whichever passes found them.
- An instance that `link` cannot order, one deleted since, is healthy.
