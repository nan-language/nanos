# 0186. Causes opened by `net`

Status: accepted

## Context

Chapter 17 gives each connection `net` accepts a cause of its own, of kind `connection` and principal `inst.net`, whose record `journal` appends to `/journal/traces`; the packets of the flow, its closing and a denial it meets carry it. The core numbers the causes of a boot, and only its rings record them. `net` accepts a connection in a handler, which cannot wait.

## Decision

- **One count.** `journal::Causes` holds the count of the causes opened in a boot and the principal each acted for; the core's rings and every opener share it.
- **Opener.** `journal::Opener` is a capability: `open` takes the next cause for the principal it was minted for, and `record` leaves its record, with its kind, subject and time, among the 1,024 the core's backlog holds until `journal` drains it. Neither waits. The core mints one, for `net` acting for `inst.net`.
- **Taken when read.** `net` opens the cause as the listener's holder accepts the connection, not when the peer sends its first segment, so that a flood of connections nobody accepts opens none.

## Consequences

- `link` can open the causes of its requests through an opener of its own.
- A record is lost when 1,024 wait for a `journal` that does not run; its cause still names the connection in every other record.
