# 0180. The network stack in one instance

Status: superseded by 0185

## Context

Chapter 16 has `net` implement Ethernet, ARP, IPv4, IPv6, ICMP, neighbour discovery, MLD, DHCPv4, SLAAC, DNS, TCP, UDP and vsock streams on every device holding the `nic` role, over chapter 15's `Nic` protocol. A component's handlers run one at a time and cannot wait; drivers own their queues and answer `Nic` calls. The `nic` role has several holders, and a wiring names one target.

## Decision

- **One state.** `net::Networking` holds the whole stack, `net::stack::Stack`, as plain state: interfaces, neighbours, addresses, routes, leases, resolutions, flows and their TCP connections. Its handlers alone change it; keyed tasks only carry frames. Each device gets one task per queue long-polling `Nic.receive` and one sending task fed by a channel of transmissions; the stack arms one timer, at its earliest deadline.
- **Validated frames.** Every received frame is read by the validators of `net::frames`; the stack reads no other view of a frame.
- **Finding the NICs.** `devices` answers `nics(seen)` with the drivers holding `nic` once their generation differs from `seen`, and `net` reaches each driver through its `Control`'s `port`, since no wiring names several holders.
- **Configuration in place.** `net` follows `/sys/config/net` through a subscription and applies each change to the running stack, so the supervisor does not restart it when its configuration record changes: a restart resets every flow, which the provisional commits of chapter 16 must not. A change reconfigures only the address families whose mode it changes, and a static address whose gateway alone changes stays.
- **Cuts by simulation.** `net`'s `cuts` answers which TCP connections a configuration would cut by applying it to a copy of the stack and comparing each connection's survival and route; a preview of a `/sys/config/net` write asks it, instead of counting `net` as restarted.
- **Stable addresses.** RFC 7217's function F is BLAKE3's key derivation, under the context `NaN OS net stable interface identifier 1`, of `net`'s secret, the interface's name, the prefix and the counter.
- **Names.** `Route.interface` is `interface_name`: `interface` is a NaN keyword.

## Consequences

- One CPU runs every packet's protocol work; queue pairs spread only the drivers' work.
- A configuration change keeps the leases, the flows and the TCP connections whose interface and addresses it keeps.
- A device whose driver restarts attaches again as a new interface with its link down until its driver reports it.
