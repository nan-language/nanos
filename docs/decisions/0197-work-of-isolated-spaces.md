# 0197. Work of isolated spaces

Status: accepted

## Context

The work of an isolated instance or job runs under headers the core gave it, and what it sends reaches the core under the header of the task sending it. NaN lets a program run a body under any 32 bytes, so a space could name the cause of another's work, charge another account or set itself a deadline. NaN leaves it to the kernel to tell the headers it gave from the others. Some of a space's work has no header at all: NaN gives a job's `main` none, and serves the lines it logs under the header of the task driving the space.

## Decision

- **Tags.** `os::Vouching` puts in each header the core gives an instance, in place of the flags and the sender, which the core knows, the SipHash-2-4 of the other fields and of the instance's slot. The runner draws its key at each boot, and no space learns it.
- **Work of its own.** What an instance sends without a header the core gave it is its own work: of the `start` cause of its incarnation, charged to its account and without deadline.
- **Attribution.** The capabilities the core serves an instance with read the work of its calls through its `os::Attribution`. They outlive its incarnations, so it holds the start cause in a cell the driver writes at each start.

Alternatives rejected:

- **A table of the works each instance is doing**, to check headers against: a task may outlive the handler call that started it, and only the space would tell that the last one ended.
- **Refusing a call without a header the core gave**: one an earlier boot gave, in a checkpoint or an image, would fail a call its program had every right to make.
- **The boot's cause for an instance's own work**: `why` and the principal of a line or a flow would name the system for what a program did.

## Consequences

- An instance may send under any header it was given, at any time, as a task it started under it could.
- The tag costs one hash of 28 bytes at each crossing.
