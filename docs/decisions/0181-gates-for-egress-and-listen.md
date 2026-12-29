# 0181. Gates for Egress and Listen

Status: superseded by 0184

## Context

Chapter 16 opens every outbound flow through an `Egress` capability and every inbound one through a `Listen` capability, both minted from grants, counts a flow's bytes against its grant's daily budget, and resets the flow when its capability is revoked. `net` runs in its own domain and sees no other instance's capabilities, while a capability kind's state is reached only through `sys::reach` in the package that declares it.

## Decision

- **One kind.** `net::Gate` is the kind of both; its state names the grant, its holder, what it allows (`Allowed.Egress` with a destination and a port range, or `Allowed.Listen` with a port) and the port to `net` the gate calls through. `net::Egress` and `net::Listen` wrap a gate and give the operations of chapter 16 as calls of `Network`.
- **Minted by the runner.** The runner mints a gate for an instance's `Egress` or `Listen` grant from one root entry per grant and instance, `net::MintedGate`, with a port to `net` reaching only the operations of that kind of gate; closing the entry revokes every gate minted from it.
- **Checked by `net`.** Each operation carries its gate; `net` reads what it opens and accepts it only while `/sys/grants` holds its grant, keeping each grant's daily budget with the bytes sent under it today.
- **Revocation.** When a grant leaves `/sys/grants` or its gate goes stale, `net` resets the flows opened through it and fails their waiting operations with `net.revoked`.
- **Sessions' bytes.** `link`, which opens the sessions' accounts, tells `net` each open session's account with its principal and the `egress_bytes` of its budget, and that what earlier sessions sent is forgotten when `link` starts again. `net` counts the bytes the flows charged to those accounts send, per principal in all and per UTC day: a send past the principal's `egress_bytes` fails with `budget.exhausted`, and `sent_today` gives `link` the day's counts it checks against the agent families' `egress_bytes_per_day`.
- **Jobs.** The runner serves a job's `sys::Net` from a task of its run holding the gates of its grants: `connect` goes through the first `Egress` gate whose destination covers the host and port, `listen` through the `Listen` gate of the port, and a connection's number holds its gate's place in its 16 high bits and its flow in the others, so the service keeps no table.

## Consequences

- A gate is a value passed in calls, so an instance attenuates nothing by passing it on: the destination is the grant's.
- `net` trusts the runner's minting for a gate's grant and holder, and `/sys/grants` for whether the grant still holds.
- Bytes count against a session's budget only on flows opened under its account.
