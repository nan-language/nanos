# 0202. Random numbers for drafts and subscriptions

Status: accepted

## Context

Every View reaches the one store, whose `draft_append`, `draft_close` and `unsubscribe` take a number. Counted numbers can be guessed: any instance allowed to write could spoil or take over another's upload, and any instance at all could end the subscriptions through which `policy`, `net` or `link` follow their records. A restarted store counts them again, so a writer that goes on could append to another's draft.

## Decision

The store draws each number at random from 64 bits, so that only those told a number can name what it names, after a restart too.

Alternatives rejected:

- **Checking the View the number was given to**: after a restart, a caller's old number could name its own new draft, and mix the bytes of two files.

## Consequences

- The numbers tell nothing of order or count.
