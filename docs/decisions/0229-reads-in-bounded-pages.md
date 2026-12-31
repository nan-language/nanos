# 0229. Reads in bounded pages, numbered dirs in numeric order

Status: accepted

## Context

Listing, scanning or counting a dir read all its children into memory, and sorted them in a numbered dir, for each page. One read of a stream, of a blob or a mapping could ask for any size, so one caller could take the store to its memory limit, and the machine with it. As of a past commit, counts and scans were refused and listings ignored their page, order and types, and a secret record's envelope came unmarked. Children past their expiry were counted.

## Decision

- **Keys.** The id of a numbered dir has its highest bit set, and the key of a child there holds the length of its name before the name. The index then lists the children in numeric order, and pages and counts are ranges of it, whatever the size of the dir.
- **Pages.** A read gives at most 1,024 children or entries, none after 1 MiB of values, and says where the next one starts; a read of a blob gives 1 MiB, a mapping covers 4 MiB. `View` reads on for the callers that want a whole dir or range.
- **Past commits.** Each read takes an optional commit and goes the same way: the leaves of the flush commit's tree, with the changes of the commits since laid over them.
- **Expiry.** What is due is visited before a read, so that the index's counts are exact.
- **Digests.** A dir's digest covers its children in the order it lists them, so that hashing can go by pages.

Alternatives rejected:

- **Looking up each number in turn**: gaps cost as much as children.
- **Leaving a damaged child out of a scan**: the caller would take the rest for the whole; the scan fails with `store.corrupt`.

## Consequences

- `diff`, `merge`, `revert` and root hashes still read all the children of a changed dir at once.
- A job that reads more than 1 MiB of its input at once gets 1 MiB.
- The volume's format 1 changes in place, no release having written it.
