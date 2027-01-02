# AGENTS.md

## Project

NaN OS is an operating system built for AI agents from the root, from the boot loader and kernel to drivers and user interfaces, rather than AI added on top of a system made for humans. It is written in NaN and targets x86_64.

## Architecture

The repository root is a NaN workspace: each directory holding a `package.nan` is a package, a program when its manifest names an `entry`. `loader` is the boot loader, a UEFI application (`x86_64-uefi`), and `kernel` the kernel (`x86_64-bare`); the libraries they use target `any`. `keyring`, which runs `keys`, is a nanos program (`x86_64-nanos`) built against the kernel's interface file. `nan build` writes each program's image into `.nan/images/<target>/`, and `nan run loader` boots the loader from a FAT volume that also holds every other image, `kernel.elf` and `keyring.nbun` included. Tests are `test` items beside the code they exercise; each of their runs on `x86_64-uefi` or `x86_64-bare` boots QEMU, and on `any` runs on the host.

Only what an agent needs to place a change correctly. The why is in ADRs.

## Layout

| Path | Holds |
| --- | --- |
| `ident/` | The `ident` package: the names, identifiers, addresses, hashes and times of NaN OS records |
| `bootfmt/` | The `bootfmt` package: the boot record with the loader's choice among generations, the handoff record, the kernel image and the generation manifest |
| `acpi/` | The `acpi` package: the ACPI tables NaN OS reads |
| `crypto/` | The `crypto` package: on secret values, ChaCha20-Poly1305, XChaCha20-Poly1305, AES-GCM and AES-SIV sealing and opening, BLAKE3 key derivation, BLAKE2s, SHA-2, X25519, the Noise_IK handshake and Argon2id; the verification of RSA and ECDSA signatures |
| `tls/` | The `tls` package: a TLS 1.3 client that performs no I/O, and the authorities it trusts |
| `tpm/` | The `tpm` package: the TPM 2.0 commands the `tpm-crb` driver sends, and the responses it reads |
| `code/` | The `code` package: the records of bundle files, their code hash and their admission, reading their artefacts with the interfaces and the names of the types they record, and their images with the messages of their protocols, gathering the sources they carry, making a bundle from what a bundle build writes, the `nan` job's request and report, the capability running its toolchain with the file system the toolchain reaches, and the capability reading the running kernel's interface file |
| `admission/` | The `admission` package: the `admission` instance, judging bundles by the steps of admission, and checking them from their sources with the `nan` job's toolchain |
| `os/` | The `os` package: the records instances and the core share, message headers, and the capability kinds `Port`, `Control`, `Instances`, `Live`, `Callers`, `Accounts`, `Meter`, `WallClock` and `Ingress` |
| `runner/` | The `runner` package: instances in their own domains, their intakes, lifecycles, restarts, Envs, ingress labels, the capabilities they keep for their components, checkpoints, dead letters, flight recorders, forks, pauses, replays, hibernations, updates and their probations, jobs with their streams and file views, and the accounts of sessions |
| `supervisor/` | The `supervisor` package: the base instance that starts the others in their order and writes the specifications of the instances programs supervise |
| `devices/` | The `devices` package: the device protocols and `fat`'s, the records of devices and of their bindings, the `drivers` registry and the capability through which the core previews and holds bundles' contributions, the AML evaluator, partition tables, volume views and what each device has done |
| `manager/` | The `manager` package: the `devices` instance, finding the machine's devices, binding their drivers, giving their roles and recording the drivers in the tree, and the sources of the `drivers` entries admitted bundles contribute |
| `drivers/` | The `drivers` package: one module per driver family, each contributing its `drivers` entries, `dma`, the buffers drivers hand their devices, and `vectors`, how they take their interrupts |
| `fat/` | The `fat` package: the boot volume's file system |
| `store/` | The `store` package: the store's engine, its log, index trees, item table, blob cache and keyring, the in-memory volume its tests run on, and in `service/` the `store` instance, its protocol, Views and mappings |
| `net/` | The `net` package: the network stack with its wire formats, address configuration, DNS, TCP and flows, the `Egress` and `Listen` gates, `/sys/config/net`, `/live/net` and the `net` instance |
| `journal/` | The `journal` package: events and the kernel image's kind table, causes and traces, metrics, the audit chain, the streams of `/journal` with their tending and their exports, sources, log capabilities, and the `journal` instance |
| `keys/` | The `keys` package: what the `keys` instance serves, its Env, what the kernel tells it at its start, and the work behind its operations on the machine's keys and the principals' |
| `keyring/` | The `keyring` program: the `keys` instance as the bundle the generation ships |
| `policy/` | The `policy` package: the policy's records, presets, patterns and evaluation, approvals and proposals, the emergency controls' requests, and the `policy` instance |
| `genesis/` | The `genesis` package: a kernel image's genesis record, its base components with their protocols and state schemas, what the artefacts of its build tell of its packages, and the specifications, grants and admission records |
| `generations/` | The `generations` package: the `boot` instance, recording each boot in the boot record, `/sys/boot` and `/live/boot`, its operations on the boot volume, and the health gate |
| `clock/` | The `clock` package: the `clock` instance and its time sources, the network ones queried over NTS |
| `infer/` | The `infer` package: the `infer` instance and the protocol of the servers of its models |
| `power/` | The `power` package: the `power` instance, the power settings and the switch the core carries out |
| `link/` | The `link` package: requests, blocks in canonical rendering and JSON, sessions under their principals' grants, queries, watches, plans with their previews, applies and undos, uploads, request keys, approvals, delegations, extractions and freezes, the primer, the code catalogue and the `link` instance on the serial, vsock, TCP and port transports; in `transcripts/` the link transcripts `tools/transcripts` runs |
| `console/` | The `console` package: the `console` instance, the human's trusted path at the machine for the claim, PINs, decisions and emergency controls, sharing the console UART with the link or dedicated |
| `loader/` | The `loader` package |
| `jobs/` | The jobs a generation ships, one package each |
| `kernel/` | The `kernel` package |
| `tools/` | The `install`, `sandbox`, `toolchain` and `transcripts` scripts, `sandbox.seed`, the seed of the sandbox vendor's key, in `bundler/` the host program making bundle files and generations, and in `client/` the host program computing what a principal's client signs |
| `docs/` | Documentation: the specification in `docs/spec/`, ADRs in `docs/decisions/` |

