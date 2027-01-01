# 0239. Defaults of written specifications

Status: accepted

## Context

Chapter 06 gives most fields of an `InstanceSpec` and a `JobSpec` a default, and `InstanceSpec.of` and `JobSpec.of` hold them for the specifications the system makes. A step writes a specification as a construction literal or as JSON, whose decoders know no default of a closed type: every plan had to state every field. `JobSpec` was open for that reason, which gave each field its type's `Default` when it was missing and ignored a misspelt one.

## Decision

- **The link completes what a step writes.** Before decoding a value of type `os::InstanceSpec` or `os::JobSpec`, or of a field of one, the link adds to its text, and to each record it holds, the fields the text leaves out, rendered from the specification `of` gives for the plan's principal. `bundle` and `component` have none, so that a literal without them fails with `schema.invalid`.
- **Both types are closed.** A field neither knows is refused.

Alternatives rejected:

- Open types with a `Default` per nested type: a missing number of a nested record reads 0 rather than the default of the field that holds the record, and a misspelt field passes silently.
- A second type of partial specifications, each field optional: two types to keep alike, and a second name for agents to learn.

## Consequences

- The defaults of `InstanceSpec.of` and `JobSpec.of` are the only ones, for the link and for the components that make specifications.
- The plan's change records and its hash show the completed value, its steps the text as written.
- Supersedes "Defaults by type" of ADR 0121.
