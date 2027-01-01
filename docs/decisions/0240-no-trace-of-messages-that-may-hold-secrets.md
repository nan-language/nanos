# 0240. No trace of messages that may hold secrets

Status: accepted

## Context

The runner keeps traces of what instances receive: the hash of each of the last 16 inputs, a recording of the state and of every input while the flight recorder is armed, and the message a crash interrupted as a dead letter. Sessions read them through `history` and in `/state`. `console` receives the PINs typed, `keys` PINs, key material and the values of secret records, and `store` the values that commits make secret. A PIN of 6 digits is found from the hash of its message in a second.

## Decision

- **Three base instances leave no trace of contents.** The headers of the inputs of `console`, `keys` and `store` tell their operation, sender, size and time but no hash, none of the three is ever recorded, and their dead letters hold no message. `os::receives_secrets` names them.

Alternatives rejected:

- Marking secret parameters in protocols and removing those from the traces: the runner handles encodings, and a recording without them would not replay.
- Refusing sessions the traces of these instances: components holding a `Control` read them as well, and `/state` lies on the disk.

## Consequences

- A crash of `console` or `keys` cannot be replayed, and a message that crashed one of the three cannot be redelivered: it fails with `instance.dead-letter-empty`.
- An application that receives secrets guards its own traces: who may read its state may read them.
