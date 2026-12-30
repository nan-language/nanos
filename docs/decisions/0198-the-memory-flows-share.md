# 0198. The memory flows share

Status: accepted

## Context

`net` runs within a memory limit, past which it restarts and resets every flow. Each flow buffered up to 4 MiB each way whatever the others held, and a datagram counted its data alone, so a few connections nobody reads, or a flood of empty datagrams, could take it all. A write kept its data in `net` while it waited for room, and the events of denied calls and closed flows could come faster than the journal takes them.

## Decision

- **Dynamic thresholds.** The buffers share a fixed number of bytes, each growing to at most half of what they all leave (Choudhury and Hahne, 1998) and never held under a few kilobytes. A few busy flows get full buffers, many get smaller ones, and those read slowly leave the others room. A TCP connection whose share fell tells its peer a smaller window and drops what comes past it, which its peer sends again (RFC 9293 §3.8.6).
- **Credit given counts.** A vsock peer sends nothing again, so what its credit lets it send counts as held once given. That credit is small, the way to the host having next to no delay.
- **Writes wait without their data.** `net` takes a write whole, takes what fits in a flow that holds nothing for its peer, or takes nothing and tells the caller once there is room; `net::Conn` then sends the data again, in pieces.
- **Events before answers.** A denied call fails once the journal took its event, and a closed flow counts among its account's until then, so no program makes these events faster than the journal takes them.
- **The link's connections.** Any host can open a TCP connection to the link, so one without a handshake gives way to the next once the link holds its most connections; the rate of handshakes bounds how fast. The link's memory limit holds that many connections, each gathering the largest request, so that no number of them makes it restart. It reads no further a peer that leaves its blocks unread, since closing the connection would punish one that is only slow.

Alternatives rejected:

- **A fixed part for each flow**: small enough for 1,024 flows an account, it is too small for one fast transfer.
- **A limit for each account**: the sum over the accounts stays without bound.

## Consequences

- The memory limit of `net` is several times the shared bytes, since the frames on their way to a driver repeat what their flows hold until it is acknowledged.
- Many slow flows lower the throughput of the others on paths of long delay before anything fails.
