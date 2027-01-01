# 0248. The messages of protocols in the tree

Status: accepted

## Context

To plan a call, `link` needs the schema of the protocol its instance serves: the operations, their classes and the types of their parameters and replies. It asked the runner, which made the schemas of the kernel image's components and learned a bundle's from its first running incarnation. So a call failed with `request.unknown-name` when its instance had never run, was created by the same plan, or was given by it a version whose protocol has the operation called. The core also kept a copy of each bundle's schema in its own memory.

Chapter 14 previews a plan on a branch of the tree, where each step finds what the steps before it wrote. What an instance runs is there: its specification names a bundle and a component. Only the schema was not.

## Decision

- **Admission records the schema of each protocol the components of a bundle serve**, as the bundle's image tells it, in `/sys/code/<hash>/protocols` by the protocol's canonical path. The genesis record gives those of the base components.
- **`link` reads the schema by the specification on the preview branch.** The runner tells the bundle and the component of an instance that has no specification in the tree, one that another instance created, and no schema.

Alternatives rejected:

- **Loading the bundle at the preview to ask its component**: a preview would run code to learn what its image states.
- **The schemas in the admission record, or in `types`**: sessions read that record, and every wiring check decodes it. The schema of `store` alone takes 300 KB.
- **Keying the records by component**: two components can serve one protocol, and the compatibility of chapter 07 compares protocols, those that ports call included.

## Consequences

- The genesis record of a generation grows by 600 KB, a fifth.
- A component of the kernel image that no instance runs yet can be called in the plan that creates its instance.
- Once code roots hold the schemas of the protocols that ports call ([nan-language/nan#368](https://github.com/nan-language/nan/issues/368)), the same dir takes them, and wires can be judged by types that accept one another.
