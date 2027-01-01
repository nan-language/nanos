# 0238. Genesis records made from artefacts

Status: accepted

## Context

`describe` prints an item as `nan show --api` does (chapter 18), for an agent that has no source at hand: its declaration, documentation and digest. The API snapshots of a package's artefact hold exactly that. An installed bundle carries its artefacts; the kernel image does not, and the 34 MB of artefacts its build leaves beside it are no part of a boot. ADR 0122 left the admission record of the base bundle without packages, digest lines, Env fields, authority summary and toolchain for the same reason, until a generation's genesis record is built from artefacts. The bundler builds the genesis record of a generation; a development boot has no generation, and all the work on NaN OS runs on development boots.

## Decision

- **Interfaces are records of the tree.** `/sys/code/<hash>/api/<package>` holds the items of a package's API snapshots. Admission writes them for the packages of an installed bundle that are neither std's nor the kernel's own, the genesis record gives them for every package of the kernel image and of `keyring`, std included, so that an agent can look up any type its requests meet. They take 2.7 MB. Alternatives rejected: rebuilding declarations from schema trees, which know neither functions, documentation, contracts nor digests; reading the build's artefacts at each boot, ten times as large and in a format only the toolchain writes.
- **One maker, one format.** The bundler makes the genesis record of a kernel image from the image, its interface file and the artefacts beside the image and the `keyring` bundle, and fills what ADR 0122 left empty. For a development boot it writes the file `/genesis`, which the loader passes as it passes a generation's. Alternative rejected: a module of interfaces apart, a second format with its own checks that would still leave the admission record incomplete.
- **A stale record never stops a development boot.** The kernel uses the record passed in `dev` mode only when it names the running image, whose hash the handoff record holds, and falls back on the record its image holds. Outside `dev` mode, the signed manifest names both, and a mismatch halts.
- **The base bundle speaks first.** `describe` looks an item up in the base bundle's interfaces before those of installed bundles, the one admitted last first, and prints an installed bundle's declarations in an envelope, so that a program cannot pass its words for the system's.

## Consequences

- ADR 0122 holds for the record a kernel image carries, which boots without a passed record use.
- The kernel's start keeps the passed record, about 3 MB, in the boot heap for the life of the machine, which serves the restarts of `store`.
- A generation's directory holds a genesis record of about 3 MB.
