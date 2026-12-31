# 0224. Retention by boundaries between tiers, and a list of what is due

Status: accepted

## Context

An index flush looked at every retained commit, every request key and every node with an expiry, and built a tree again for each kept commit read through a thinned one, so its cost grew with the history instead of what changed: on the emulated CPU every request waited 2 to 5 s for it. What nobody wrote was not looked at: expired nodes stayed after a reboot and on other branches, streams without appends kept entries past their age, and the request keys of ended sessions stayed for good.

## Decision

- **Boundaries.** Between two tiers of the retention lies a boundary, an age. An index flush lets the commits that reached it cross it, in number order, each looked at once per boundary. A flush commit that crosses takes over the commits its branch left there, and the flush commit before it when the tier beyond keeps none or both lie in one of its intervals. At most twice the commits made since the last index flush cross at once, or 1,024 when they are fewer.
- **Flush commits.** The latest recorded commit of each branch gets the tree an index flush writes. A commit goes only once a later flush commit took it over, so no commit is read through a thinned one and no tree is built again.
- **What is due.** The catalog lists under its time each node that expires, each stream whose oldest entries grow too old and each request key to forget. An index flush, and a read before it answers, visits those whose time has come and nothing else.
- **Request keys.** The store bounds them itself: the latest 1,024 of a session, or of a principal's commits no session makes, for 90 days.
- **Changed index nodes.** Their memory has bounds beside those of the log: an index flush is due at 8 MiB, and a transaction waits for one at 16 MiB.

Alternatives rejected:

- **Keeping what thinning needs of each commit in memory**: it grows with the history.
- **Moving path changes to the commit that takes over**: a write per path at each thinning; a reader of a path's history finds the retained commit after each change instead.
- **Recording the head when an unrecorded commit made it**: the history would show commits of unversioned nodes.
- **Reading the number of keys to keep from `PlanConfig`**: the store would depend on a record of `link`.

## Consequences

- For want of space, commits go by whole intervals between flush commits.
- After a mount, the commits cross the boundaries again from the oldest on, over some index flushes.
- `PlanConfig.key_results` concerns the results `link` keeps, no longer the store.
- What ADR 0033 decides of the trees thinning gives kept commits and of request entries no longer holds.
