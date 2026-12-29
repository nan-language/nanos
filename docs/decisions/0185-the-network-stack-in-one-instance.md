# 0185. The network stack in one instance

Status: accepted

## Context

Chapter 16 has `net` implement Ethernet, ARP, IPv4, IPv6, ICMP, neighbour discovery, MLD, DHCPv4, SLAAC, DNS, TCP, UDP and vsock streams on every device holding the `nic` role, over chapter 15's `Nic` protocol. A component's handlers run one at a time and cannot wait; drivers own their queues and answer `Nic` calls. The `nic` role has several holders, and a wiring names one target. Drivers restart and links drop while sessions run over them.

## Decision

- **One state.** `net::Networking` holds the whole stack, `net::stack::Stack`, as plain state: interfaces, neighbours, addresses, routes, leases, resolutions, flows and their TCP connections. Its handlers alone change it; keyed tasks only carry frames. Each queue of a device gets a task long-polling `Nic.receive` and one sending what a channel of transmissions gives it; the stack arms one timer, at its earliest deadline.
- **Validated frames.** Every received frame is read by the validators of `net::frames`; the stack reads no other view of a frame.
- **Finding the NICs.** `devices` answers `nics(seen)` with the drivers holding `nic` once their generation differs from `seen`, and `net` reaches each driver through its `Control`'s `port`, since no wiring names several holders.
- **Interfaces outlast drivers and links.** An interface goes with its device alone: a driver that restarts is asked again until it answers. A lost link stops the interface's configuration protocols and drops its neighbours and groups; its addresses, routes, servers and flows stay until their lifetimes end, and its addresses are probed again when the link returns. The first router to advertise then, unless the interface had a route through it, replaces what the routers before it gave. A vsock device's lost link is a reset of its transport, which ends its streams.
- **Neighbours probed while used.** ARP and neighbour discovery share the reachability states of RFC 4861, a neighbour probed again only while traffic goes to it, so that an idle interface arms no timer.
- **Addresses defended once.** An address in use that another host claims is announced again, and given up at a second claim within 10 s, as RFC 5227 has it for IPv4; RFC 4862 leaves the case open for IPv6.
- **Groups told to devices.** Each driver is told the link-layer groups to pass, those of the solicited-node groups `net` reports by MLD and of all nodes, whenever they change or the driver restarts.
- **Configuration in place.** `net` follows `/sys/config/net` through a subscription and applies each change to the running stack, so the supervisor does not restart it when its configuration record changes: a restart resets every flow, which the provisional commits of chapter 16 must not. A change reconfigures only the address families whose mode it changes, and a static address whose gateway alone changes stays.
- **Statuses.** An interface is `converging` while its client looks for a lease, an address is probed or routers are solicited, `failed` from the fifth unanswered DHCP attempt until it has a lease, and `converged` while disabled or without link, when nothing is left to do. The configuration's status is the worst of its interfaces'.
- **Cuts by simulation.** `net`'s `cuts` answers which TCP connections a configuration would cut by applying it to a copy of the stack and comparing each connection's survival and route; a preview of a `/sys/config/net` write asks it, instead of counting `net` as restarted.
- **Stable addresses.** RFC 7217's function F is BLAKE3's key derivation, under the context `NaN OS net stable interface identifier 1`, of `net`'s secret, the interface's name, the prefix and the counter.
- **Names.** `Route.interface` is `interface_name`: `interface` is a NaN keyword.

## Consequences

- One CPU runs every packet's protocol work; queue pairs spread only the drivers' work.
- A configuration change keeps the leases, the flows and the TCP connections whose interface and addresses it keeps.
- A connection lives through a lost link as long as its peer and its address do; nothing leaves from an address for the 4 s its probes take after the link returns.
- A `configure` call on a network without a DHCP server answers after the 5 attempts, about 2 min.
