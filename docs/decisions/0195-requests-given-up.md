# 0195. Requests given up

Status: accepted

## Context

Chapter 07 ends a request at its caller's cancellation. By then the request may wait in the intake, be in its handler's hands or have been replied to, and what its server took for a reply nobody receives is lost: bytes of a connection, or the connection itself. An operation of a program's `sys::Net` gives its result or did not happen, in an isolated space too, where NaN gives the result of a cancelled operation that had ended.

## Decision

- **One outcome.** A request and its caller share `os::Awaited`, an atomic state settled once, by the server's reply or by the caller's cancellation. A caller cancelled before the reply gives the request up, takes its credit back and fails at once; one cancelled after it gives the reply on its way.
- **Replies that fail.** The requests an incarnation has yet to answer are a table its runner capability reaches, so `Cx.reply` fails at once for one given up, as chapter 06 asks. The table grows with the requests postponed.
- **Drivers.** Giving a request up marks the gate of its instance, whose driver drops the requests given up before it next delivers. It tells `net` alone, whose requests wait on peers for as long as these take; another component learns of one as it replies.
- **Jobs.** A cancelled call of a job's `sys::Net` drops the sender whose release cancels its order, and gives the order's answer when it ended first.

Alternatives rejected:

- **A withdrawal the caller waits for**, until its server took note of it: chapter 07 acknowledges a cancellation at once, and a full intake or a busy handler would hold it.
- **Keeping an answer nobody received** at the gate for its next caller: a write or a connect has had its effect.

## Consequences

- A component takes what a reply gives once `Cx.reply` succeeded, not before.
- A recording does not hold what `Cx` operations gave: a replay takes every reply as awaited.
