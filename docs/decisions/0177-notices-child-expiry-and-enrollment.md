# 0177. Notices, child expiry and enrollment

Status: accepted

## Context

Chapter 20 has the console show critical events, and chapter 09 removes a child principal at its expiry, at its delegator's removal and at the revocation of its delegator's key, with its own children, grants and sessions. Chapter 19 lets a principal holding a `Principals` grant with `enroll` enroll under its prefix. `journal` cannot name the console's protocol; `keys` does not know who calls `enroll`, and a `call` step reaches `keys` only through a grant covering its `enroll`.

## Decision

- **Notices.** A dedicated console subscribes to `/journal/events` from its start and prints each critical event appended, a line naming its kind, source, principal and time. A shared console prints none.
- **Child expiry.** `link` removes children: at its start and at each child's expiry, a keyed task removes in one commit, as the link, each child whose expiry passed or whose delegator has no record or no key, with its own children and the grants they hold, adding a `revoke` audit entry for each, then arms a timer for the next expiry. The sessions of a removed child end as its grants go.
- **Enrollment.** A `call keys enroll(...)` step is allowed when its principal may call the operation, or when it holds a live `Principals` grant with `enroll` whose prefix names the principal the call's message enrolls.

Alternatives rejected:

- **`journal` calling `show`:** its package would depend on `console`'s.
- **`supervisor` removing children:** it holds no source of events for the audit entries, and `link` already reads the principals and grants it would remove.

## Consequences

- A child removed while `link` is stopped goes at its next start.
