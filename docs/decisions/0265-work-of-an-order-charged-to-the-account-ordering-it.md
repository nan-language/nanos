# 0265. Work of an order charged to the account ordering it

Status: accepted

## Context

Chapter 08 charges a dispatch to the account of the session or instance that caused it, and chapter 14 a preview to its session's account. What a session does through `Control`, a plan's calls and redeliveries, the messages a release or a replay lets go, and the forked runs of a preview, happens in the core, which knows of an order only its cause. A plan also shows what applying it costs, whose CPU time, energy and memory only the forks tell.

## Decision

- **Orders carry their work.** An `os::Order` holds the header of the work giving it, in place of its cause. What the core sends an instance for an order has that header's cause and account, no sender and no deadline (`Header.ordered`), so its handling is folded into the account of the session that gave the order (ADR 0092).
- **Forks run as their instance and are paid by the order.** A fork runs in its instance's share, as the run it foretells would, on an account of its own, closed with it. Its CPU time is folded into the account of the order at its end.
- **Forks draw from the pool.** A fork's cell has its instance's limit and is split from the pool, not from the session's cell.
- **A fork tells what it took.** `os::Forked.cost` holds its CPU time, the energy of that time at the CPU's power, and the most its cell was charged. The link sums them: the CPU time and energy of applying are those of the forks, and the change of memory is the growth of a called instance's encoded state, or the charge an activation leaves its instance less the one it finds.

Alternatives rejected:

- Forks running on the session's executor: a session short of energy would see its preview take longer than the apply, and a fork judged by handler limits would be slowed by the session's share rather than by its instance's.
- Forks drawing through the session's cell: the core would draw through an allocator that the session's end closes, and a fork would trap on a limit that the apply does not have.
- Measuring memory in the called instance after its message: a cell counts chunks of 64 KiB, which hide the growth of a small state.

## Consequences

- A session's `cpu_ms` and `energy_mj` budgets count what its calls and previews make the core run.
- A fork whose session closed before it ended is charged to no account.
- A step whose effects are declared, as a call to an installed program, adds nothing to the costs of its plan.
- Costs differ between two previews of one plan, whose hash leaves them out.
