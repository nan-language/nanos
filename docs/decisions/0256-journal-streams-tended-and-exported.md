# 0256. The journal tends its streams and exports them

Status: accepted

## Context

Chapter 17 has each stream of `/journal` keep its entries for a time and within a share of the store, a stream that dropped entries tell of them, the audit chain drop only whole prefixes ending at an anchor, `export` give a range of a stream as a blob, and an anchor precede a power off. The store drops the entries of a stream by itself, at its appends, reads and index flushes, and tells nobody; it knows no anchor, so the audit chain declared no retention and grew for good (ADR 0173). The link derives the origin set of each entry of a stream as it reads it, from its source and its principal, while a blob has the one origin set of the commit that wrote it.

## Decision

- **A look every hour.** A keyed task of `journal` compares, at each start and every hour, the earliest entry each stream keeps with the one the record `/journal/trimmed` names, and appends a `journal.trimmed` for each that moved, in one commit with that record: a drop is told once, over restarts too.
- **The audit chain judged by its anchors.** The same look reads the chain from its first record and has it begin at the last anchor past its age, or at the first one from which on it fits its share. An anchor past its age has only older records before it, those written before the machine knew the time included, which no clock dates. The bytes of the stream come from the store's `count`.
- **An export as a node.** `export` adds its blob to the numbered dir `/journal/exports`, 4 kept for a day, and gives its path. The entries' authors are its origin labels; the link adds, when it shows the blob, what marks the events of each: an instance's ingress labels, the labels the sessions of another principal received.
- **An anchor at rest.** The runner asks `journal` for an anchor through a source of its own once the instances are paused and their checkpoints kept, and before the index flush, waiting 5 s at most. A chain without entry answers that it has none.

Alternatives rejected:

- **The store telling `journal` of each drop:** a full stream drops entries at nearly every append.
- **A bare blob id as the reply of `export`:** whoever holds the id could write the blob anywhere, under its own labels alone.
- **The whole origin set derived by `journal`:** it would read the records `link` keeps of sessions.

## Consequences

- This supersedes ADR 0173 where it let the audit stream grow without trimming and a power off go without an anchor.
- Entries of the audit chain outlive their age until an anchor after them has passed it too.
- The exports take up to 4 times what the largest stream holds, beside the share of `/journal`.
