# 0217. As many spaces as the instances of a pair need

Status: accepted

## Context

The jobs and instances of a principal and provenance class shared one isolated space (0167). A space has bounds of its own: NaN maps 32 pages for the frames of its links, keeps a table of 256 handles for the capabilities of its worlds, and gives its runtime a heap of 768 MiB in a window of 1 GiB. An instance takes three of those pages, so an agent's eleventh instance could not start, and NaN ends it as it ends a component that fails (nan-language/nan#359): it was reported as an Env that cannot be built. A world whose capabilities find no handle left starts without them, unseen. Instances whose limits add up to more than the heap would exhaust one another's memory.

## Decision

- **A pair has several spaces.** The core places a job or an instance in the first space of its key with room for it, and opens a further one when none has. All bear the pair's label and run for its tenant, so nothing outside the core tells them apart.
- **The core counts the room.** It counts what each job and instance takes of the pages, the handles, the heap and the window, by its link, the wires and grants of its specification, its memory limit and its bundle's image, and gives it back as each leaves. A quarter of the handles stays free for the capabilities that messages carry.
- **What no space holds.** An instance of more capabilities than a space has room for fails with `instance.env-incomplete`, for part of its Env would be missing, and one whose bundle's image is larger than the window's part for images with `place.unavailable`. A memory limit is a bound, not a promise: one larger than the heap runs alone in a space and lends it no frames it cannot draw.

Alternatives rejected:

- **A space per instance:** each pays 16 MiB, its tables and a copy of its bundle, where ten can share them.
- **Refusing the eleventh instance:** the bound is NaN's, and spaces of one pair isolate nothing from each other that one space would not.

## Consequences

- Two instances of a pair may run in different spaces, each with a copy of their bundle and a `code.loaded` event of its own.
- The bounds of NaN's spaces are written into the core, which must follow them until nan-language/nan#359 lets it ask.
- Replaces "One space per key" of 0167.
