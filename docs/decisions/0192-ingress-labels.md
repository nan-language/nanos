# 0192. Ingress labels

Status: accepted

## Context

Chapter 19 marks what an instance writes with the origin labels of the data its capabilities brought in since its specification was created. `net`, `infer` and `link` each bring in such data, the store stamps commits from the writer's View, and `link` renders events by their source's labels. An instance's own code cannot be trusted to report what it read.

## Decision

- **One set per instance.** The runner mints an `Ingress` capability on the set of labels of each instance. The gates it mints for the instance hold it, the instance's Views stamp its labels on each commit, and `Callers` gives it to the instances answering a call. An instance's Env holds none, but `net`'s, whose drivers give it data.
- **Before the data.** The label is gained before the data can reach the instance: at its first request to receive from a flow, before a model's answer returns, before a block of a session it opened leaves. No commit can thus hold data without its label.
- **Kept beside the state.** The runner writes the record `labels` of `/state/<moniker>` when the set grows, and gives the set what the record holds before the instance's first incarnation of a boot.
- **Bounded.** A set holds the first 64 labels gained: one that is full still marks everything its instance writes.
- **Copies.** A plan's commits carry, beside its session's taint, the origin sets of what its steps copy.

## Consequences

- An instance that read from a host once marks all it writes afterwards, for as long as its `/state` subtree lives.
- A label gained just before the machine stops may be missing from `labels`, while the commits written with it keep it.
- Each new label of an instance costs a commit.
