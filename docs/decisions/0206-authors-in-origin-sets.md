# 0206. Authors in origin sets

Status: accepted

## Context

Chapter 19 envelopes content whose author is another principal than the reader's family as well as content of an outside origin. The origin set of a node told the outside origins alone. The author of a value was the principal of its last commit, which a reader finds only by reading that commit, which history thinning drops, and which hides the authors before it when a field write, a merge or an append mixes several.

## Decision

- **The author is a label of the origin set.** `store` stamps `principal.<principal>` on each commit but `system`'s, beside the labels its writer supplies. Sets already join where content does, so a node names every author whose text it may hold, and an envelope's labels are the set's.
- **A reader drops its kin.** What marks content to a principal is the set without the authors that are the principal, its ancestors or its descendants. `owner` is nobody's ancestor: its text taints an agent's session as `principal.owner`, which a rule reads as tainted input.
- **A value without text needs an outside label.** Numbers, times, booleans and variants alone cannot carry instructions, and marking each setting another principal wrote would taint every session.
- **A set is bounded** at 64 labels and 2 KiB, since a catalog entry holds at most 4 KiB, keeping those of the first contributors; `link` keeps what each principal's sessions received in records of `/state`, which outlive its restarts.

## Consequences

- The verdict on a node needs its entry alone.
- Text that several principals edit in turn keeps the labels of all of them.
- Commits of `system` carry no author, so instances acting for it are trusted through their ingress labels only.
