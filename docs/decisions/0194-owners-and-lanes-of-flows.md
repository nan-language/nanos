# 0194. Owners and lanes of flows

Status: accepted

## Context

Chapter 16 opens every outbound flow through an `Egress` capability and every inbound one through a `Listen` capability, both minted from grants. A flow is reset when its capability is revoked and a port closes when no holder of its capability remains; a flow's bytes are charged to the account that opened or accepted it, those it sends count against its grant's daily budget and its session's, and its frames leave under the cause of the work that opened it. `net` runs in its own domain: it sees neither another instance's capabilities nor their end, and a capability kind's state is reached only through `sys::reach` in the package that declares it.

## Decision

- **One kind.** `net::Gate` is the kind of both capabilities; its state holds the port to `net` the gate calls through and its `Opening`: the grant and the slot of the instance it was minted for, the grant's holder and daily budget, and what it allows, `Allowed.Egress` with a destination and a port range or `Allowed.Listen` with a port. `net::Egress` and `net::Listen` wrap a gate and give the operations of chapter 16 as calls of `Network`.
- **Minted by the runner.** The runner mints the gates of an instance's `Egress` or `Listen` grant from one root entry, `net::MintedGate`, with a port to `net` reaching only the operations of that kind of gate; closing the entry revokes every gate minted from it. `net` takes what a gate states as the runner's word.
- **Owners.** A flow and an opened port have an owner: the grant, the instance its gate was minted for and the instance that called. The first two name a capability, whose gates share the flows and ports opened through any of them.
- **Told by the runner.** The runner posts to `net`, before what the instance next does there, that an incarnation ended, unless a live update hands its state over, and that the gates of a grant were revoked, once they are. `net` then resets the flows and closes the ports those opened, and fails their waiting operations with `net.revoked`.
- **Lanes.** Each frame leaves by a lane: a queue, the account charged for it and its cause. A transmission holds frames of one lane, and the call giving it to the driver carries that account and cause, so the driver charges what it sends as it charges any caller. A driver cannot tell whom a frame it receives is for: `net` charges received bytes through the core's meter.
- **Watched flows.** The stack drops a flow with its end, except one `net` or a resolution watches, whose end tells how a connection attempt failed.
- **Answer first.** `net` looks at the bytes, datagram or connection a waiting operation asked for, answers, and takes it from the stack only when the caller awaited the answer; a write enters the stack likewise, and a connection opened for a caller that gave up is abandoned. What an answer gives thus goes to one caller, or to the next one. A waiting operation keeps the deadline of its call and gives nothing past it.
- **Sessions' bytes.** `link`, which opens the sessions' accounts, tells `net` each open session with its account, its principal and the `egress_bytes` of its budget, and that what earlier sessions sent is forgotten when `link` starts again. `net` counts the bytes the flows charged to those accounts send, per principal in all and per UTC day: a send past the principal's `egress_bytes` fails with `budget.exhausted`, and `sent_today` gives `link` the day's counts it checks against the agent families' `egress_bytes_per_day`.
- **Jobs.** The runner serves a job's `sys::Net` from a task of its run holding the gates of its grants, each order in a task of its own under the job's header: `connect` goes through the first `Egress` gate whose destination covers the host and port, `listen` through the `Listen` gate of the port. A connection's number holds its gate's place in its 16 high bits and its flow in the others, so the service keeps no table.
- **Names.** Chapter 16's `Conn.abandon` is `Conn.reset`: NaN reserves `abandon` for the end of a linear value.

Alternative rejected: `net` following `/sys/grants` for the grants that still hold. A gate's first call could come before `net` saw its grant, and no record tells that an instance ended.

## Consequences

- A gate is a value passed in calls, so an instance attenuates nothing by passing it on: the destination is the grant's.
- A grant's budget changed while its instance runs applies from the instance's next start, as its other terms do.
- Bytes count against a session's budget only on flows opened under its account.
