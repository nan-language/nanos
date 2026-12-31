# 0232. Secrets opened through the reader's View

Status: accepted

## Context

A View with `secret-read` held in an isolated space reads the plaintext of secret records, `keys` opening their envelopes. Opening one takes the envelope, the hash of the schema it was sealed under, the seed of its keyring slot, which `store` holds, and the keyring master key, which never leaves `keys`. No instance of the shared space, `store` among them, may open one.

## Decision

- **The View has `keys` open what it reads.** The core gives the Views it mints for an instance in an isolated space from a grant with `secret-read` a port to `keys` that carries `open_secret` alone. The View's own code asks `keys` for each secret record a `get` or a `scan` gives, with itself, the path and the commit as arguments.
- **`keys` reads the record itself, through the reader's View.** `store` answers `sealed(view, reader, path, at)` to the View of `/state/keys`, which `keys` alone holds, and to a reader with `secret-read`: the node with its envelope, the schema's hash and the seed, from one read.
- **The right gives nothing in the shared space.** The core drops it from the Views of the instances there.
- **No grant kind for keys.** Genesis wires the uses of the machine's keys to the base instances the specification names, so `Object.Key`, which gave an installed instance nothing, goes.

Alternatives rejected:

- **The reader passing the envelope and its secret id**: `keys` would open an envelope found elsewhere, as in an exported copy, for a reader whose View does not cover the record.
- **`store` having `keys` open the record**: `store` would hold the plaintext and a right to open.
- **The seed or the node key given to the reader**: a reader keeping it would open the record after its erasure.
- **An instance with `secret-read` placed in an isolated space of itself**: its placement would depend on its grants, which `link` and `admission` do not read when they compute it.

## Consequences

- Reading a secret record takes a call to `keys` and a second read of the store; a scan takes them for each secret record it gives.
- The plaintext crosses the core as a message between two isolated spaces; no instance of the shared space gets it.
- The consequence of decision 0058 that nothing opens an envelope no longer holds.
