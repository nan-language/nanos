# 0176. Delegation, proposals, extraction and inference

Status: accepted

## Context

Chapter 09 has `delegate` create a child principal in one commit with its key pair, its session grant, its inbox and the grants it is given. Chapter 19 has `call policy propose(candidate)` create an approval of kind `policy` that the owner accepts by signing the candidate, and `extract <path> as <type>` turn a node's content into a typed value that renders untainted while its family's bits from each origin stay within `Policy.extraction_bits` an hour. Chapter 20 has `infer` serve the models `/sys/config/infer` names, each through an instance implementing its `Infer` protocol. An operation's handler does not know the principal or session of its caller; `keys` issues key pairs and keeps no copy of their seeds.

## Decision

- **Delegation in the link.** `link` names the child, has `keys` issue its pair, and commits acting for the delegator in its session: the child's principal record, its inbox, its session grant descending from the delegator's session grant, the grant writing its inbox descending from the delegator's grant covering it, and the grants of the delegation. The holder of these grants is written in the same commit, so they are checked by their lineage alone: a parent the delegator holds, within which they lie. Each grant carries the child's expiry, bounded by the delegator's.
- **Agents' enrollment.** A `grant` step conferring `enroll` on a principal of an agent's family fails with `policy.agent-enroll`.
- **Proposals through the link.** `link` answers `call policy propose(<candidate>)` itself and calls `propose` with the session's principal and session. `policy` checks the candidate's validity without its signature, records an approval of kind `policy` whose plan hash is the candidate's hash and whose facts are the rules it adds, removes and changes, and ends it `allowed` when it accepts a record of that policy.
- **`infer` as a relay.** `infer` keeps no state: it holds a port to the server of each model its configuration names, wired under the server's moniker, and passes each `generate` and `extract` to it from a keyed task.
- **Extraction by the link's decoders.** `link` reads the node through its View and decodes it with the decoder of the type it holds, the capacity coming from the type's schema tree. Its state keeps the ledger of the bits each family extracted from each label in the last hour, and of its untainted results.
- **The rule of two and budgets at the preview.** `link` marks the subjects of a plan of an agent's family: the rule of two from the session's taint or the family's untainted results of the last hour, a sensitive node among the plan's reads, and a point of no return or an `Egress` grant among its steps; `no_return_per_hour` from the points of no return of the family's plans it keeps that applied in the last hour.

Alternatives rejected:

- **`policy` reading the caller's principal from the message header:** a component sees no header.
- **Extractors other than the link's decoders now:** `infer` serves no model on a sandbox machine, and a job extractor needs a job entry taking `Untrusted[mem::Bytes]`.

## Consequences

- A child's records and grants stay at its expiry, its grants then no longer live.
- Enrolling takes a grant letting the principal call `keys`'s `enroll`; a `Principals` grant with `enroll` does not suffice.
- A proposal's facts do not list the asks of the last 30 days it decides otherwise, nor its rules matching no recorded subject.
- `extract ... with <extractor>` fails with `taint.extractor-invalid`.
- Sensitive content rendered to a session does not count toward the rule of two, and of the agent budgets only `no_return_per_hour` is counted.
- `infer` charges no tokens or money to its callers, and a model added to its configuration needs its server wired in `infer`'s specification.
