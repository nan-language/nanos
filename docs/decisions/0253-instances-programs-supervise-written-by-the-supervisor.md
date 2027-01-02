# 0253. Instances that programs supervise, written by the supervisor

Status: accepted

## Context

Chapter 9 gives an instance a capability over the instances an `Instance` grant covers, and has what it specifies written in its name. `Control`, the only such capability, sends orders to the runner through a channel of the core. It cannot cross into an isolated space, where every agent's bundle runs, so a program with such a grant did not start there. An instance a program created through it was known to the runner alone: a reboot lost it, no plan could see or change it, and the grants it was given had no record.

## Decision

- **Bundles hold `Instances`, a capability kind of its own, and `Control` stays with the components of the kernel image.** The runner mints one or the other from the same grant, by where the component comes from.
- **`supervisor` serves `Instances`** through the protocol `Supervising`. It judges each request by the grant the capability was minted from and writes what a program specifies to the tree, as that program's commit. The reconciling pass then brings the instance there, as it does for a plan.
- **One request writes one commit:** the specification, its configuration record, and a grant for each Env field the program confers authority on. The transaction names the last change of all specifications and grants as read, so that another commit has the request judged again.
- **A program tells the authority a field needs, not a grant's number.** `supervisor` finds the grant it is made from, keeps the one a field has when it confers the same, and takes back those no longer named.
- **The memory limit a program gives falls to the budget of the grant the capability was minted from.** The runner holds it as a claim until the creation or the change takes it.

Alternatives rejected:

- **`Control` crossing into isolated spaces, the runner relaying its orders:** instances would still exist in the runner alone.
- **One kind for both, its state telling which:** each operation would have two meanings, and the runner's orders would keep arms no bundle may reach.
- **Programs writing `/sys/instances` and `/sys/grants` through a View:** the store would have to judge specifications, and a grant's number would be given by each writer.
- **`link` applying a plan for the program:** it would need a session, and its rules on approval are about what a principal asks for, not what an instance was given the authority to do.

## Consequences

- Each request reads every grant of the tree, and two programs specifying at once have one of them judged again, up to eight times.
- The audit chain names the program, `inst.<moniker>`, as the one who gave and took back these grants.
- After a reboot the limit of an instance falls to the grant of the principal it acts for, as for every instance: the claim of its creation is not kept.
