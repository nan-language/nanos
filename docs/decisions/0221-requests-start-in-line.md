# 0221. Requests start in line, each under its cause

Status: accepted

## Context

`link` ran each request as its line came, under the header of the task reading the connection. Every commit, message and event a session caused therefore named the start of `link`, and `why` could name neither the request nor the person behind a change. A line whose request could not go on yet stayed in the memory of `link`, and a client on serial or on a port, which nothing can hold back, filled that memory by sending without reading.

## Decision

- **A cause per request.** `link` opens a cause for each request as it starts and records who asks what before the request does anything. What the request then causes carries it in its header, so no part of `link` names it.
- **A request starts once the one before it has.** A handler cannot change the header it runs under: a keyed task records the cause and gives the request back to `link` under it. Requests of one connection start one at a time, so a client that writes and then reads what it wrote finds it.
- **Lines wait on their connection.** A line waits while a request is still to start or the client has not read what it was sent. A connection of the network then reads no further. Serial and the ports hold 1 MiB of lines, lose those that follow and tell how many.
- **What follows a commit carries its cause.** The store tells its subscribers of a commit in work of the commit's cause, not of its own, so the instances `supervisor` starts for a plan and the plans a revoked grant ends lead back to the request.
- **The core remembers principals, `link` decides traces.** The core keeps the principal of the 2,048 latest causes, which the rings name by their cause alone. One cause in a hundred is marked traced where it is opened, and causes opened under it inherit the mark.

Alternatives rejected:

- **Naming the cause in each call and commit of `link`:** every place that writes or sends would have to, and one that forgot would lose the chain unseen.
- **Starting each request as it comes:** two requests of a client would overtake each other while their causes are recorded.
- **A failure for each line lost:** a client that does not read would be sent as many blocks as it sent lines.

## Consequences

- A request costs one entry of `/journal/traces` and one more turn of `link`.
- A line that is no request, or that a full connection lost, has no cause.
