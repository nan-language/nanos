# 0175. The console

Status: accepted

## Context

Chapters 19 and 20 make `console` the human's trusted path: it prints the claim and the approvals, takes decisions with a PIN, sets PINs, claims and recovers the machine, and runs the emergency controls, which also arrive from `link` in a session or signed without one. `policy` and `journal` would call its `show`, and `link` its `pin`, `freeze` and the claim. `console` calls `policy`, `keys`, `boot` and the store, so `policy` and `journal`, packages below it, cannot name its protocol. On a shared console, `link` hands it the lines starting `console ` and every other line is a request; the link's blocks and the console's share the UART.

## Decision

- **What it prints unasked.** A dedicated console prints the claim at each boot of an unclaimed machine and each approval pending once, which it follows by subscribing to `/sys/approvals`. A shared console prints only answers to its lines: `console claim` prints the claim with its current code, and `console approvals` the approvals pending.
- **Claim.** `console` draws and keeps the claim code. `link` hands it `hello --claim` with the code, the key and the transport; with presence, or at once in `dev` mode or for `claim <key>` typed at the console, `boot` writes the claim request and `keys` commits the owner's principal record, `/data/owner` and the owner's grant. `policy` follows the owner's record and tells in its summary whether it holds a key, which `/live/status` and the link's ready record show.
- **PINs.** `call console pin(<nonce>)`, which `link` answers itself to give `console` the session's principal, succeeds once the nonce checks; the console reads the PIN twice from its next lines and has `keys` keep it.
- **Freezes.** `console` carries out a freeze in one commit, acting for the session's principal in its session for `freeze` in a session, as `system` for a signed request without session, and as `system` with intent `console` at the console. It then withdraws through `policy` the pending approvals that agents' families asked. Its result is the commit and the number of grants it removed. `supervisor` reads its own configuration when a commit changes it, instead of restarting, and pauses or resumes the intake of every instance but the base ones.

Alternatives rejected:

- **`policy` and `journal` calling `show`:** their packages would depend on `console`'s, which depends on theirs.
- **Unasked output on a shared console:** the console's blocks would interleave with the link's at the times its tasks end.
- **`pin` answering once the PIN is set:** the session's call would stay pending while the human types.

## Consequences

- A shared console shows no claim code until asked, and neither console shows critical events.
- A freeze cancels no job.
- A signed freeze outside a session commits as `system`; its audit entry names the signing principal.