One row per top-level directory; deeper only where the tree alone would not tell an agent where a change belongs.

## Commands

| Command | Purpose |
| --- | --- |
| `tools/install` | Install the NaN toolchain release the project pins |
| `nan check [<scope>]` | Report errors and incompleteness |
| `nan fmt [<scope>]` | Rewrite files into canonical format |
| `nan test [<scope>]` | Run the tests of a package, module, item or single test |
| `nan build [<scope>]` | Build the images of the scope's programs, applying the final-build rules |
| `tools/sandbox start [<instance>]` | Boot NaN OS under QEMU from a fresh copy of the working tree, its serial console on standard output |
| `tools/sandbox reset [<instance>]` | Delete a sandbox instance |
| `tools/toolchain [<workspace>]` | Build the `nan` job's toolchain from the pinned release's source against the workspace's kernel interface file into its `.nan/images/x86_64-nanos/`, the repository's by default |
| `tools/transcripts [<instance>]` | Boot a fresh sandbox instance and run each link transcript of `link/transcripts/` on its serial console |
| `nan run client -- key\|public <seed file>` | Print the public key of a principal's seed file as an `Array[u8, 32]` construction literal or in checksummed base32, writing a random seed when it is missing |
| `nan run client -- hello\|approve\|freeze <seed file> <operands>` | Print the signature answering a `hello` challenge, deciding an approval or requesting a freeze without session; `nan run client` prints each form's operands |
| `nan run client -- tcp <seed file> <host> <port> <static key> <identity key> <request>...` | Send each request to the link over its TCP transport, after the Noise_IK handshake toward the link's keys, given as the byte literals `/live/security` shows, and print the ready record and each request's blocks |
| `nan run bundler -- key <seed file>` | Print the public key of a builder's seed file, writing a random seed when it is missing |
| `nan run bundler -- bundle <root> <workspace> <interface file> <builder> <seed file> <out> [<vendor> <vendor seed file>]` | Write the bundle file of the bundle build of `root` in `workspace`, carrying its closure's sources, certified by `builder` with the seed's key and signed by `vendor` with its seed's key when given, and print its code hash and blob id |
| `nan run bundler -- genesis <kernel image> <interface file> <keyring bundle> <out>` | Write to the file `out` the genesis record of a development boot of the kernel image, from the `.narts` files beside the image and the `keyring` bundle; `/genesis` on the boot volume |
| `nan run bundler -- generation <n> <kernel image> <interface file> <keyring bundle> <signer> <seed file> <out>` | Write to the directory `out` generation `n` of the kernel image, its interface file and the `keyring` bundle, the `.narts` files of the image and of the bundle lying beside them, with the genesis record of the image and the manifest naming them signed by `signer` with the seed's key, and print the manifest hash; `vendor.sandbox` with `tools/sandbox.seed` signs generations a development loader boots |

Run `nan` from the repository root. A scope is a package, module or item path, a `.nan` file or a `file:line`; omitted at the root, it is the whole workspace.

Design each command for who runs it: agent-facing commands run without interaction, accept a scope where one applies and print only what an agent needs. Agent-facing commands are listed here, human-facing ones in README.md, shared ones in both.

## NaN

NaN OS is written in NaN. Read `nan primer` before writing or reviewing NaN code; `nan primer <topic>` prints one of the topics `low-level`, `kernel`, `concurrency`, `packages`, `contracts` and `components`, and `nan primer tools` the commands and their output. `nan show <path> --api` prints the head, contracts and digest of any item, std included. The specification is at https://nanlang.org/spec/.

