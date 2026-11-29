# 0179. Agent spending and extractors

Status: accepted

## Context

Chapter 19's agent budgets limit a family's energy, inference tokens and money per UTC day, and chapter 18's session budget limits the inference tokens and money of a principal's sessions. The core counts the energy of a principal's sessions since link last started; `infer`'s servers answer with text alone. Extraction also runs a model `infer` serves, or a bundle as a job.

## Decision

- **Energy.** At each plan, link reads what the core counted for its principal's sessions and keeps, per principal, its UTC day's first reading and its latest; a reading below the latest, the core having restarted its count, keeps the day's energy. A family's energy today is the sum over its principals of latest less first.
- **Tokens and money.** A step `call infer generate(...)` may spend its `max_tokens`, at the price `/sys/config/infer` gives its model, nothing for a model it does not name. A preview sums its steps'; once the plan applies, link charges that to its principal's day and sessions. A preview whose spend would take the sessions past their session budget's `infer_tokens` or `infer_micros` fails with `budget.exhausted`.
- **Agent budgets.** A plan of an agent's family exceeds `energy_mj_per_day`, `tokens_per_day` and `money_per_day` where the family's count today, with what the plan may spend, passes it.
- **Extractors.** `with model.<name>`: link calls `infer`'s `extract` through its own port with the node's content and the schema hash of `<type>`, for at most 60 s, and decodes the construction text returned; the result carries the label `model.<name>` beside the node's. `with <code hash>`: the admitted bundle whose program takes `Untrusted[mem::Bytes]` and returns `<type>` runs as a job of the requester on the node's content, with a deadline of 60 s, and its returned bytes decode as `<type>`; another hash is refused with `taint.extractor-invalid`. An extractor that fails or gives no value of `<type>` fails the extraction with `taint.extract-failed`, naming what it gave.

Alternatives rejected:

- **`infer` charging what its servers spend:** their answers carry no usage.
- **Counting energy from `/live/accounts`:** the account of a session closes with it.

## Consequences

- Tokens are charged at `max_tokens`, not at what a server spent, and `extract` calls charge none.
- Energy spent after a principal's last plan of one day counts toward the next day it plans.
- `egress_bytes_per_day` waits for the egress gate of `net`.
- An extractor runs outside a session: the model receives only the node's content, and the job holds no grant.
