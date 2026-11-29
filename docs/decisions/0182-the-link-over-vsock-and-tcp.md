# 0182. The link over vsock and TCP

Status: accepted

## Context

Chapters 16 and 18 have `link` accept vsock and TCP connections on port 7710 through its `Listen` grant, a TCP connection running Noise_IK_25519_ChaChaPoly_BLAKE2s before any link byte, with `keys` holding the link key and answering message 1. NaN's `core::crypto` gives Ed25519 alone; the `crypto` package had BLAKE3, XChaCha20-Poly1305 and Argon2id.

## Decision

- **Cryptography.** `crypto` adds X25519 on ten unsigned limbs of 26 and 25 bits in `core::Secret[u64]`, a difference computed as `a + 4p − b` so no limb goes below zero; BLAKE2s with HMAC and Noise's HKDF; ChaCha20-Poly1305 of RFC 8439, sharing XChaCha20-Poly1305's stream; SHA-512, for the X25519 key a client derives from its Ed25519 seed; and the states of the IK handshake, `Initiating` for a client and `Responder` then `Replying` for `keys`.
- **`keys` answers the handshake.** Its operation `handshake` takes message 1 and runs the responder's whole side: on a claimed machine it refuses, with `net.unknown-key`, an initiator key that is the X25519 form of no principal record's key, then signs the handshake hash with the identity key and returns message 2, the initiator's key, the final hash and the two transport keys.
- **Tasks per connection.** One keyed task accepts on the `Listen` gate. Each connection's reading task answers the handshake through `keys` and writes message 2, then opens each transport message with the receiving key it alone holds; the sending key stays in the link's Env, where each block is sealed before its writing task takes it. A 10 s timer ends a connection still without a handshake, and link counts the handshakes of the latest second, overall and per peer address.
- **Bindings.** A TCP connection's binding is the hash of kind `handshake` of the final Noise hash, a `HashValue` being BLAKE3's; `hello <principal>` on TCP opens without a challenge when the X25519 form of the principal's current key, read from `/sys/principals` at that `hello`, is the handshake's initiator key.
- **Paths.** `net` gives each accepted connection its transport and the driver of the device it came through, so a session's path is `link`, that driver and `net`.

## Consequences

- No private key leaves `keys`; transport keys reach `link` in `keys`' reply and in the message the reading task posts.
- A rotation of a principal's key ends no TCP connection; the next `hello` there compares with the new key.
- Every handshake costs five X25519 scalar multiplications in `keys` and one inversion per principal record of a claimed machine.
