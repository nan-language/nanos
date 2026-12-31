# 0225. `Restore` writes bring nodes back as a commit left them

Status: accepted

## Context

A revert wrote back the values the nodes a commit changed had before. Deleting or replacing a dir is one change of one node, so its undo brought back an empty dir. The store holds no key to encrypt a secret record's former value with, so the undo of a changed secret failed. Writing a former declaration back started the numbering of a stream or numbered dir again, or was refused for the later changes below it.

## Decision

A write `Restore { path, from }` brings a node back as the retained commit `from` left it. It copies the entries of the dir and of the dirs below it, which name the same values, and keeps the ids of secrets, whose envelopes stay as they are. A dir or stream the branch still holds takes its former declaration alone, with its children, entries and numbering as they stand. A revert gives this write for a dir the branch no longer holds and for a secret record, a dry one too, so that the inverse of a plan's commit is a step like any other.

Alternatives rejected:

- **One write per node of a deleted dir**: the undo of one deletion would show and check as many writes as the dir held nodes, and none could stand for a secret record.

## Consequences

- A stream that no branch's head reached any more comes back without its entries.
- A `Restore` in a plan that waits fails with `store.thinned` once `from` is thinned.
- A `Restore` counts no bytes against a grant's budget: it adds none to the volume but its entries'.
