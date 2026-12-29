# 0196. Headers vouched for in spaces

Status: superseded by 0197

## Context

The work of an isolated instance or job runs under headers the core gave it, and what it sends reaches the core under the header of the task sending it. NaN lets a program run a body under any 32 bytes, so a space could name the cause of another's work, charge another account or set itself a deadline. NaN leaves it to the kernel to tell the headers it gave from the others.

## Decision

- **Tags.** `os::Vouching` puts in each header the core gives an instance, in place of the flags and the sender, which the core knows, the SipHash-2-4 of the other fields and of the instance's slot. The runner draws its key at each boot, and no space learns it. The capabilities the core serves an instance with read the headers of its calls through the instance's `Vouching`.
- **Work of its own.** A header the core did not give names no work: what it sends is the instance's own, of the boot's cause, charged to its account and without deadline.

Alternatives rejected:

- **A table of the works each instance is doing**, to check headers against: a task may outlive the handler call that started it, and only the space would tell that the last one ended.
- **Refusing the call**: a header an earlier boot gave, in a checkpoint or an image, would fail a call its program had every right to make.

## Consequences

- An instance may send under any header it was given, at any time, as a task it started under it could.
- The tag costs one hash of 28 bytes at each crossing.
