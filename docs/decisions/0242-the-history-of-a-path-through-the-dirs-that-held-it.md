# 0242. The history of a path through the dirs that held it

Status: accepted

## Context

The catalog indexes the nodes each commit changed by their key: the id of the dir holding the node, and its name. A dir made again after its deletion has a new id, and a deletion is one change, of the dir alone. The history of a path below such a dir therefore began where the dir was last made, and told neither the changes before nor the deletion.

## Decision

Beside the change of a node, the catalog holds a **turn** for each commit that made a dir or took a node away, under the same key and with no value. The history of a path resolves it as the branch's head stands, lists the changes of the node it names, back to the latest turn of any dir on the way, and resolves the path again as it stood before that turn. A turn that took the node away with a dir above it is listed as a commit of the path.

Alternatives rejected:

- **Path changes keyed by the text of the path**: each key would repeat the names of every dir above the node, in the largest index of the catalog.
- **One path change per node of a deleted dir**: a deletion would write as many entries as the dir held nodes.
- **Reading every change of each dir above**: a dir changes with each change below it, so the history of one node would read those of its whole subtree.

## Consequences

- A turn goes with the path changes of its commit when that is thinned; the history of the commits past that point compares retained snapshots, which needs no turn.
- A commit that makes or deletes a dir writes one more catalog entry per such dir.
