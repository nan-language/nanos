# 0189. Network time over NTS

Status: accepted

## Context

Chapter 20 has `clock` read network time sources that are Network Time Security servers (RFC 8915): a key establishment over TLS 1.3, then NTPv4 requests and answers sealed with AES-SIV. Chapter 16 leaves TLS to a library its clients link. The time read decides expiries, so it must come from a server proven to be the one configured, and a machine may start with a clock too wrong to judge a certificate's dates.

## Decision

- **Packages.** `tls` is a TLS 1.3 client that performs no I/O: its caller moves the bytes. `crypto` holds the primitives it and NTS need. `clock` holds NTS, NTPv4 and the polling, one keyed task per source, whose reports the instance alone turns into corrections.
- **Profile.** The client offers X25519, `TLS_AES_128_GCM_SHA256` and `TLS_CHACHA20_POLY1305_SHA256`, and accepts signatures by RSA-PSS, ECDSA on P-256 and P-384, and Ed25519. It resumes no session and presents no certificate.
- **Authorities.** It trusts 16 roots of the Mozilla program, those of the authorities issuing most public certificates, held as names and keys in the image, and those the owner configures. It checks no revocation.
- **Dates.** A certificate is out of its validity only when the time is, by more than its uncertainty. A machine that knows no time accepts any date, and a source's first reading makes the dates count.
- **Certainty decides.** A reading is followed only when it is more certain than the time kept, so that several sources never fight and a slow path never worsens the time.

## Consequences

- A root's removal from the program takes a new kernel image.
- A machine that knows no time trusts an expired certificate of a configured source, whose key may have leaked.
- Another client of TLS links `tls`, giving it a protocol name and authorities.
