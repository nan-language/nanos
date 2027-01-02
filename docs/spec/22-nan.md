# Requirements on NaN

This chapter defines the features NaN OS requires of NaN beyond language 1 as the toolchain v0.1.0 implements it. Each requirement states what language 1 provides, what NaN OS requires, the chapters whose rules depend on it, and the issue of the NaN repository that requests it. A rule elsewhere followed by `(requires Nn)`, linked to its entry here, depends on Nn. The identifiers are stable; N18, N51, N53, N64 and N74 are unassigned.

## N1

**Targets for NaN OS.**

- **Language 1:** the targets `x86_64-nanos` and `aarch64-nanos` are reserved (`manifest.reserved-target`, NaN 37 §Reservations). Host entries return `Unit` or `u8` (NaN 27 §Entry). Machine targets reject floats (NaN 24 §Floating point).
- **NaN OS requires:**
  - **Descriptors and platform.** The two descriptors and a `nanos_platform` package. Images are lowered against the support routines the running kernel exports.
  - **Entries.** A component as entry, and the job entry `fn main(take world: nanos::World, take input: I) -> O fails E uses wait`, `I` and `O` implementing `Encode` and `E` implementing `Render`.
  - **Retargeting.** Host programs and libraries build for the nanos targets.
  - **Code.** Floats and `core::simd` are allowed.
  - **Memory.** Stacks the runtime grows for code without stack bounds, and nanos images whose boot heap is smaller than the 16 MiB of the machine targets.
  - **Interfaces.** The std interfaces `Resume`, `Pressure`, `Health` and `Suspend`.
