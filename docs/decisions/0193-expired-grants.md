# 0193. Expired grants

Status: accepted

## Context

Chapter 09 has the core revoke a grant at its expiry, and the grant leave `/sys/grants` in a commit made as `system`; a grant whose parent is not in the tree is not live and leaves it likewise. `link` removes a child at its expiry with the grants it holds, each of which expires at or before the child. When the store mounts, it reports to the core every grant of the tree, those that expired while the machine was off included.

## Decision

- **Removal.** `link` removes expired grants in the sweep that removes expired children, in the same commit: at its start, at each change of `/sys/grants` or `/sys/principals` and at the earliest expiry left, each grant whose expiry passed or whose parent is gone and every grant descending from one, adding a `revoke` audit entry for each.
- **Reports.** The core drops such a grant as it takes the report naming it, before a capability can be minted from it.

Alternative rejected:

- **`supervisor` removing expired grants:** it would remove a child's grants at the same moment as `link`, and holds neither a clock nor a source of events for the audit entries.

## Consequences

- A grant that expires while `link` is stopped stays listed until its next start, and confers nothing meanwhile.
