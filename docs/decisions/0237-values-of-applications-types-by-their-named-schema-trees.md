# 0237. Values of applications' types by their named schema trees

Status: accepted

## Context

The link shows, compares, writes and extracts values by their types. It holds the types of the kernel image as code, and knew the others by their size alone: a record an application wrote showed as `vault::Token(24 bytes)`, and no plan could write one. A schema tree gives the shape of a value, but neither the name of its type nor those of the structs and enums inside it, which the canonical rendering writes. NaN's std renders and reads values by a schema tree with such names, and gives none for a type found in a code root.

## Decision

- **Names from declarations.** Admission walks the declaration of each type of the closure, as the API snapshots of its code roots print it, along the type's schema tree, and records with the tree the canonical path of the struct or enum each node was made for.
- **Kept by the store's registry**, by schema hash and canonical path, beside the trees and as long as they: a record outlives the bundle that declared its type. The operation `declared` gives both to a View that reads.
- **Read when met.** A request of the link reads the types of the values it meets, keeps the last ones up to 4 MiB of trees, and drops them with its answer.
- **The link's own types come first** for a write, in the version the kernel image holds, so that a record of an older version is written in the present one.
- **JSON becomes construction text.** A JSON value of an application's type is written as construction text along its schema tree, which std then reads.

Alternatives rejected: naming nodes by looking for the bundle's types of equal subtrees, ambiguous as soon as two types have one shape; reading the names from the bundles at each request, which reads megabytes for a value and loses them with the bundle; a renderer of the link's own, repeating the one of std.

## Consequences

- Inside a value of an application's type, a value of a type with a text form of its own, such as `Moniker`, renders and reads in the form of its encoding, `Moniker(text: "app.mail")`, as in the arguments of a call.
- An event's payload carries a schema hash alone: when several types of the registry share it, it renders without a type's name.
- A type of an admission record written without the names of its nodes renders with its own name alone.