- **Chapters:** [00](00-charter.md), [01](01-machines.md), [05](05-memory.md), [06](06-execution.md), [09](09-authority.md), [10](10-code.md), [11](11-store.md).
- **Issue:** [nan-language/nan#4](https://github.com/nan-language/nan/issues/4).

## N2

**Fault-contained domains in kernels.**

- **Language 1:** `sys::Domain.run` is `domain.unavailable` on machine targets (NaN 11 §Domain run), and any trap halts every CPU (NaN 24 §Kernel halts). Trap kinds are closed, and no operation abandons a domain from outside.
- **NaN OS requires:**
  - domain runs with settlement in kernels;
  - a CPU exception in a domain's code abandons that domain, under a trap kind of its own;
  - abandoning a domain from outside.
- **Chapters:** [04](04-kernel.md), [06](06-execution.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#5](https://github.com/nan-language/nan/issues/5).

## N3

**A runner seam.**

- **Language 1:** components run only under `host::Runner`, which is `component.unavailable` on machine targets (NaN 26 §Runner). Only std's runner creates `sys::Cx`. Its only operations are `send`, `after`, `spawn` and `cancel` (NaN 26 §Component context, NaN 26 §Keyed tasks).
- **NaN OS requires:** a runner seam on machine and nanos targets. NaN OS's runner holds the state and the Env, mints a `sys::Cx` per handler call, decides when keyed tasks start, and encodes and decodes the state at quiescence. The `sys::Cx` it mints also has the operations `send_to`, `postpone`, `reply`, `publish`, `sync`, `capability` and `drop_capability`, which NaN OS's runner implements.
- **Chapters:** [04](04-kernel.md), [06](06-execution.md), [07](07-communication.md), [14](14-changes.md).
- **Issue:** [nan-language/nan#6](https://github.com/nan-language/nan/issues/6).

## N4

**Protocols.**

- **Language 1:** the item words `protocol` and `ipc` are reserved (NaN 02 §Reserved forms). A component has one handler for all its messages, so all operations share one digest.
- **NaN OS requires:** `protocol` items with:
  - named operations, each with its head, contracts, digest and declared reversibility bound;
  - a protocol hash over the heads and the schema hashes of their types;
  - in code roots, the operation hashes and the schema trees of each protocol, for the [compatibility check](07-communication.md#wiring);
  - derived codecs between separately built closures;
  - an optional summary type that its servers publish;
  - capability fields transferred beside the encoding.
- **Chapters:** [06](06-execution.md), [07](07-communication.md), [11](11-store.md), [14](14-changes.md), [15](15-devices.md).
- **Issues:** [nan-language/nan#7](https://github.com/nan-language/nan/issues/7), [nan-language/nan#368](https://github.com/nan-language/nan/issues/368).

## N5

**Schema evolution.**

- **Language 1:** decoding an open type skips unknown fields (NaN 13 §Decoding rules), so re-encoding drops them. The item words `flexible` and `migrate` are reserved.
- **NaN OS requires:**
  - **`flexible` types:** decoders keep unknown fields, and encoders re-emit them.
  - **`migrate` functions:** a total conversion from an older shape, matched by its schema hash, with an optional inverse.
- **Chapters:** [10](10-code.md), [14](14-changes.md).
- **Issue:** [nan-language/nan#8](https://github.com/nan-language/nan/issues/8).

## N6

**Loading.**

- **Language 1:** `sys::load` is reserved (NaN 28 §Reserved std names). The machine code of one final closure belongs to no other image (NaN 30 §Lowering), and registry tables are fixed at the final build (NaN 25 §Tables).
- **NaN OS requires:**
  - lowering a closure against a running kernel's exported support routines;
  - loading it write-xor-execute, and unloading it;
  - calling function entries across closures through a defined convention;
  - registries whose entries loading adds, replaces and removes.
- **Chapters:** [04](04-kernel.md), [10](10-code.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#9](https://github.com/nan-language/nan/issues/9).

## N7

**Receiver-charged transfer.**

- **Language 1:** a value moved out of a domain passes its chunks to the innermost domain enclosing both sides, still charged to the sender's cell (NaN 11 §Domain memory).
- **NaN OS requires:** the chunks of a moved value, and their charge, pass to the receiving domain and its cell.
- **Chapters:** [05](05-memory.md).
- **Issue:** [nan-language/nan#10](https://github.com/nan-language/nan/issues/10).

## N8

**Executor policy.**

- **Language 1:** the kernel executor is a fixed support routine with one global run queue and a periodic timer on vector `0x20` (NaN 27 §Descriptors, NaN ADR 0035).
- **NaN OS requires:** a seam through which the kernel supplies the executor's policy:
  - per-CPU run queues and wake IPIs;
  - per-entry accounting, classes and shares (`Executor.split`), and deadlines;
  - spawns held until a handler returns;
  - an idle hook, and a one-shot timer in place of the periodic tick;
  - the seeded serial executor outside tests.
- **Chapters:** [04](04-kernel.md), [05](05-memory.md), [06](06-execution.md), [08](08-scheduling.md), [09](09-authority.md), [16](16-network.md), [21](21-performance.md).
- **Issue:** [nan-language/nan#11](https://github.com/nan-language/nan/issues/11).

## N9

**Time in kernels.**

- **Language 1:** `boot::Kernel` yields no `sys::Clock`, and the kernel executor records none (NaN 24 §Anchor). Durations count milliseconds.
- **NaN OS requires:**
  - a kernel `sys::Clock` the executor records, so `task::within`, `Cx.after` and `sleep` work in kernels;
  - nanosecond time;
  - a wall-clock capability;
  - attenuation of a clock's resolution.
- **Chapters:** [02](02-identifiers.md), [06](06-execution.md), [08](08-scheduling.md), [09](09-authority.md).
- **Issue:** [nan-language/nan#12](https://github.com/nan-language/nan/issues/12).

## N10

**Inline capability checks.**

- **Language 1:** every operation through a Copy capability checks its generation in an out-of-line support routine. It takes 12.5–15 ns.
- **NaN OS requires:** lowering inlines the compare, and calls the routine only on a mismatch.
- **Chapters:** [21](21-performance.md).
- **Issue:** [nan-language/nan#13](https://github.com/nan-language/nan/issues/13).

## N11

**Intrinsics and cross-CPU operations.**

- **Language 1:** the privileged intrinsics are a closed list per descriptor (NaN 23 §Privileged intrinsics). `invalidate_page` is local, and kernel code can send no IPI.
- **NaN OS requires,** on x86_64:
  - `cpuid`, `rdtsc` and `rdtscp`, `monitor` and `mwait`, `hlt`;
  - `invpcid` and a PCID-tagged `write_cr3`;
  - `xgetbv` and `xsetbv`, `rdrand` and `rdseed`;
  - the CR4 features SMEP, SMAP, UMIP, PCIDE, FSGSBASE and TSD;
  - IBPB and VERW.

  On AArch64:
  - `wfi` and `wfe`;
  - TLBI by ASID;
  - cache maintenance;
  - `hvc` and `smc` for PSCI.

  On both architectures: IPIs and TLB shootdown.
- **Chapters:** [01](01-machines.md), [03](03-boot.md), [04](04-kernel.md), [09](09-authority.md).
- **Issue:** [nan-language/nan#14](https://github.com/nan-language/nan/issues/14).

## N12

**All memory mapped.**

- **Language 1:** NaN 24 §Physical memory requires the entry root to map all usable memory. The runtime maps only the first 4 GiB (NaN ADR 0035).
- **NaN OS requires:** an entry root mapping all usable memory, with 1 GiB pages where present and 2 MiB pages otherwise.
- **Chapters:** [04](04-kernel.md).
- **Issue:** [nan-language/nan#15](https://github.com/nan-language/nan/issues/15).

## N13

**IOMMU-modelled DMA.**

- **Language 1:** a DMA buffer's bus address is physical (NaN 23 §DMA), a register window needs a trusted premise (NaN 23 §Register windows), and every `device` grant is a trust escape.
- **NaN OS requires:**
  - an IOMMU domain capability, with IOVA bus addresses;
  - device cut-off before a driver's settlement frees DMA memory;
  - PCI function windows that need no trusted premise;
  - IOMMU-confined device grants that are not trust escapes.
- **Chapters:** [09](09-authority.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#16](https://github.com/nan-language/nan/issues/16).

## N14

**Firmware services and hand-off.**

- **Language 1:** `boot::Services` offers `write_console` and `read_file`, and `exit_services` returns the `boot::Kernel` of the same image (NaN 24 §Firmware services). `boot::Kernel.regions` lists usable memory only, and `boot::Kernel.ring0` gives the only `hw::Ring0` (NaN 24 §Anchor).
- **NaN OS requires:**
  - **Firmware services:**
    - file writes, file deletion and directory listing on the boot volume;
    - the device path of the loader's image, giving its file and the boot volume's partition number and GPT unique partition GUID or MBR disk signature;
    - variables, including boot-services-only ones;
    - TCG2 measurement and the event log;
    - TPM 2.0 commands through `EFI_TCG2_PROTOCOL.SubmitCommand`, for NV indices;
    - EFI_RNG;
    - the configuration tables (RSDP, SMBIOS, device tree);
    - the memory map with the type of each range, before `exit_services` and as `exit_services` leaves it;
    - console input and a timer.
  - **Privileged intrinsics:** a `hw::Ring0` before `exit_services`.
  - **Hand-off:** entering a loaded bare image through its target's boot protocol.
  - **Kernel accessors:** `boot::Kernel` accessors for the start information's modules and firmware tables.
- **Chapters:** [01](01-machines.md), [03](03-boot.md), [04](04-kernel.md).
- **Issue:** [nan-language/nan#17](https://github.com/nan-language/nan/issues/17).

## N15

**Signatures.**

- **Language 1:** seals are unsigned and the author rule reads git (NaN 31 §Seals). The artefact signature, certificate and provenance sections are reserved (NaN 30 §Reserved sections).
- **NaN OS requires:**
  - Ed25519 signatures in seals;
  - an author rule over the author principals that the provenance names;
  - the signature and provenance sections in fixed formats a device verifies without the toolchain.

  Check certificates and lowered images belong to NaN OS's bundle format ([10](10-code.md)).
- **Chapters:** [04](04-kernel.md), [09](09-authority.md), [10](10-code.md), [14](14-changes.md), [18](18-link.md).
- **Issue:** [nan-language/nan#18](https://github.com/nan-language/nan/issues/18).

## N16

**Reversibility.**

- **Language 1:** the digest's eleventh field, reversibility, is reserved and never computed (NaN 10 §Reserved field), and limit words are a closed list.
- **NaN OS requires:**
  - the field computed by propagation over `none < recorded < restorable < irreversible{kinds}`, with kinds among `emit`, `actuate`, `erase` and `spend`;
  - a per-target class for each std primitive;
  - limit words that bound the field;
  - sealed classes for device operations, and sealed compensation claims.
- **Chapters:** [10](10-code.md), [14](14-changes.md).
- **Issue:** [nan-language/nan#19](https://github.com/nan-language/nan/issues/19).

## N17

**SIMD and codegen levels.**

- **Language 1:** `core::simd` is reserved, and lowering uses the base instruction set only (NaN 27 §Descriptors).
- **NaN OS requires:**
  - `core::simd` with fixed-width lanes and reductions in a fixed order;
  - codegen levels selectable at lowering.
- **Chapters:** [10](10-code.md), [21](21-performance.md).
- **Issue:** [nan-language/nan#20](https://github.com/nan-language/nan/issues/20).

## N19

**Construction-literal decoding.**

- **Language 1:** std decodes `mem::wire` and `text::json` (NaN 13 §Std encodings). Values written as NaN construction literals, the form source code and derived `Render` use, are decoded by nothing.
- **NaN OS requires:** a `core::Decoder` for NaN construction literals of any `Encode` type, with the validation of other decoders, predicates included.
- **Chapters:** [18](18-link.md).
- **Issue:** [nan-language/nan#21](https://github.com/nan-language/nan/issues/21).

## N20

**Schema reflection.**

- **Language 1:** code cannot read schema hashes (NaN 13 §Schema hashes), and code roots record component state schemas only (NaN 30 §Code roots).
- **NaN OS requires:**
  - a const schema hash and schema tree for each `Encode` type;
  - schema trees, with their type names, in code roots;
  - type-erased decoders that bundles export, checking predicates;
  - decode failures naming the field path where the decoder rejected the bytes.
- **Chapters:** [02](02-identifiers.md), [07](07-communication.md), [10](10-code.md), [11](11-store.md), [14](14-changes.md), [17](17-observability.md), [18](18-link.md), [19](19-oversight.md), [20](20-base.md).
- **Issues:** [nan-language/nan#22](https://github.com/nan-language/nan/issues/22), [nan-language/nan#130](https://github.com/nan-language/nan/issues/130).

## N21

**Interrupt vectors.**

- **Language 1:** `hw::IrqShared.install` binds a vector on every CPU and traps on a vector already bound (NaN 24 §Locks). On AArch64, every interrupt from 32 up goes to the boot CPU (NaN 24 §Interrupt functions).
- **NaN OS requires:**
  - vectors bound per CPU;
  - several devices installed on one vector, all their interrupt fns running before the interrupt completes, for shared level-triggered lines;
  - x2APIC mode;
  - per-interrupt affinity and ITS MSIs on AArch64.
- **Chapters:** [04](04-kernel.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#23](https://github.com/nan-language/nan/issues/23).

## N22

**The emulator and `nan run`.**

- **Language 1:** NaN 33 §Commands specifies only the serial port's output. The descriptor's machine has a FAT boot volume as its only disk, no NIC, IOMMU, TPM, watchdog or second serial port, no reboot, and QEMU's default CPU model (NaN 27 §Descriptors).
- **NaN OS requires:**
  - serial input from standard input, specified;
  - a persistent block device, a NIC, an IOMMU, a TPM, a watchdog and a second serial port;
  - reboot within a run;
  - a CPU model with the machine conditions of [01](01-machines.md).
- **Chapters:** [01](01-machines.md), [18](18-link.md).
- **Issue:** [nan-language/nan#24](https://github.com/nan-language/nan/issues/24).

## N23

**User mode.**

- **Language 1:** no operation enters user mode. The user-exception and system-call seams are checked but never entered (NaN 24 §User exceptions and syscalls).
- **NaN OS requires:**
  - entering ring 3 or EL0 on a root with a register state;
  - live user seams whose landing fns choose the next context;
  - user roots exempt from `write_cr3`'s mapping rule;
  - `UserAddr.copy_out` and bounded byte copies;
  - frames shared with user code, read as Untrusted;
  - a user-mode runtime.
- **Chapters:** [01](01-machines.md), [04](04-kernel.md), [05](05-memory.md), [06](06-execution.md), [07](07-communication.md), [09](09-authority.md), [11](11-store.md).
- **Issue:** [nan-language/nan#25](https://github.com/nan-language/nan/issues/25).

## N24

**Extended state on demand.**

- **Language 1:** every seam and `hw::switch_to` saves the complete extended state (NaN 24 §Floating point).
- **NaN OS requires:**
  - integer code lowered without vector registers;
  - extended state saved and restored only for threads that own it.
- **Chapters:** [21](21-performance.md).
- **Issue:** [nan-language/nan#26](https://github.com/nan-language/nan/issues/26).

## N25

**Constant-time code.**

- **Language 1:** no property bounds the timing or the memory accesses of code on secret values.
- **NaN OS requires:** a checked way to demand that a function's branches and memory accesses never depend on given inputs, honoured by lowering.
- **Chapters:** [09](09-authority.md), [16](16-network.md), [19](19-oversight.md).
- **Issue:** [nan-language/nan#27](https://github.com/nan-language/nan/issues/27).

## N26

**Verify mode.**

- **Language 1:** reused units keep their recorded statuses (NaN 30 §Reuse), and a proven status removes a run-time check.
- **NaN OS requires:** a mode that checks well-formedness, decides every obligation anew and runs every example, whatever the requires-set.
- **Chapters:** [10](10-code.md), [20](20-base.md).
- **Issue:** [nan-language/nan#28](https://github.com/nan-language/nan/issues/28).

## N27

**Kernel-implemented capability types.**

- **Language 1:** primitive capabilities are std types only (NaN 05 §Capability types). Implementing `sys::Capability` elsewhere is `authority.capability-impl`.
- **NaN OS requires:** capability types whose operations dispatch to kernel functions. They are revocable and attenuable, appear in digests and authority summaries, and can be replaced by recording substitutes outside tests.
- **Chapters:** [04](04-kernel.md), [05](05-memory.md), [06](06-execution.md), [07](07-communication.md), [09](09-authority.md), [10](10-code.md), [11](11-store.md), [14](14-changes.md), [15](15-devices.md), [16](16-network.md).
- **Issue:** [nan-language/nan#29](https://github.com/nan-language/nan/issues/29), [nan-language/nan#179](https://github.com/nan-language/nan/issues/179).

## N28

**Linear resources of components.**

- **Language 1:** a component's Env and messages cannot be linear (NaN 26 §Components).
- **NaN OS requires:** a linear Env, which the runner consumes through abandon methods.
- **Chapters:** [06](06-execution.md), [09](09-authority.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#30](https://github.com/nan-language/nan/issues/30).

## N29

**Encoded Untrusted fields.**

- **Language 1:** `Untrusted[T]` has no `Encode` (NaN 13 §Std encodings).
- **NaN OS requires:** `Untrusted[T]: Encode`, decoded structurally with the result opaque, so derived decoders stay parsing.
- **Chapters:** [07](07-communication.md), [11](11-store.md), [15](15-devices.md), [18](18-link.md), [19](19-oversight.md).
- **Issue:** [nan-language/nan#31](https://github.com/nan-language/nan/issues/31).

## N30

**AArch64 machines.**

- **Language 1:** v0.1.0 has no AArch64 targets. At NaN's main branch, the AArch64 machine descriptors fix QEMU `virt`'s memory base, UART, GIC and PSCI conduit (NaN 27 §Descriptors).
- **NaN OS requires:** AArch64 machine targets that discover these from the device tree or ACPI.
- **Chapters:** [01](01-machines.md), [03](03-boot.md).
- **Issue:** [nan-language/nan#32](https://github.com/nan-language/nan/issues/32).

## N31

**Kernel placement.**

- **Language 1:** an `x86_64-bare` image loads at fixed physical addresses that overlap OVMF's reserved memory.
- **NaN OS requires:** a loader can place a bare kernel in usable memory, whether by relocatable images or by a placement clear of firmware memory.
- **Chapters:** [03](03-boot.md).
- **Issue:** [nan-language/nan#2](https://github.com/nan-language/nan/issues/2).

## N32

**PCI BAR states.**

- **Language 1:** `boot::Kernel.pci_functions` and `PciPort.rescan` give a memory BAR without an address one from its bus's window, else leave it no memory BAR, and `PciFunction` reads configuration space alone (NaN 24 §PCI functions).
- **NaN OS requires:** each BAR of a function as a memory BAR it implements, with the address it holds or none.
- **Chapters:** [15](15-devices.md).
- **Issue:** [nan-language/nan#120](https://github.com/nan-language/nan/issues/120).

## N33

**Interrupt storms.**

- **Language 1:** the runtime dispatches each interrupt to the interrupt fn installed on its vector, and `hw::IrqShared` can uninstall a binding but not mask it (NaN 24 §Locks).
- **NaN OS requires:** a kernel learns when a vector raises more interrupts than a rate it sets, the vector then masked with its binding kept.
- **Chapters:** [15](15-devices.md).
- **Issue:** [nan-language/nan#122](https://github.com/nan-language/nan/issues/122).

## N34

**Writable modules.**

- **Language 1:** `boot::Module.contents` views a module's bytes read-only, and `into_region` gives a region of exactly those bytes, which holds no whole frame for a module smaller than a page (NaN 24 §Start information).
- **NaN OS requires:** a kernel overwrites what a module holds.
- **Chapters:** [03](03-boot.md).
- **Issue:** [nan-language/nan#125](https://github.com/nan-language/nan/issues/125).

## N35

**Link power management.**

- **Language 1:** `hw::PciFunction` reads configuration space alone, and its power and reset operations give a function's link control back as it was (NaN 24 §PCI functions).
- **NaN OS requires:** a kernel enables and disables ASPM on a function's link, at the function and its upstream port, as both support.
- **Chapters:** [15](15-devices.md).
- **Issue:** [nan-language/nan#126](https://github.com/nan-language/nan/issues/126).

## N36

**What a step handled.**

- **Language 1:** `Stepper.step` returns whether it handled a message, which runs under its header; a runner sees that header only for a message it delivered itself (NaN 26 §Headers).
- **NaN OS requires:** each step gives the runner the header and the operation's number of the message it handled.
- **Chapters:** [17](17-observability.md).
- **Issue:** [nan-language/nan#159](https://github.com/nan-language/nan/issues/159).

## N37

**Charge watermarks.**

- **Language 1:** a budget tells its charge when asked (NaN 12 §Budgets), and nothing tells a kernel when a draw or a return moves it.
- **NaN OS requires:** a kernel task waits until draws and returns carry a cell's charge across thresholds it sets.
- **Chapters:** [05](05-memory.md).
- **Issue:** [nan-language/nan#197](https://github.com/nan-language/nan/issues/197).

## N38

**Executor identity.**

- **Language 1:** a policy sees the executor of each task as a number (NaN 24 §Policies), which no account or executor gives.
- **NaN OS requires:** each account gives the number of its executor, so that the core keeps per-account state its policy reads.
- **Chapters:** [08](08-scheduling.md).
- **Issue:** [nan-language/nan#198](https://github.com/nan-language/nan/issues/198).

## N39

**Scheduling deadlines.**

- **Language 1:** a task takes a deadline only through `task::within`, which cancels it when the deadline passes, and cannot read its deadline (NaN 16 §Deadlines and races).
- **NaN OS requires:** a deadline the policy sees that cancels nothing, and the calling task's deadline read.
- **Chapters:** [07](07-communication.md), [08](08-scheduling.md).
- **Issue:** [nan-language/nan#199](https://github.com/nan-language/nan/issues/199).

## N40

**Keyed task counts.**

- **Language 1:** `Stepper.idle` counts the delayed messages with the keyed tasks (NaN 26 §Steppers), and nothing else tells whether keyed tasks run.
- **NaN OS requires:** a holder tells whether its component runs keyed tasks, whatever messages it delays.
- **Chapters:** [05](05-memory.md), [06](06-execution.md).
- **Issue:** [nan-language/nan#200](https://github.com/nan-language/nan/issues/200).

## N41

**Shared handle counts.**

- **Language 1:** a `mem::Shared` value lives until its last handle goes, and no handle tells whether others share it (NaN 12 §Shared values).
- **NaN OS requires:** a holder tells whether its handle is the only one.
- **Chapters:** [05](05-memory.md).
- **Issue:** [nan-language/nan#201](https://github.com/nan-language/nan/issues/201).

## N42

**Account shares that change.**

- **Language 1:** `Executor.split` fixes an account's share, and nothing changes it afterwards (NaN 16 §Executors).
- **NaN OS requires:** an account whose class and weight change while its tasks run.
- **Chapters:** [06](06-execution.md), [08](08-scheduling.md).
- **Issue:** [nan-language/nan#220](https://github.com/nan-language/nan/issues/220).

## N43

**Artefacts of bundles.**

- **Language 1:** a bundle build writes the `.nbun` alone, holding the lowered image but neither the artefacts nor the code roots of the packages it was lowered from (NaN 30 §Bundles), and no command gives them.
- **NaN OS requires:** the bundle build also writes the artefacts of the bundle's final closure, std included.
- **Chapters:** [10](10-code.md).
- **Issue:** [nan-language/nan#229](https://github.com/nan-language/nan/issues/229).

## N44

**The toolchain on NaN OS.**

- **Language 1:** the NaN toolchain is a NaN program whose platform package declares only the Linux and Windows targets (NaN 38 §NaN toolchain).
- **NaN OS requires:** a build of the toolchain for the nanos targets, as a host-compatible job whose world reaches the workspace and the user directory through `sys::Fs`, with `check` in verify mode, `test` and `build` against a kernel's interface.
- **Chapters:** [10](10-code.md), [20](20-base.md).
- **Issue:** [nan-language/nan#230](https://github.com/nan-language/nan/issues/230).

## N45

**A kernel's interface hash.**

- **Language 1:** a kernel exporting its load ABI holds its interface hash in its image (NaN 30 §Interface files), and no operation gives it to the kernel.
- **NaN OS requires:** a kernel reads its own interface hash.
- **Chapters:** [10](10-code.md), [13](13-tree.md).
- **Issue:** [nan-language/nan#231](https://github.com/nan-language/nan/issues/231).

## N46

**Encodings of the inputs a step takes.**

- **Language 1:** a step gives the header and the operation's number of the message it handles (NaN 26 §Steppers), and a message a keyed task posts reaches the handler without its holder holding it.
- **NaN OS requires:** a step gives the encoding of the message it handles, whoever posted it.
- **Chapters:** [10](10-code.md), [17](17-observability.md).
- **Issue:** [nan-language/nan#232](https://github.com/nan-language/nan/issues/232).

## N47

**Registry contributions of nanos bundles.**

- **Language 1:** a bare bundle built against a kernel's interface file adds entries to its loaded registries (NaN 24 §Loading), while a nanos bundle contributes to none: a kernel enters nanos code only through `nanos::run` and `nanos::hold`.
- **NaN OS requires:** a nanos bundle's contributions to a kernel's loaded registries, loaded, replaced and unloaded with the bundle, their function fields entered through gates that own the nanos code's extended state.
- **Chapters:** [04](04-kernel.md), [10](10-code.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#269](https://github.com/nan-language/nan/issues/269).

## N48

**Contributions read before loading.**

- **Language 1:** `Prepared.load` publishes a bundle's contributions to a kernel's loaded registries and refuses a duplicate key (NaN 24 §Loading), while nothing reads them without publishing: a bundle's format gives each contribution's registry and key field, but not how a `Str` key or the rest of an entry lies in its image.
- **NaN OS requires:** the entries a bundle would add to each loaded registry, typed by the registry's entry type, read before it loads.
- **Chapters:** [10](10-code.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#270](https://github.com/nan-language/nan/issues/270).

## N49

**Prepared bundles dropped unpublished.**

- **Language 1:** a kernel prepares a bundle and loads it (NaN 24 §Loading); a prepared bundle is linear and only `load` consumes it, publishing its contributions.
- **NaN OS requires:** a prepared bundle dropped without publishing its contributions, for the previews of bundles no plan installs.
- **Chapters:** [10](10-code.md).
- **Issue:** [nan-language/nan#272](https://github.com/nan-language/nan/issues/272).

## N50

**Text keys of loaded registries.**

- **Language 1:** a loaded registry may be keyed by a `Str` field (NaN 25 §Loaded registries), but an entry type holding a `Str` is a view and `sys::load::Table` refuses views.
- **NaN OS requires:** loaded registries whose entries hold text and are keyed by it.
- **Chapters:** [15](15-devices.md).
- **Issue:** [nan-language/nan#271](https://github.com/nan-language/nan/issues/271).

## N52

**Lowering for a kernel a host built.**

- **Language 1:** a bundle builds only against an interface file recording the building toolchain's hash (NaN 30 §Bundles), which covers the code roots of the toolchain's closure but their `targets` directives (NaN 36 §Toolchain hash), and a program's units and requires-set depend on its one target (NaN 27 §Programs and libraries): the toolchain built for a nanos target never has the hash of one built for a host target.
- **NaN OS requires:** the toolchain the `nan` job runs building bundles against the interface file of the kernel image a generation ships, which a toolchain built for a host target built.
- **Chapters:** [10](10-code.md), [20](20-base.md).
- **Issue:** [nan-language/nan#280](https://github.com/nan-language/nan/issues/280).

## N54

**Kernel capabilities in isolated spaces.**

- **Language 1:** an instance held in an isolated space builds its Env from a world whose capability table holds the link's channels alone, and only `sys::Log`, `sys::Stdio` and `sys::Random` cross into a space with a call, a reply or `Cx.capability` (NaN 14 §Component instances).
- **NaN OS requires:** the capability kinds its kernel implements held by an instance in an isolated space, in the world it starts with and in calls and replies, their operations reaching the kernel's capability and their revocation reaching the space.
- **Chapters:** [04](04-kernel.md), [07](07-communication.md), [09](09-authority.md).
- **Issue:** [nan-language/nan#284](https://github.com/nan-language/nan/issues/284).

## N55

**Several instances in one isolated space.**

- **Language 1:** `sys::load::Isolated.space` maps the runtime and one bundle, and `nanos::run_isolated` and `nanos::hold_isolated` each run one job or instance in a space of its own (NaN 24 §Isolated spaces, NaN 14 §Jobs).
- **NaN OS requires:** a space holding several bundles and running several jobs and instances, each in a domain of its own.
- **Chapters:** [04](04-kernel.md), [09](09-authority.md).
- **Issue:** [nan-language/nan#285](https://github.com/nan-language/nan/issues/285).

## N56

**Speculation barriers between spaces.**

- **Language 1:** a space's thread enters user mode inside `nanos::run_isolated` and `nanos::hold_isolated`, and `hw::Ring0.run_user` issues neither an indirect branch prediction barrier nor `verw` (NaN 24 §User mode).
- **NaN OS requires:** an indirect branch prediction barrier before a CPU runs a space of another principal than the last, and the CPU buffers cleared before every return to user mode on CPUs affected by data sampling.
- **Chapters:** [04](04-kernel.md), [09](09-authority.md).
- **Issue:** [nan-language/nan#286](https://github.com/nan-language/nan/issues/286).

## N57

**Faults of user threads.**

- **Language 1:** a job or an instance whose thread takes an exception ends `Trapped` with a trap of kind `trap.exception` alone (NaN 14 §Jobs).
- **NaN OS requires:** the vector, the error code, the faulting and instruction addresses of the exception, and a report located through the bundle's line tables.
- **Chapters:** [04](04-kernel.md).
- **Issue:** [nan-language/nan#287](https://github.com/nan-language/nan/issues/287).

## N58

**DMA faults.**

- **Language 1:** a PCI function's DMA outside its I/O domain reaches no memory, and nothing reports it (NaN 23 §I/O domains).
- **NaN OS requires:** each fault the IOMMU records, with the function, the address and its direction.
- **Chapters:** [15](15-devices.md).
- **Issue:** [nan-language/nan#288](https://github.com/nan-language/nan/issues/288).

## N59

**Channels between spaces.**

- **Language 1:** an instance in an isolated space exchanges messages through its kernel's relay tasks over the first channel of its link, encodings past 1 MiB unsupported, and a space that sends what it cannot decode is no longer heard (NaN 14 §Component instances).
- **NaN OS requires:** channels mapped into two spaces, their doorbells, payloads of any size moved by frames when large, and a breach reported as a fault of the side that wrote it.
- **Chapters:** [04](04-kernel.md), [07](07-communication.md).
- **Issue:** [nan-language/nan#289](https://github.com/nan-language/nan/issues/289).

## N60

**IOMMU groups.**

- **Language 1:** `hw::PciFunction.attach` fails with `Unsupported` for a function that is not isolated, and `attach_physical` for one whose DMA reaches the IOMMU under another requester id (NaN 24 §PCI functions).
- **NaN OS requires:** every function of an IOMMU group attached to the group's one domain.
- **Chapters:** [15](15-devices.md).
- **Issue:** [nan-language/nan#290](https://github.com/nan-language/nan/issues/290).

## N61

**Tags of isolated spaces.**

- **Language 1:** a space's thread always runs under a root mapping the window and the entry area alone, its translations tagged as every space's are (NaN 24 §Isolated spaces, §Split tables).
- **NaN OS requires:** a tag per space on each CPU.
- **Chapters:** [04](04-kernel.md).
- **Issue:** [nan-language/nan#291](https://github.com/nan-language/nan/issues/291).

## N62

**Large IOMMU pages.**

- **Language 1:** a DMA buffer made in an I/O domain's space is mapped in whole pages of its own, of a size the runtime chooses (NaN 23 §DMA).
- **NaN OS requires:** the aligned 2 MiB ranges of a buffer mapped with 2 MiB IOMMU pages where the IOMMU has them.
- **Chapters:** [15](15-devices.md).
- **Issue:** [nan-language/nan#292](https://github.com/nan-language/nan/issues/292).

## N63

**Services of each job and instance of a space.**

- **Language 1:** a job's world holds the log, standard streams, random source and file system its kernel gives it (NaN 14 §Jobs), and a space holds one job or instance (N55).
- **NaN OS requires:** each job and instance of a space reaching the log, standard streams, random source and file system its kernel gives it, and a job of a space holding the capabilities its kernel gives it.
- **Chapters:** [06](06-execution.md), [09](09-authority.md).
- **Issue:** [nan-language/nan#297](https://github.com/nan-language/nan/issues/297).

## N65

**Clocks of a space's jobs and instances.**

- **Language 1:** the world of a job or instance of an isolated space holds the clock its space's runtime keeps time by (NaN 14 §Jobs).
- **NaN OS requires:** an instance without a `Clock` grant denied the clock while its space keeps time.
- **Chapters:** [06](06-execution.md).
- **Issue:** [nan-language/nan#305](https://github.com/nan-language/nan/issues/305).

## N66

**Kernel packages in the release gate.**

- **Language 1:** `nan verify` gates every package that a package reaches through relative-path dependencies, whatever interface file its bundle is built against (NaN 31 §Release gate).
- **NaN OS requires:** the packages of a bundle's closure that the running kernel's interface file lists, with the code roots it records, judged as the kernel's, outside the release gate.
- **Chapters:** [10](10-code.md).
- **Issue:** [nan-language/nan#310](https://github.com/nan-language/nan/issues/310).

## N67

**Frames of each job and instance of a space.**

- **Language 1:** every job and instance of an isolated space draws from the frames `isolate` takes, once, and a fault for which they hold none ends each of them (NaN 14 §Jobs).
- **NaN OS requires:** the frames each job and instance placed in a space draws from given with it and back once it ends, a draw past them failing in it alone.
- **Chapters:** [04](04-kernel.md), [09](09-authority.md).
- **Issue:** [nan-language/nan#311](https://github.com/nan-language/nan/issues/311).

## N68

**Capabilities in calls of crossing kinds.**

- **Language 1:** the operations of a crossing kind take and give bytes alone (NaN 14 §Crossing kinds).
- **NaN OS requires:** a call through a port of an isolated instance, and its reply, carrying capabilities.
- **Chapters:** [07](07-communication.md).
- **Issue:** [nan-language/nan#312](https://github.com/nan-language/nan/issues/312).

## N69

**Headers across isolated spaces.**

- **Language 1:** an inbox call is served by a task of the instance's domain, and a call of a crossing kind from an isolated space by a task of its kernel, neither under the header of the task that made it (NaN 14 §Component instances, NaN 26 §Headers).
- **NaN OS requires:** each handler call of an instance in an isolated space running under the header its runner gives it, and each call the instance makes through a port reaching the core under the header of the task making it.
- **Chapters:** [07](07-communication.md), [08](08-scheduling.md).
- **Issue:** [nan-language/nan#313](https://github.com/nan-language/nan/issues/313).

## N70

**Accounts of a space's jobs and instances.**

- **Language 1:** a task of the executor `isolate` takes runs the space's thread for every job and instance of the space (NaN 14 §Jobs).
- **NaN OS requires:** the time a space's thread runs a job's or instance's domain charged to the account its kernel gives with it.
- **Chapters:** [04](04-kernel.md), [08](08-scheduling.md), [09](09-authority.md).
- **Issue:** [nan-language/nan#315](https://github.com/nan-language/nan/issues/315).

## N71

**Bundles of a space's jobs and instances.**

- **Language 1:** a space maps the image of each bundle it places from the frames `isolate` takes, and keeps it until it runs no job or instance (NaN 14 §Jobs).
- **NaN OS requires:** the frames of a bundle's image lent with the job or instance whose start maps it, and the image unmapped and its frames given back once no job or instance of the space uses it.
- **Chapters:** [04](04-kernel.md), [09](09-authority.md), [10](10-code.md).
- **Issue:** [nan-language/nan#316](https://github.com/nan-language/nan/issues/316).

## N72

**Networks of a space's jobs.**

- **Language 1:** the world of a job of an isolated space holds a denied network (NaN 14 §Jobs).
- **NaN OS requires:** each job of a space reaching the network its kernel gives it, the space running on while an operation waits.
- **Chapters:** [06](06-execution.md), [16](16-network.md).
- **Issue:** [nan-language/nan#335](https://github.com/nan-language/nan/issues/335).

## N73

**Headers of a space's log lines.**

- **Language 1:** a line a job or instance of an isolated space logs reaches its kernel under the header of the task that called `isolate` (NaN 14 §Jobs).
- **NaN OS requires:** each line of a space reaching the core under the header of the task logging it.
- **Chapters:** [17](17-observability.md).
- **Issue:** [nan-language/nan#336](https://github.com/nan-language/nan/issues/336).

## N75

**Linear Envs of bundles' components.**

- **Language 1:** the Env of a component that a `nanos` bundle exports is not linear (NaN 27 §Entry).
- **NaN OS requires:** the Env of a bundle's driver holding the windows, interrupt bindings and DMA rings of its device, as that of a driver of the kernel image does.
- **Chapters:** [06](06-execution.md), [09](09-authority.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#375](https://github.com/nan-language/nan/issues/375).

## N76

**Devices of a space's instances.**

- **Language 1:** nothing gives an isolated space the register windows, DMA buffers and interrupts of a PCI function (NaN 14 §Jobs).
- **NaN OS requires:** a function's memory windows mapped into the space of the instance driving it, its DMA buffers among the space's frames, and its message-signalled interrupts ringing the space's doorbells, all ended with the instance.
- **Chapters:** [04](04-kernel.md), [15](15-devices.md).
- **Issue:** [nan-language/nan#376](https://github.com/nan-language/nan/issues/376).

## N77

**Compensations of a protocol's schema.**

- **Language 1:** a protocol's operation names the one that undoes it, which its `sys::ProtocolSchema` does not hold (NaN 10 §Compensation, NaN 26 §Protocols).
- **NaN OS requires:** for an operation, the one that undoes it and the values of its request and reply that the undoing call takes, in the schema of its protocol.
- **Chapters:** [14](14-changes.md).
- **Issue:** [nan-language/nan#377](https://github.com/nan-language/nan/issues/377).

## N78

**Classes of encoded calls.**

- **Language 1:** the digest of a function that encodes a call to an operation does not state the operation's class (NaN 26 §Wire encoding).
- **NaN OS requires:** a handler that sends another instance a call having the class of the call's operation, or a lower one its own limits clause states as a premise of the trust ledger.
- **Chapters:** [14](14-changes.md).
- **Issue:** [nan-language/nan#379](https://github.com/nan-language/nan/issues/379).

## N79

**Memory of the kernel mapped into a space.**

- **Language 1:** an isolated space maps the frames it owns and 32 pages its kernel shares with it, readable and writable, and what a capability gives a program there is copied (NaN 24 §Isolated spaces, NaN 14 §Crossing kinds).
- **NaN OS requires:** memory of whole chunks that a capability's state holds mapped read-only and non-executable into the space of a program holding it, once for each space, until the capability is revoked.
- **Chapters:** [04](04-kernel.md), [05](05-memory.md).
- **Issue:** [nan-language/nan#382](https://github.com/nan-language/nan/issues/382).

## N80

**Whose work a task does.**

- **Language 1:** a policy sees the executor of a task as a number, with the share given by the program that split it from its own, and not the header the task runs under (NaN 16 §Executors, NaN 24 §Policies, NaN 26 §Headers).
- **NaN OS requires:** a policy sees the header of each task, so that the work is ranked as, and charged to, the account the header names, whichever executor a program runs it on.
- **Chapters:** [08](08-scheduling.md).
- **Issues:** [nan-language/nan#384](https://github.com/nan-language/nan/issues/384), [nan-language/nan#385](https://github.com/nan-language/nan/issues/385).
