# 0233. Console input kept until it is left to the link

Status: accepted

## Context

The console UART has two readers: `console`, on the reserved lane, and `link`, with `read`. A dedicated console's input holds PINs and decisions and must never reach the link. The driver gave input to `read` until the first `read_reserved` told it to keep input for the lane, so what was typed at boot, or within the 100 ms `console` takes to read again after a crash of the driver, went to the link. The driver also gave input to a read whose caller had been cancelled meanwhile, which lost it.

## Decision

- **Kept from the start.** The driver keeps input for the reserved lane from its start, until a `read_reserved` of no bytes leaves it to `read`. `console`, which reads the setting, is the only one to know whether input is the link's.
- **An open answer.** The read that leaves the input is answered only at the lane's next read. A restart of the driver fails it, which tells `console` to leave the input again; the drivers have no other way to tell their holders that they lost what they were told.
- **Given up, given back.** The driver takes input out of its buffer only once the runner tells it that the caller of the read awaits its reply. Reads of `read` wait in order, as its holders do not know of each other; the reserved lane, which `console` alone holds, keeps its latest read.

Alternative rejected:

- **The setting read by the driver:** a driver has no View of `/sys/config`, and would have to follow the claim of the machine as well, on which the default depends.

## Consequences

- A machine whose `console` cannot start takes no request on its serial link.
- On a shared console, what is typed while the driver restarts waits until `console` leaves the input again.
