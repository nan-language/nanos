# 0228. Appends told to subscribers, and what a restart kept from them

Status: accepted

## Context

A subscriber learnt that a stream changed, not which entry came, and read the stream again from where it had come to. After a restart, the store told of the commits history holds; those of unversioned nodes and appends are not in it, and went untold without a sign.

## Decision

- **Additions.** A commit gives, beside its number, the sequence number of the earliest entry it added to each stream. The store tells one `Appended` for each, after the `Changed` naming the other nodes, under the commit's cause. A commit of which a message could not be sent counts as lost, and only once.
- **After a restart.** The core holds, beside the commit each subscription knows of, the last one whose news went out to all. The store tells the recorded commits since, with their paths, and counts those history does not hold in a `Lost`.
- **Before the subscription.** At most the latest 64 recorded commits since the one asked for are told, each by the prefix alone.

Alternatives rejected:

- **Finding which unrecorded commits touched a prefix**: the log holds them only until the next index flush.
- **The additions in `Committed`**: every caller of a commit would receive what only the store's subscriptions use.

## Consequences

- After a restart of the store, a subscriber may read again for commits that did not touch what it follows.
