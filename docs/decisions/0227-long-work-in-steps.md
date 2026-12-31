# 0227. Long work of the store in steps between requests

Status: accepted

## Context

A scrub or a collection (`gc`) kept every request waiting until its end, and so did cleaning while space was low. The specification had the cleaner and the scrub run at the `background` class, but they work on the state the sequencer's task alone holds: a task of that class holding it would keep requests waiting whenever anything else ran on its CPU. A scrub walked the trees of the branches' heads: it read shared nodes and pieces once per blob or branch, and never the trees of kept past commits.

## Decision

- **Steps.** The cleaner, a scrub, a collection and the freeing of loose maps each go on by a step of about 256 KiB, or 64 pieces, between two runs of requests. After a step the store rests for as long as it took, so upkeep has half of its time at most, except while free segments run low. Scrubs and collections asked for meanwhile wait for their turn, and are answered at their end.
- **Waking.** The sequencer sleeps until the next index flush, step or end of a draft is due, and without any until a request comes.
- **Scrub by tables.** The item table holds the checksum of each item, and a piece's entry its index in the blobs naming it, so a scrub verifies each record once, by the entry that places it, in the order of the table, whatever names it. Only when it found damage does it walk the trees of the heads, to name the paths.

Alternatives rejected:

- **Walking the trees with the set of nodes seen**: its size follows the volume's.
- **Verifying segments by the checksums of their batches**: it reads dead records and misses an entry naming the wrong place.

## Consequences

- A scrub passes over what is written, freed or moved while it runs, and lasts twice its reading.
- A report has bounds, 256 errors with 16 paths each, and counts the errors beyond.
- The steps of ADR 0144 are of 256 KiB instead of 1 MiB.
