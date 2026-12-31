# 0220. Schema trees of bundles in the tree

Status: accepted

## Context

The store's schema registry was empty outside tests: the engine lives in the `store` instance, whose Env, a Send value, cannot hold decoders, function values that are not. A record written under a later version of its type was therefore refused with `schema.unknown`, two changes to different fields of one record conflicted, and no encoded write was checked. For an installed bundle no decoder exists in the kernel at all: its types live in the code roots of its blob, and its decoders in its image. Admission read the trees it compared from the bundle blobs, at several seconds a bundle, and the keyring's state was judged by its hash alone, the kernel image knowing only the types it links.

## Decision

- **`/sys/code/<hash>/types`.** Admission writes beside the admission record the canonical path and schema tree of each type the closure's code roots record outside std, component states included. The genesis record holds the same for the base bundle, the state of `keys` read from the artefacts of the `keyring` bundle.
- **Trees kept by hash.** The store learns the trees of each commit writing such a record and keeps them in its catalog for good, by schema hash. Branches, reverts and removals never take one back: records written under it remain.
- **Decoders by a static registry.** `store` declares the registry `record_decoders`; `link`, which names every record type of the kernel image to render it, contributes their decoders. The sequencer reads the registry as it mounts.
- **A bundle's types by their trees.** The store checks an encoded write of a type it has no decoder for by the tree, which tells the shape and not the predicates; its readers' decoding checks those. It does not merge such records field by field: a merged value is nobody's, and no predicate of it would be checked.
- **One source for schemas.** The updates' judgements, `keeps` and the generation switch read the trees of `/sys/code/<hash>/types`. An update of a checkpointed base component is judged against the base bundle and those the boot record falls back to.
- **Flexible states.** The states of `policy`, `net` and `keys` are declared `flexible`, so that a later generation adding a field to one does not lose the way back.

Alternatives rejected:

- **Running a bundle's decoders in the store:** code of any provenance would run in the shared space beside every record of the machine, and an isolated bundle's could not.
- **Trees supplied with each write:** a writer could name one schema and give another's tree.
- **One dir of types for all bundles:** a revert or a removal would lose trees that records still need.
- **Looking the hash up in `/sys/code` at each unknown schema:** a scan of every bundle for a write that may be refused.
- **std's types too:** they take most of the room and change only with the toolchain; a record of a std type is the kernel image's.

## Consequences

- Supersedes [ADR 0034](0034-the-store-instance.md)'s consequence that the registry knows no kernel type and its decoders' stack bound of 65,536 bytes, and [ADR 0135](0135-rollback-after-probation.md)'s that the base bundle's types count as not flexible.
- A volume keeps the trees of every bundle ever installed, a few KiB each.
- A machine whose `/sys/code` was written before this decision holds no types: its bundles are to be installed again before an update of theirs is judged.
