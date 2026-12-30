# 0199. Lost connections of the link

Status: accepted

## Context

A client whose machine sleeps or changes networks closes nothing. `net` ends its flow once data sent on it stays unacknowledged for 120 s, but `link` sends nothing to an idle client: the connection kept one of the 64, and its session stayed connected, so the client could not resume it. RFC 9293 §3.8.4 leaves keepalives to the user of each connection, and chapter 16 has `net` send none.

## Decision

- **An empty transport message keeps a TCP connection alive.** `link` sends one every 60 s when no block waits. The Noise framing allows it, it adds no byte to the link's stream, and `net` needs no option.
- **A resume takes a connected session.** `hello --resume` names any session of its principal. One on another connection leaves it as if that connection were lost: `link` closes it, so its other sessions detach and its unfinished `put` fails. The serial connection cannot be lost and stays open. The session takes the transport and path of its new connection, from which plans compute what they cut.

## Consequences

- The connection of a client that is gone is lost within 3 min, and its sessions end 10 min later unless resumed.
- A client resumes at once, whether or not the link knows its connection to be lost.
- A client must accept transport messages that carry nothing.
- Clients holding the same key can take a session from each other.
- vsock needs no such message: the host's kernel resets the connections of a process that ends.