Whenever you hit a defect, a wrong or unclear diagnostic or a missing feature in NaN or its toolchain, open an issue with `gh issue create --repo nan-language/nan`, unless `gh issue list --repo nan-language/nan --search "<terms>"` finds it already reported. Give the smallest reproduction, the command and its output, and link the issue in your report.

## Economy

**Context.** Everything committed to this repository is read by every agent that works here later: code, comments, docs, tests, ADRs and this file. Every token that carries no necessary information costs money and dilutes attention on the information that matters. Each kind of knowledge has one home: the **why** in ADRs, the **what** in documentation, the **how** in the code.

**Time.** Every check, run and read costs time. Do each once, at the narrowest scope that proves what you need, and skip anything your change cannot affect.

## Git

Never run a command that alters git history or the remote (commit, amend, rebase, merge, reset, cherry-pick, push, tag, branch deletion) without explicit approval from the user for that specific command. Approval covers one action and never carries over to the next.

## Code

- Follow industry best practice. No over-engineering, no quick fixes.
- The project will grow a lot. Structure it so the next change is easy, not so future features are pre-built. Be smart, not exhaustive.
- Keep the tree, the files and the code organised and clear without being verbose. Code explains the how by itself.
- When the change you are making tips the existing structure into being less maintainable, refactoring is part of that change. Do it now.
- Leave nothing unused: no dead code, no dormant logic, no remnant of a replaced approach. The codebase reflects exactly what it does today.

## Environment

Use and maintain the sandbox defined in this repository to run, observe and test everything, dependencies and data included. Sessions run in parallel: each one, the user's included, starts an isolated instance, so the user can always run the project while agents run theirs. Keep the sandbox working and fast to start and reset.

## Verification

Never guess: run the code in the sandbox and observe. Verify the full behaviour of what you change, including its callers. Never deliver untested work.

## Tests

Write tests that block regressions. Each test costs context, maintenance and pipeline time, so every test must protect a behaviour that matters and run fast; nothing for the sake of coverage.

Lay out tests so one module's or feature's tests run alone through a scoped command. Run only the tests for your change; the full suite belongs to the pipeline.

## Comments

A comment is re-read by every agent that passes through its file and costs context each time. Once the why, the what and the how have their homes, very few comments are legitimate.

- Comment only what cannot be understood from the code itself.
- Describe the code as it is now: no former behaviour, no plans.
- Keep comments within the scope where they appear: a comment inside a function describes only that function; a file-level comment describes only that file. Never reference code or behaviour outside that scope, including as a reason for the local implementation.
- What is in your context is not what is in the code. Never record a decision abandoned along the way, an alternative you considered, or what your change replaced: after replacing A with B, do not comment that A is not used.
- Create, update and delete comments in the same change that alters the code they describe.
- If you hesitate over a comment, leave it out.

## Documentation

Documentation explains the what, in plain human English, structured for a reader. Most work does not need documentation. Add documentation only when the information is important for future readers to understand or use the project; treat every addition, even a word, as a deliberate choice. Create a new document only when that information cannot be covered clearly in an existing one.

- Describe the present state: no history, no plans.
- What is in your context is not what the reader needs. Never document a decision abandoned along the way, an alternative you considered, or what your change replaced: after replacing A with B, document B and never mention A.
- Keep all documentation at one uniform level of detail. What you have just built looms large in your context; do not detail it more than the rest.
- Create, update and delete documentation in the same change that alters what it describes.
- If you hesitate over a sentence, leave it out.

Every document except ADRs is listed here. Read one only when the task needs it.

| Document | Covers |
| --- | --- |
| `docs/spec/` | The NaN OS specification, one chapter per mechanism; `00-charter.md` maps the chapters |
| `docs/sandbox.md` | The sandbox: what an instance runs and how to observe it |
| `roadmap.md` | The tasks, one session each, that implement the specification, first to a system that boots and works |

## ADR

Record every architecturally significant decision (structure, dependencies, interfaces, non-functional trade-offs) in `docs/decisions/NNNN-short-title.md`, NNNN incrementing. An ADR holds the why: exactly what is needed to understand the decision, nothing more.

```markdown
# NNNN. Title

Status: accepted | superseded by NNNN

## Context
## Decision
## Consequences
```

Never edit an accepted ADR beyond its status line; a new ADR supersedes it.

## Skills

Create a skill at `.agents/skills/<name>/SKILL.md` only for a task agents will repeat frequently over the life of the repository and that a written procedure makes faster or safer. Keep it current; delete it when the task disappears.

## AGENTS.md and README.md

You may edit this file only to: refresh the project description when it is no longer accurate (never to add detail); update Architecture and Layout when a change alters them; add, update or remove commands; add, update or remove a documentation entry. Everything else here is owned by the user.

README.md is the landing page for humans: description, installation, usage, commands, in clear sections. Keep it accurate and strictly minimal.
