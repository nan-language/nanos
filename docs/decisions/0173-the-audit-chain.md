# 0173. The audit chain

Status: accepted

## Context

Chapter 17 has base instances add hash-chained entries to `/journal/audit` through `journal`'s `audit`, the first linking to the genesis record's blob id, and `journal` anchor them with signatures by the audit key it reaches through a `KeyUse` of purpose `anchor`, check the chain from its latest anchor at its start, and publish `audit` and `audit_key` in `/live/security`; the `scrub` job checks the whole retained chain. The audit key lives only in `keys`, which runs alone in its isolated space and emits its events through a `journal::Source`, so `keys` depended on `journal` and `journal` could not name `keys`'s protocol. Every instance holds a `journal::Source` naming it; only base instances may extend the chain. Stream entries of `/journal` have one type per stream.

## Decision

- **Keys below the journal.** `keys` no longer depends on `journal`: the Env of the `keys` instance and the emission of `policy.owner-mismatch` live in the `keyring` program, and `keys` holds only the protocol, its records and the work behind its operations. `journal` reaches `keys` through a port.
- **Anchors.** `keys` serves the `anchor` purpose as two operations masked to `journal`: `audit_key`, the public half, and `anchor`, signing the hash of kind `anchor` of a `keys::Anchored`, the anchor without its signature.
- **Records.** `/journal/audit` holds `AuditRecord`s, each an entry or an anchor, and its declaration trims nothing.
- **Order and durability.** `journal` takes each `audit` request into one queue and appends what waits as one append after the chain's end, numbering and linking the entries as it builds the append; it answers each request with its number once the append committed, and moves the chain's end only then.
- **Anchoring.** An anchor follows `anchor_delay_s` after the first unanchored entry, retried after a second while `keys` signs none; an `anchor` request anchors at once and answers once every entry taken is anchored.
- **Start check.** At its start `journal` reads the stream back to its latest anchor and the entry it covers, checks each link from there and the anchor's signature by the key it names, then asks `keys` for the audit key, which must be that key or one a `key` entry introduced, and publishes its part of `/live/security`; a failure emits `journal.audit-broken`.
- **Reach.** A base instance adds entries and asks for anchors through its `journal::Source`, as requests `journal` refuses from a source of another moniker; `keys` in its isolated space does so through its kernel. `link` adds the entries of what its plans commit, admission records included, and of its delegations, `keys` the `key` entries, `policy` the `approval` entries, `console` the `freeze` entries, and `boot` the `claim` entries.
- **Scrub.** The `scrub` job reports the first record breaking the chain as an error of the stream kind in its `ScrubReport`, at that record's number in the chain, checking from the first retained record's own link.

Alternatives rejected:

- **The anchor signed by a hash `keys` takes:** a `KeyUse` takes its purpose's record, never arbitrary bytes.
- **Moving `journal::Source` below `keys`:** every package emitting events would change for one dependency.

## Consequences

- The audit stream grows without trimming, and no anchor is taken before a power off or a reboot.
- A chain started after a generation switch links its first entry to that generation's genesis record, which only the start check of an unanchored chain compares.
