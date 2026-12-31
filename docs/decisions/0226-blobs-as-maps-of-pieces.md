# 0226. Blobs as numbered maps of their pieces

Status: accepted

## Context

The keys of a blob's pieces lay in memory until its upload closed, then in one log record: 50 MB for a blob of 100 GB, more than the store has. Pieces were counted from their blob on, so those of an upload still open at a reboot, or closed and never referenced, stayed on the volume for good. Freeing a blob went in one go, and read the entries of the pieces of every blob after it. An upload lived an hour of the wall clock, so a clock set forward dropped it.

## Decision

- **Maps.** A map, numbered from a counter, lists the pieces of a blob, one catalog entry per piece. Each append of a draft logs the pieces it completes and the keys its map gains, and closing the draft logs the blob the map belongs to. The blob's id is computed as its pieces come, from the chaining values of the subtrees complete so far.
- **Loose maps.** The catalog lists each map that no node's blob has: that of a draft, or of a blob not referenced yet or any more. A mount leaves no draft, so the maps then loose are freed. Every freeing goes 64 pieces at a time, between requests.
- **Drafts.** Their hour is counted by the monotonic clock. Each counts 4 KiB of the drafts' memory beside its bytes, so that empty ones are bounded too, and the one idle longest goes first, open or closed.

Alternatives rejected:

- **A tree of records holding the keys**: the catalog's index is such a tree already.
- **Freeing the pieces of lost drafts at the mount**: the mount of a volume after a large upload would last as long as the upload.

## Consequences

- An equal blob uploaded again writes a map, which is freed once the id shows the blob is held.
- The volume's format 1 changes in place, no release having written it.
- What ADR 0201 says of the bound on drafts holds with these counts.
