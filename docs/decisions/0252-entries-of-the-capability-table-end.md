# 0252. Entries of the kernel's capability table end with what they were made for

Status: accepted

## Context

NaN gives the kernel one capability table of 65,536 entries, and an operation that needs one more traps, which stops the machine. An entry lives until the minter of its root ends: a capability derived from a port or a View as long as its instance, whatever the use it was made for. A keyed task takes one for its outbox, kept after the task ended until another work supersedes its key. The link spawned tasks under the number of a request, a plan or a flow, each Env build minted the capabilities of every grant again, an Env rebuild kept those of the build before, and a driver that stopped answering had `net` ask the runner for a new port four times a second.

## Decision

- **A keyed task whose key is numbered by its work ends with a message to its own component, which supersedes the key.** Keys of fixed tasks, or of slots that are reused, need none.
- **A root entry keeps the capability it gives.** Each holder of a minted View, `Control`, gate, clock or source asks for the one it has per set of rights, so an Env rebuild gives the capabilities of the Env before.
- **A capability narrowed for one call is derived under a revoker that ends with the call**, as is what `get --at` reads through.
- **An instance orders a port for a purpose it numbers**, and the runner gives it the one it has for that purpose, grant and credit, the credit whole again.
- **The clocks of agents' jobs at 1 ms are derived once by the runner.**

Alternatives rejected:

- **A larger table:** NaN fixes its size, and the entries would fill any.
- **A root of its own for each capability:** each takes as many entries, and the component that is to end it would hold linear values across its handlers.
- **Revoking the ports an instance ordered at its next order:** two of its tasks use ports to one driver at once.

## Consequences

- The entries in use follow the instances, sessions, connections and jobs there are, not what the machine has done since its start.
- `Control.port` takes the number of a purpose; two tasks of one instance that order ports to the same target number them apart.
- Every capability a component derives must name the end of its use; NaN tells neither how full the table is nor what fills it.
