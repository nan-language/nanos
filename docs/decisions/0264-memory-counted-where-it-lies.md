# 0264. Memory counted where it lies

Status: accepted

## Context

Chapter 05 gave the frame allocator 16 bytes of metadata per 64 KiB of memory, each CPU a few zeroed frames for page tables, and each sender an intake cell, split from its own, holding the encodings of its waiting messages; the memory summary has a count for the first and the last. In NaN a frame is an owned value: a free frame is an entry of a list, and nothing is looked up by a frame's address. Only the memory keeper makes page tables, when a space starts. The code that makes a message draws its encoding, from its own cell, and the message moves to the queue of the instance's driver without a copy.

## Decision

- **No frame metadata.** The records of the free frames lie in the core pool and count with it; the summary has no count of them.
- **Frames zeroed as they are given.** The keeper clears a frame when it becomes a page table.
- **Waiting encodings counted, not celled.** The driver of each instance publishes the bytes of the encodings in its queue with its length, and `intakes` is their sum, which leaves `accounts`.

Alternatives rejected:

- **An intake cell for each sender:** every encoding would be copied into it, for a bound the sender's own limit and the port's credits already give.
- **Counting `intakes` at the sends:** a counter shared by every port of the machine, changed twice for each message.

## Consequences

- An encoding drawn on behalf of an isolated space lies in its pool outside any instance's cell, and `intakes` takes it from `accounts` all the same: the summary still sums to RAM.
- This supersedes, in 0078, the consequence that `frame_metadata` and `intakes` are 0.
