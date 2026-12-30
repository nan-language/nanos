# 0207. Lines of branches kept whole

Status: accepted

## Context

A branch reads and shows the commits of its line, found by the branch each commit names and by the forks of its ancestors. A fast-forward moved the target without a trace of the commits it took, so `main` lost the history of each generation's trial, and reads of later commits laid their changes over a tree without the trial's. Deleting a branch cut the line of the branches created from it. The commits of deleted branches stayed under their retention tiers, read by nobody, and an index flush that had to give one of them a tree of its own failed on the missing branch, as did every flush after it.

## Decision

Each commit has one owner, the branch its metadata names, and moves with the line: a fast-forward gives the target the commits it takes, and a deleted branch leaves those that branches created from it need to the one forked last. The commits a deleted branch leaves to none go at the index flush that deletes it.

A list of the stretches a line runs through, kept with each branch, would leave commits untouched, but `main` would gain two stretches with every generation, in a record each index flush writes, and the catalog's format would change.

## Consequences

- The `branch` of a commit can change; the commit record in the log keeps the one it was made on.
- A fast-forward and a deletion cost a catalog write per commit taken over.
- A name is free for another branch as soon as its branch is deleted: no commit of the former remains under it.
