# 0201. The memory of drafts

Status: accepted

## Context

For an hour after its last bytes, an upload whose client vanished leaves an open draft, and a finished one a closed draft. With a piece or two of their bytes in memory, some thousand uploads within the hour took all the memory of `store`.

## Decision

- **A draft's bytes.** An open draft holds its last piece alone, written once a byte follows it or the draft closes, since a blob of one piece takes its id from its bytes and a longer one from its piece keys. A closed draft holds its blob's id.
- **A bound.** The drafts hold at most 16 MiB not yet written. Beyond it, the one appended to longest ago goes first, as an abandoned upload is before any under way.
- **The end of a draft.** A commit that puts a blob on `main` ends the drafts closed into it. One on another branch ends none: a preview puts the blob on a branch deleted before its plan applies.
- **Shared pieces.** A piece stays while an open draft holds it, even once the blob or the draft that wrote it goes.

Alternatives rejected:

- **An operation that drops a draft**: whoever would call it is the one that is gone.
- **Refusing new drafts at the bound**: abandoned uploads would shut others out for an hour.

## Consequences

- An upload silent while 256 others hold a whole piece each loses its draft, and its next append fails with `store.not-found`.
