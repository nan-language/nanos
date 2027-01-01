# 0241. Errors with their cause and fixes the link tried

Status: accepted

## Context

Chapter 18 has an error tell what was expected and found, the event behind it, and requests that fix it, each dry-run by the link. A plan fails long after its preview, in the link's tasks, in the runner's health windows or in a delivery, and each handed on a code alone: an agent had to search the tree, the history and the journal for what had changed and for who had changed it.

## Decision

- **Failures travel whole.** What ends a plan gives its failure where the facts are known: code, subject, what was expected and found, the commit or the fault behind it. The runner tells, with the end of a health window, the code of the fault or the reason the instance gave.
- **The link previews each fix after the failure**, for the same session and among its previews, and offers those whose preview passes. It keeps and applies nothing of them, and the request answers once they are tried.
- **Only what a preview can judge is offered.** A plan that went stale, parted from its preview or whose approval expired is offered from the first step it did not commit; an unknown instance or operation in a step, by the nearest names.

Alternatives rejected: reading the reason from the instance's `/live` record after the revert, which a later fault may have replaced; offering fixes without trying them, which sends an agent from one error to the next; offering the plan again after a health window, a missed confirmation, a slow pause or a lost grant, whose preview passes without telling whether the apply would; offering a step without the `--expect` that no longer holds, a precondition only its author can give up.

## Consequences

- A failed request answers later by the time its fixes take to preview.
- A fix holds for the tree it was tried on: a commit made since can make it fail in turn.
