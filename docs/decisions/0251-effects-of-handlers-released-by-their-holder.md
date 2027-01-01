# 0251. Effects of handlers released by their holder

Status: accepted

## Context

Chapter 06 holds what a handler asks for until it returns and discards it when the handler traps. The reply to a postponed request and a summary went to the driver as soon as the handler gave them, so a handler that trapped afterwards had already answered. Chapter 07 has a handler send another instance a message and learn at once that the port takes none. NaN's `Cx.send_to` names a port by a number, and its failures do not tell a port without credit from one whose instance has stopped.

## Decision

- **The holder releases what a handler call asked for, in order, once the call returned** and before it calls another handler. The runner capability of the incarnation lists it, in the memory of the instance's domain, which an abandonment takes with it.
- **A message names its port by the port's own capability**, which `Port.send` adds to the handles of the call. The runner finds its grant, its mask and its target by it, takes a message's credit and answers the handler.
- **`Port.send` asks a second question when it is refused**, under a number of its own: whether the last message was refused for want of credit.
- **The step of a plan whose handler sends another instance a message is declared**, as one whose tasks call another instance, and a replay that sends one where the preview saw none diverges.

Alternatives rejected:

- **Numbering the ports of an Env:** the runner would keep a table of them beside the capabilities, and a port that came in a message would have no number.
- **Foreseeing those messages as held outputs of the step:** the apply would release them later through a port whose credit and target the preview cannot hold meanwhile.

## Consequences

- A handler now reaches other instances itself, which 0018 left to keyed tasks.
- A message takes its credit before its release, and gives it back when the handler traps.
- The answers to `Port.send` pass through the instance's tape, as those to `Cx.reply` do (0234), so the re-run of a recording gives its handler the same.
