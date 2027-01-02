# 0263. Entry digests kept at index flushes

Status: accepted

## Context

Chapter 11 gives every node a hash and every commit a root hash, and chapter 12 has each index flush compute the root hash of the branch heads, reusing the digests of the dirs that did not change. The hash of a record follows from its bytes, that of a dir from the hashes of everything below it. A commit that writes a node makes the digests of all the dirs above it stale; an index flush applies the counts of references to value records it gathered from the trees' entries, then writes the trees.

## Decision

- **Digests computed at the flush, kept in the dirs' entries.** A commit clears the digests of the dirs above what it writes. An index flush computes those missing at each head that changed, children first, reading the children of a dir a page at a time, and puts them in the dirs' entries without logging them: a replay of the log clears them again, and the next flush computes them.
- **Before the references are counted.** An entry that gains its digest is an entry replaced, whose references are counted like any other's: the digests come before the counts are applied, and nothing changes the trees between the two.
- **A record's hash kept only when its bytes lie apart.** The entry of a versioned record whose bytes a value record holds keeps the hash computed when it was written. The hash of an inline record is computed from its entry, and that of an unversioned record, which no digest covers, when it is asked.

Alternatives rejected:

- **Digests kept up to date by each commit:** a commit would read all the children of each dir above what it writes.
- **Hashes of every record kept:** 60 bytes more in each entry, to save hashing at most 1 KiB at hand.
- **Digests computed when they are asked only:** a comparison of two versions of a dir would read everything below it, and no commit would have a root hash.

## Consequences

- An index flush reads once all the children of each dir changed since the previous one; the values of records are not read.
- A dir's hash is absent from its node between a commit below it and the next index flush.
- This supersedes, in 0229, the consequence that root hashes read all the children of a dir at once.
