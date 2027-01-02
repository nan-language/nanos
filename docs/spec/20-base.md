# Base instances

This chapter defines the base instances: the rules they share, their start order and lazy start, and for each one what it does, the operations of its protocol, its configuration and its wiring; then the jobs a generation ships, the requests that replace the classical utilities, and the `nts` and `tls` code families.

## Common rules

A **base instance** is an instance whose component is linked into the [kernel image](04-kernel.md#kernel-image).

- The base components form the kernel image's base bundle, of provenance `vendor`, and their specifications set `InstanceSpec.principal` to `system` ([base instances](10-code.md#base-instances)). Genesis writes their specifications, configuration records and grants ([genesis](13-tree.md#genesis)), and their top-level monikers are reserved ([instances](06-execution.md#instances)).
- They run in the shared space, except `keys`, which runs alone in an isolated space ([placement](09-authority.md#placement)).
- Their restart policy is `permanent` ([restarts](06-execution.md#restarts)). A change that has another instance's Env rebuilt ([instance specifications](06-execution.md#instance-specifications)) restarts them, but for `clock`, `keys`, `net` and `policy`.
- They update like any instance ([live update](10-code.md#live-update)) and all run in recovery mode ([recovery](03-boot.md#recovery)).
- A session reaches an operation as `call <moniker> <operation>(<args>)`, a one-step plan the policy decides ([evaluation](19-oversight.md#evaluation)); an operation the tables give a holder is masked off every other port ([ports](07-communication.md#ports)) and refused to sessions (`auth.denied`), but for `enroll` of `keys`, which `link` calls for them. An operation that one base instance alone calls of another, as `store` asks `devices` for its volume, is held by its caller and stays out of the tables. A name naming nothing fails with `request.unknown-name` ([requests](18-link.md#requests)), which the tables omit.

| Moniker | Does | Durability | Start | Idle cost |
| --- | --- | --- | --- | --- |
| `supervisor` | reconciles instances | `volatile` | step 1 | none |
| `devices` | the device manager | `volatile` | step 2 | none |
| `fat` | the boot volume | `volatile` | step 3 | none |
| `keys` | keys and signatures | `checkpointed` | steps 4 and 6 | none |
| `store` | the store | `volatile` | step 5 | none |
| `journal` | the journal | `volatile` | step 6 | none |
| `policy` | decisions and approvals | `checkpointed` | step 6 | one timer per pending approval |
| `boot` | generations and the boot record | `volatile` | step 7 | none |
| `net` | the network stack and vsock, on a machine with `nic` or a vsock device | `checkpointed` | step 9 | the timers of [address configuration](16-network.md#address-configuration) |
| `link` | the link | `volatile` | step 9 | one timer per detached session and per awaited expiry |
| `console` | the human's console | `volatile` | step 9 | none |
| `admission` | admission and lowering | `volatile` | lazy | none |
| `clock` | wall time | `volatile` | lazy | the polls of its network time sources |
| `power` | power off, reboot, power settings | `volatile` | lazy | none |
| `infer` | model inference | `volatile` | lazy | none |

## Start order

1. The core's first task starts `supervisor` ([start sequence](04-kernel.md#start-sequence)).
2. `supervisor` starts `devices`, which binds the drivers of the `console`, `boot-volume`, `store-volume`, `entropy` and `tpm` roles before any other device ([volumes and roles](15-devices.md#volumes-and-roles)).
3. `fat` starts on the `boot-volume` role.
4. `keys` starts without reading its checkpoint and serves only the `volume` purpose ([keys on the machine](09-authority.md#keys-on-the-machine)).
5. `store` mounts its volume ([mounting and recovery](12-store-format.md#mounting-and-recovery)), committing genesis on an empty store ([genesis](13-tree.md#genesis)).
6. The runner restarts `keys` from its checkpoint; `journal`, then `policy`, start.
7. `boot` starts: it records the boot's outcome in the boot record and `/sys/boot`, and in `trial` mode runs the health gate ([health gate](03-boot.md#health-gate)).
8. The core loads the admitted bundles that contribute `drivers` entries ([registries](10-code.md#registries)), none of an agent in recovery mode, each driver with a configuration record, which it could not read before `store` ran, has its Env rebuilt with it, and `devices` brings each device to its binding ([the device manager](15-devices.md#the-device-manager)).
9. `net` starts on a machine with `nic` or a vsock device; `link` opens its transports, and `console` starts.
10. `supervisor` reconciles `/sys/instances`, starting independent instances in parallel.

When `store`, `keys`, `journal` or `policy` has not been `running` within 60 s of the core's start, the kernel halts (`fault.base-not-running`), and the loader counts the boot ([health gate](03-boot.md#health-gate)). Another base instance that fails to start stays `failed` and shows in `/live/instances`.

The lazy base instances have `lazy` set, start at their first message ([lazy start](06-execution.md#lazy-start)) and count as `converged` before it.

## `supervisor`

`supervisor` reconciles `/sys/instances` and `/sys/config` with the instances that run ([Execution](06-execution.md)) and `/sys/code` with the bundles loaded for their [contributions](10-code.md#registries), has `admission` run `recompute` when `/sys/policy` or `/sys/principals` change, supervises every top-level instance, and follows [probations](10-code.md#probation), whose reverted specifications it [returns](10-code.md#return-of-the-specification). Its operations write desired state ([desired and observed state](13-tree.md#desired-and-observed-state)):

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `launch` | `moniker` | — | `port.no-target`, the code the instance failed with | `restorable` |
| `stop` | `moniker` | — | `port.no-target`, the code the instance failed with | `restorable` |
| `restart` | `moniker` | — | `port.no-target`, the code the instance failed with | `restorable` |
| `hibernate` | `moniker` | — | `port.no-target`, `instance.volatile`, `instance.not-running` | `restorable` |
| `wake` | `moniker` | — | `port.no-target`, the code the instance failed with | `restorable` |
| `freeze_jobs` | — | the number of jobs cancelled | — | `restorable` |
| `covered` | `by: Instances` | the monikers of the covered instances that have a specification | `auth.denied`, `port.revoked` | `none` |
| `specification` | `by: Instances`, `moniker` | its specification, if it has one | `auth.denied`, `port.revoked` | `none` |
| `observe` | `by: Instances`, `moniker` | its record in `/live/instances`, if the runner knows it | `auth.denied`, `port.revoked` | `none` |
| `specify` | `by: Instances`, `moniker`, `spec: InstanceSpec`, `grants: mem::Map[text::String, Conferred]`, `config: Option[Published]` | — | those of a plan writing them, `port.revoked`, the code the instance failed with | `restorable` |
| `remove` | `by: Instances`, `moniker` | — | `auth.denied`, `port.revoked`, `port.no-target`, `instance.supervisor-missing` | `restorable` |
| `order` | `by: Instances`, `moniker`, `order: LifecycleOrder` | — | `auth.denied`, `port.revoked`, those of the operation it names | `restorable` |

- `covered` to `order` are what programs ask through their `Instances` ([supervising instances](06-execution.md#supervising-instances)). `LifecycleOrder` is one of `Launch`, `Stop`, `Restart`, `Hibernate` and `Wake`, each doing what the operation of its name does.
- `Conferred { object: Object, rights: mem::Set[Right], caveats: Caveats }` is what the [grant](09-authority.md#grants) filling an Env field says. Its parent is the grant of the asking instance that the field's grant lies within and that an action would use first ([caveats](09-authority.md#caveats)). `Published { type: text::String, schema: mem::wire::SchemaHash, bytes: mem::Bytes }` is a record: its type's name, the hash of its type's schema, and its encoding.
- A memory limit that `specify` gives or raises falls to the budget of the grant of `by`.
- 64 requests of programs are served at once; further ones fail with `port.full`.
- `launch` and `stop` write `InstanceSpec.stopped`, as the plan steps `start` and `stop` do ([steps](14-changes.md#steps)). They only order the runner when the tree specifies no such instance.
- An operation on an instance answers once the instance is where the operation brings it, or has failed. Only the restart of `supervisor` itself is answered before.
- `freeze_jobs` cancels the running jobs of agents' principals. Only `console` holds it, and calls it after the commit of a `freeze agents` or `freeze all` ([emergency controls](19-oversight.md#emergency-controls)).
- `/sys/config/supervisor` holds `SupervisorConfig { frozen: bool, probation: Probation }`, `frozen` being `false` by default and `probation` holding the [probation](10-code.md#probation) defaults. While `frozen`, which `freeze all` sets, every instance but the base instances and those below `devices` stays [paused](06-execution.md#pauses).
- Wiring: a `Control` grant over every moniker; Views of `/sys`, of `/live/instances` and of `/state`, which tells the number of the next [grant](09-authority.md#grants) and the jobs' monikers; ports to `journal`, `admission` and `devices`.

## `devices`

The device manager: discovery, the driver instances `devices.*`, the AML evaluator `devices.aml` and the volume views ([Devices](15-devices.md)). Its operations `bind`, `unbind`, `power` and `reset` are those of [the device manager](15-devices.md#the-device-manager). Its configuration record is `DevicesConfig`. The core drives the hardware [watchdog](04-kernel.md#watchdog). Wiring: the device root; a `Control` grant over `devices`; Views of `/sys`, which holds its configuration and the specs and grants of its drivers, and of `/state/store`, which tells the number of the next [grant](09-authority.md#grants); a `WallClock` grant; ports to `fat`, `journal` and itself.

## `fat`

Access to the boot volume, with the operations of [the fat component](15-devices.md#the-fat-component). Wiring: the `boot-volume` role. `boot` and `devices` hold ports to it.

## `store`

The store ([The store](11-store.md)) on its volume ([Store format](12-store-format.md)), with the operations of [the Store protocol](11-store.md#the-store-protocol); the link's reading verbs read through it. Wiring: the `store-volume` role ([placement](12-store-format.md#placement)); the `KeyUse` purposes `volume`, which unseals an encrypted volume's key ([volumes](12-store-format.md#volumes)), and `node` ([keys on the machine](09-authority.md#keys-on-the-machine)); `sys::Random` for the seeds of secret records ([secret records](11-store.md#secret-records)); a port to `journal`.

Sessions call `stats`, `branch`, `delete_branch`, `keep_branch`, `merge`, `pin`, `unpin`, `scrub`, `gc` and `erase` of it (`request.invalid-operand` for another): the link's verbs and plan steps do the rest. `link` gives a call the View it arrives through, over the subtree of the session's grant with `admin` on the running branch, or, for `erase`, of its grant with `write` on the path; the call writes its other arguments, a View among them as the name of its branch. A reply prints without the capabilities it holds.

## `keys`

Keys and signatures ([keys and signatures](09-authority.md#keys-and-signatures)). Besides the `KeyUse` purposes `handshake`, `anchor`, `node` and `volume` of [keys on the machine](09-authority.md#keys-on-the-machine), it serves:

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `verify` | `principal: Principal`, `kind: text`, `subject: HashValue`, `signature: Signature`, `former: bool` | — | `auth.bad-signature` | `none` |
| `verify_key` | `principal: Principal`, `kind: text`, `key: Array[u8, 32]`, `former: bool` | — | `auth.bad-signature` | `none` |
| `enroll` | `principal: Principal`, `key: Array[u8, 32]` | — | `auth.name-taken` | `recorded` |
| `issue` | `child: Principal` | its public key and private seed, once | — | `none` |
| `rotate` | `principal` and its new key, or `link` or `audit` | — | — | `recorded`; `irreversible{erase}` for `link` and `audit` |
| `revoke` | `principal` | — | — | `recorded` |
| `set_pin` | `principal`, `pin: text` | — | `policy.pin-format` | `restorable` |
| `check_pin` | `principal`, `pin: text` | — | `policy.pin-wrong`, `policy.pin-locked` | `none` |

- `enroll` writes `/sys/principals/<principal>` and `/data/<principal>` ([enrollment](19-oversight.md#enrollment)), and only `link` holds it and `issue`, which serves `delegate` ([delegation](09-authority.md#delegation)).
- `rotate` and `revoke` follow [rotation and revocation](09-authority.md#rotation-and-revocation); `set_pin` and `check_pin` keep the PINs of [console PINs](19-oversight.md#console-pins), and only `console` holds them.
- Its checkpoint holds its keys and PIN tags ([keys on the machine](09-authority.md#keys-on-the-machine)).
- Wiring: the `entropy` role; the `tpm` role, through which it seals its keys and unseals the volume key; Views of `/sys/principals`, `/data`, `/sys/grants`, `/state/store`, which tells the number of the next grant, and `/state/keys`, which holds what opens [secret records](11-store.md#secret-records); a port to `journal`.

## `journal`

Events, the journal's streams, metrics, traces, flight recorders, replay and the audit chain ([Observability](17-observability.md)), with the operations of [the journal and its streams](17-observability.md#the-journal-and-its-streams). Wiring: the core rings ([core rings](17-observability.md#core-rings)); the `KeyUse` purpose `anchor`; ports to `store` and `keys`.

## `policy`

Decides subjects and keeps approvals ([Oversight](19-oversight.md)). Its configuration record is `PolicyConfig { machine: Array[u8, 16] }`, the machine id ([owner](19-oversight.md#owner)), at `/sys/config/policy`.

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `decide` | the subjects of a plan, `at_apply: bool` | the decision, its rules and the approval requirements | — | `none` |
| `ask` | the plan hash, read-set hash, subjects, facts and intent | the approval id | `policy.ask-limit` | `recorded` |
| `approve` | `approval`, `principal`, a signed `ApprovalDecision` or a console decision, the channel | the approval's state | `auth.bad-signature`, `policy.not-approver`, `policy.decision-mismatch`, `policy.not-pending`, `policy.constraint-refused`, `policy.channel` | `recorded` |
| `withdraw` | `approval` | — | `policy.not-pending` | `recorded` |
| `explain` | `principal`, a subject | each rule it matches and the decision | — | `none` |
| `trust` | — | the `reviewers`, `sealers` and `builders` of the policy it decides by, and its `agent_shared_space` | — | `none` |
| `propose` | `candidate: Policy` | the approval id | `policy.version`, `policy.pattern`, `policy.agent-approver`, `policy.preset-unavailable`, `policy.ask-limit` | `recorded` |

- `link` and `console` hold `decide`, `ask`, `approve` and `withdraw`, and `admission` holds `trust`; `explain` answers any session about its own principal.
- Its checkpoint holds the first uses and the ask counts.
- Wiring: Views of `/sys/policy`, `/sys/approvals`, `/sys/principals` and `/sys/config/policy`; ports to `keys`, `journal` and `console`.

## `link`

Serves the link protocol on its transports, and `LinkSession` to resident agents ([transports](18-link.md#transports)). It keeps sessions, taints and the extraction ledger ([taint](19-oversight.md#taint)), request keys ([request keys](14-changes.md#request-keys)) and plans ([plans](14-changes.md#plans-and-steps)); what each principal's sessions received, extracted and spent outlives it at `/state/link/principals` ([growth and sharing](19-oversight.md#growth-and-sharing)). Its configuration is `LinkConfig` ([configuration](18-link.md#configuration)). Wiring: the `console` role's `read` and `write` for the serial transport; a `Listen` grant for port 7710, through which `net` carries the vsock and TCP transports ([network transports of the link](16-network.md#network-transports-of-the-link)); the `KeyUse` purpose `handshake`; ports to every other base instance.

## `console`

The human's trusted path at the machine. `console` drives the reserved lane of the `console` role ([Console](15-devices.md#console)); it prints the claim ([claim](19-oversight.md#claim)), notices and approvals, takes decisions with presence and PIN, and runs the emergency controls.

- The console is **dedicated** when `ConsoleConfig.dedicated` at `/sys/config/console` is true, by default outside `dev` mode on a machine with `nic` or a vsock device and on an unclaimed one; it is **shared** otherwise. A dedicated console reads with `read_reserved`, so every input line reaches `console` and none the link. A shared one leaves the input to `link`, which passes every input line starting `console ` to `console` and treats none as a request ([framing](18-link.md#framing)).
- Presence ([claim](19-oversight.md#claim)) is an answer typed at the console within its prompt's time. `console` writes through `write_reserved`, each output a block with the id `console`, and never prints a PIN.
- A freeze typed at the console commits as `system` with intent `console`.

| Line (after `console ` on a shared console) | Effect |
| --- | --- |
| `yes` | answers the prompt that waits |
| `claim <key>` | on an unclaimed machine, claims it for that Ed25519 public key, presence included ([claim](19-oversight.md#claim)) |
| `status` | prints `/live/status` and `/live/security` ([/live](13-tree.md#live)) |
| `approvals`, `show a<n>` | lists the pending approvals; prints one as [approval records](19-oversight.md#approval-records) renders it |
| `allow a<n> [for <s>]`, `deny a<n>` | reads a principal and its PIN, then decides `Once` or `HashFor(<s>)` ([decisions](19-oversight.md#decisions)) |
| `freeze agents`, `freeze egress`, `freeze all` | the [emergency control](19-oversight.md#emergency-controls) |
| `rollback`, `recovery` | reads the owner's PIN, then the control |
| `pin` | prints a nonce to set a [PIN](19-oversight.md#console-pins) |
| `recover` | in recovery mode, reads the recovery code and the new owner key ([recovery](19-oversight.md#recovery)) |

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `line` | `text::String` | — | — | `none` |
| `pin` | the principal, `nonce: Array[u8, 16]` | — | `policy.console-shared`, `policy.request-stale` | `restorable` |
| `freeze` | an `Action`, the principal, and for a request outside a session the `OversightRequest` and its signature | the commit | `auth.bad-signature`, `policy.not-human`, `policy.request-stale` | `restorable` |
| `claim` | the claim code, the owner key, the transport, `encrypt: bool` | — | `policy.already-claimed`, `policy.claim-code`, `policy.claim-declined` | `irreversible{actuate}` |

`link` holds `line`, `pin`, `freeze` and `claim`. `console` follows `/sys/approvals` and the `critical` events by [subscription](11-store.md#the-store-protocol): a dedicated console prints each pending approval once and each of these events, a shared one answers its lines alone. Wiring: the `console` role's `read_reserved` and `write_reserved`; ports to `policy`, `keys`, `boot`, `supervisor`, `store` and `journal`. The claim prints as:

```text
ok console claim: records 1
claim code: gove-paga-fezi-hise-tene-miga-dapi-losa-viho-rele-hale-gove, generation: 7, manifest: af3gp7asackvykf55j, kernel: agcgjamqtp6kwkmmlv, loader: aglsgbpvbmohxyjyml, machine: ts4u6ffjywy24zkd3ptzhnyqemne
ok console claim: records 1
```

## `admission`

Admits and removes bundles ([Code](10-code.md)).

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `admit` | `bundle: View`, reading the bundle blob alone, and `base: CommitId` | the admission record, and the drivers the load of its contributions would start ([matching](15-devices.md#matching)) | the codes of [admission](10-code.md#admission) | `recorded` |
| `remove` | `bundle: HashValue` | — | `code.in-use` | `recorded` |
| `recompute` | `changed: Option[u64]`, the commit that changed the policy | — | — | `recorded` |

The plan step `install` runs `admit`. `recompute` judges every admitted bundle again under the keys and, once its check of `changed` is done, the policy, as [provenance](09-authority.md#provenance) and [rotation and revocation](09-authority.md#rotation-and-revocation) state. Wiring: a View of `/sys/code`; Views reading `/sys/instances` and `/live/instances`, where `remove` finds the specifications and running instances naming a code hash; ports to `store`, `keys`, `policy`, `devices` and `journal`; the core's load-time registries; a `Control` grant with `lifecycle`, failing the instances of a bundle `recompute` refuses; and on a machine running the `nan` job, the job's toolchain, which the core runs over the workspaces admission serves (requires [N52](22-nan.md#n52)).

## `boot`

Generations, slots, the floor, owner and loader requests and the health gate ([Boot](03-boot.md)); it mirrors the boot record in `/sys/boot` ([/sys](13-tree.md#sys)).

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `install` | `manifest: Path` | the generation number | the codes of [generation operations](03-boot.md#generation-operations) | `restorable` |
| `rollback` | — | — | `boot.no-fallback` | `restorable` |
| `recovery` | — | — | — | `restorable` |
| `retire` | `generation: u64` | — | `boot.floor-too-high` | `irreversible{erase}` |
| `replace_loader` | `loader: Path`, `version: u32`, `signature: Signature` | — | `auth.bad-signature`, `boot.write-failed` | `irreversible{actuate}` |
| `replace_owner` | `key: Array[u8, 32]`, `recovery: Array[u8, 32]`, `signature: Signature`, `manifests: mem::List[Signature]` | — | `auth.bad-signature`, `boot.resign-required`, `boot.write-failed` | `irreversible{actuate}` |
| `claim` | `key: Array[u8, 32]`, `recovery: Array[u8, 32]` | — | `policy.already-claimed`, `policy.unclaimable` | `irreversible{actuate}` |
| `recover` | `code: Array[u8, 16]`, `key: Array[u8, 32]`, `recovery: Array[u8, 32]`, `manifests: mem::List[Signature]` | — | `policy.recovery-code-invalid`, `boot.resign-required`, `boot.write-failed` | `irreversible{actuate}` |
| `set_recovery` | `generation: u64` | — | `boot.not-good` | `restorable` |

- `install` serves the plan step `generation`. `rollback` and `recovery` serve owner sessions and `console` ([emergency controls](19-oversight.md#emergency-controls)); `replace_loader` follows [loader replacement](03-boot.md#loader-replacement), and `replace_owner`, `claim` and `recover` [owner key requests](03-boot.md#owner-key-requests), their `manifests` being the requested key's signatures over the manifests of the generations signed by `owner` that the boot record names, in generation order; `set_recovery` follows [generation operations](03-boot.md#generation-operations). `link` and `console` hold `claim`, and `console` `recover`.
- After a direct boot every operation fails with `boot.no-boot-volume` ([direct boot](03-boot.md#direct-boot)).
- Wiring: ports to `fat`, `power`, `supervisor`, `keys` and `journal`; a View reading `/data`, where `install` and `replace_loader` find their blobs, and one reading `/live/instances`, which the health gate watches; the `tpm` role.

## `clock`

Wall time ([wall clock](08-scheduling.md#wall-clock)), configured by `ClockConfig { sources: mem::List[text::String], authorities: mem::List[mem::Bytes] }` at `/sys/config/clock`: the host names of the network time sources, empty by default, and the DER certificates of the authorities trusted for them beside the public ones.

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `set` | `utc_ns: i64` | — | — | `restorable` |
| `sources` | — | each source with its offset, uncertainty, last reading and failure since | — | `none` |

- A network time source is a Network Time Security key establishment server (RFC 8915), on TCP port 4460 behind TLS 1.3. `clock` queries the NTP server it names, the source itself by default, with NTPv4 protected by NTS. A reading's uncertainty is its round-trip time plus the server's root dispersion.
- Each source is reached through the `Egress` grant the specification of `clock` holds under the source's host name, whose ports cover the key establishment's and the NTP server's.
- `clock` polls each source from its start on, 64 s after the first reading, then twice as long each time up to 1,024 s. It establishes keys again once the server knows none of its cookies; after an establishment that gave no reading it waits 10 s, then half as long again each time up to 5 days. A server asking for it (`DENY`, `RSTR`) is polled no more.
- Lazy as it is, `clock` starts at each boot of a machine that configures it.
- Outside an owner session, `set` asks the owner ([evaluation](19-oversight.md#evaluation)). Wiring: the `rtc` role.

A source's failure is a `net`, `nts` or `tls` code ([codes](16-network.md#codes), [codes](#codes)).

## `power`

Power off, reboot, and the settings of [frequency](08-scheduling.md#frequency) and [idle states](08-scheduling.md#idle-states).

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `off` | — | — | `fault.power-failed` | `restorable` |
| `reboot` | — | — | `fault.power-failed` | `restorable` |
| `configure` | `config: PowerConfig` | — | `schema.invalid` | `recorded` |

`off` and `reboot` run [power off and reboot](08-scheduling.md#power-off-and-reboot); `configure` writes `/sys/config/power`. Wiring: the kernel policies `power.idle` and `power.perf` ([kernel policies](04-kernel.md#kernel-policies)); a port to `devices.aml`.

## `net`

On a machine with `nic` or a vsock device, the network stack and the egress gate ([Network](16-network.md)), with the operation `configure` of [configuration](16-network.md#configuration) and the capabilities of the [egress gate](16-network.md#egress-gate) and [ingress](16-network.md#ingress). Wiring: the `nic` role; the root `Egress` and `Listen` grants.

## `infer`

Model inference. Its configuration `InferConfig { models: mem::List[Model] }` at `/sys/config/infer` names each model, `Model { name: text::String, server: Moniker, micros_per_1k_tokens: u64 }`, its name a `MODEL_NAME` ([origin labels](02-identifiers.md#origin-labels)), served by an instance implementing the `Infer` protocol of this section: an engine running on the machine, or an adapter that reaches a remote provider through its own `Egress` grant. Every output is `Untrusted`, labelled `model.<name>` ([origin labels](02-identifiers.md#origin-labels)), which its caller gains ([origin sets](19-oversight.md#origin-sets)); tokens and money are charged to the calling session ([budgets](18-link.md#budgets), [agent budgets](19-oversight.md#agent-budgets)).

| Operation | Arguments | Result | Failures | Reversibility |
| --- | --- | --- | --- | --- |
| `models` | — | each model, its server and price | — | `none` |
| `generate` | `model`, `prompt: Bytes`, `max_tokens: u32` | `Untrusted[text::String]` | `budget.exhausted`, the [`net` codes](16-network.md#codes) | `none` for a model whose server holds no `Egress` grant, `irreversible{emit,spend}` otherwise |
| `extract` | `model`, `input: Untrusted[Bytes]`, `schema: HashValue` | the construction text of a value of that schema, `Untrusted` | as `generate` | as `generate` |

`extract` serves [extraction](19-oversight.md#extraction): it asks the model for a value of the type the schema hash names (requires [N20](22-nan.md#n20)). Wiring: a port to each model's server.

## Jobs

A generation ships five jobs, admitted bundles of provenance `vendor` that the plan step `run` or the named operation starts ([jobs](06-execution.md#jobs)). Its kernel image runs `selftest`, `scrub` and `replay`, each the bundle whose code hash is that of the `CodeId` rooted at its name with the base bundle's code hash as its one code root ([genesis](13-tree.md#genesis)), and `nan`, whose code roots are the base bundle's code hash and the tree hash of the toolchain it runs:

| Job | Does | Input → result | Started by |
| --- | --- | --- | --- |
| `nan` | the NaN toolchain over a store tree: `check` in verify mode (requires [N26](22-nan.md#n26)), `verify`, `test`, `build` and lowering (requires [N44](22-nan.md#n44), [N52](22-nan.md#n52)); only on a machine with at least 4 GiB of RAM ([derived defaults](01-machines.md#derived-defaults)) | `NanRequest { command, tree, scope }` → `NanReport { verdict, records }` | `run` |
| `scrub` | verifies the store's checksums and blob identities ([scrub](12-store-format.md#scrub)) and the whole retained [audit chain](17-observability.md#audit-chain) | → `ScrubReport` | `store`'s `scrub`, `run` |
| `selftest` | checks that every base instance is `converged`, `/live/memory` sums to RAM, the policy record verifies, every grant lies within its parent and every specification's bundle is admitted | → a list of `Check { name, passed, detail }` | `run` |
| `bench` | measures the requirements of [Performance](21-performance.md#measurement) | `BenchRequest` → `BenchReport` | `run` |
| `replay` | re-runs a recorded transition on a fork ([replay](17-observability.md#replay)) | `ReplayRequest` → `ReplayReport` | `run` |

The `nan` job runs the toolchain bundle a generation ships, built against its kernel image's interface file ([development loader](03-boot.md#development-loader)). At start, on a machine with at least 4 GiB of RAM, the kernel isolates it and sets 896 MiB of frames aside, on which it runs each run in an [isolated space](04-kernel.md#isolated-spaces) of its own, one at a time. A run's arguments are the request's command and scope, a `build`, and a `verify` of a package, being against the running kernel's interface file. Its file system is the dir `tree` names in the job's file view, empty for its root, holding in memory the toolchain's user directory `home` and, at its root, the toolchain's tree hash as `image.ntree` and the interface file as `kernel.nlif` ([NaN 36 §Toolchain hash](https://github.com/nan-language/nan/blob/main/docs/spec/36-builds.md#toolchain-hash)); its other services are those of the job's world. The report's `verdict` is the last line the toolchain writes to its standard streams, and `records` the lines before it. A `build` that passed also writes, beside the images NaN writes in `.nan/images/<target>/`, the [bundle file](10-code.md#bundle-file) `<package>.bundle` of what it built, carrying the sources of its closure, and records it as written. Admission has the core run the job's toolchain over a workspace in its own memory holding a bundle's sources, one run at a time with the job's, and keeps the results of its latest checks ([admission](10-code.md#admission) step 4).

## Classical equivalents

NaN OS has no executables; link requests ([verbs](18-link.md#verbs)) replace the classical utilities, a `plan` taking effect by `apply <plan>`:

| Classical | Request |
| --- | --- |
| `ps` | `get /live/instances` |
| `top` | `find from /live/accounts order cpu_ns desc limit 10` |
| `systemctl start` | `call supervisor launch(<moniker>)` |
| `kill`, `systemctl stop` | `call supervisor stop(<moniker>)` |
| `systemctl restart` | `call supervisor restart(<moniker>)` |
| `cat`, `ls` | `get <path>` |
| `cp`, `rm` | `plan [write <path> <value>]`, `plan [delete <path>]` |
| `journalctl`, `dmesg` | `find from /journal/log`, `find from /journal/events` |
| `strace` | `watch /live/instances/<moniker>` |
| `gdb` | `history <moniker> --replay <seq>` |
| `apt install` | `plan [install <bundle>, write /sys/instances/<moniker> <spec>]` |
| `git log`, `git revert` | `history <path>`, `undo <commit>` |
| `sudo` | an [approval](19-oversight.md#approvals) |
| `useradd`, `passwd` | `call keys enroll(...)`, `call keys rotate(...)` |
| `chmod`, `chown` | `plan [grant ...]`, `plan [revoke ...]` |
| `crontab` | `apply <plan> --when <time>` |
| `shutdown`, `reboot` | `call power off()`, `call power reboot()` |
| `lspci`, `ip addr` | `get /live/devices`, `get /live/net` |
| `fsck`, `df`, `free` | `call store scrub()`, `call store stats()`, `get /live/memory` |
| `date` | `call clock sources()` |
| `ssh` | a link session over TCP ([network transports of the link](16-network.md#network-transports-of-the-link)) |

## Codes

| Code | Meaning | Section |
| --- | --- | --- |
| `nts.malformed` | an answer breaking RFC 8915 | [`clock`](#clock) |
| `nts.refused` | a key establishment answered with an error or a warning | [`clock`](#clock) |
| `nts.unsupported` | a server without NTPv4 or AEAD_AES_SIV_CMAC_256, or a critical record `clock` does not know | [`clock`](#clock) |
| `nts.timeout` | no answer within 20 s to a key establishment, 5 s to a query | [`clock`](#clock) |
| `nts.unsynchronized` | an NTP server without synchronized time | [`clock`](#clock) |
| `nts.stopped` | an NTP server asking to be polled no more | [`clock`](#clock) |
| `tls.malformed` | bytes breaking the form of TLS 1.3 | [`clock`](#clock) |
| `tls.unexpected` | bytes breaking the order of TLS 1.3 | [`clock`](#clock) |
| `tls.unsupported` | a server without X25519, `TLS_AES_128_GCM_SHA256` and `TLS_CHACHA20_POLY1305_SHA256`, or without the protocol asked for | [`clock`](#clock) |
| `tls.forged` | a signature, tag or MAC that does not verify | [`clock`](#clock) |
| `tls.unknown-authority` | a certificate no trusted authority issued | [`clock`](#clock) |
| `tls.certificate-expired` | a certificate out of its validity by more than the clock's uncertainty | [`clock`](#clock) |
| `tls.certificate-refused` | a certificate not made for the server's name or for this use | [`clock`](#clock) |
| `tls.alert` | an alert of the server | [`clock`](#clock) |
