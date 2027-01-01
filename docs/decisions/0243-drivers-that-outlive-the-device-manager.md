# 0243. Drivers that outlive the device manager

Status: accepted

## Context

Chapter 15 has `devices` record the specification and the grants of each driver in the tree, bind the recorded drivers again at each boot, and bring each device to its binding in `/sys/config/devices`. The tree lies on a disk that only a driver reaches, so some drivers run before it can be read. And `devices` restarts like any instance, by an order, after a crash or for another bundle, while the store's disk, the boot volume and the console are in the hands of drivers it started before.

## Decision

`devices` is the package `manager`, above the store and the admission records it reads.

- **The runner's list of the instances below `devices` is the truth.** At its start `devices` asks the runner for them, with the device each holds and its role; it takes back those whose device it finds and deletes the others. A volume view it takes back is told its range again, as at each of its own restarts.
- **A driver starts first and is recorded after.** The runner creates it with its grants under numbers of its own. `devices` then brings the tree in line in one commit: the specifications that differ, the grants they lack, the removal of those no instance runs under. The runner takes the recorded numbers in place of its own, and the driver goes on.
- **`devices` determines a driver's specification but for the fields an owner adjusts**: its budget, share, restart, handlers and `stopped`. `os` states which, for `devices`, which takes them from the recorded specification, and for the link, which refuses a plan that changes another.
- **The grants of drivers come from the root grant.** A device lies within no grant of `devices`, which reaches devices by the device root.
- **Until the tree can be read, only what the boot needs is bound**, by default: disks, UARTs, entropy sources and TPMs. A NIC its binding leaves unbound never runs, not for a moment at each boot either.
- **`devices` follows its configuration by a subscription of its own.** `bind`, `unbind` and `power` commit the binding and answer once the device stands by it.
- **An entry counts once its source is known.** The entries of the kernel image are those the registry holds before the core loads any bundle; another is an admitted bundle's. The first pass that loads the contributing bundles comes before the network, the link and the console start, so that they find the devices their configuration gives.

Alternatives rejected:

- **`supervisor` reconciling the instances below `devices` like the others**: it would create and delete drivers while `devices` binds them.
- **Finding the running drivers in `/live/devices`**: a crash may fall between the creation of a driver and the publication of its device's record.
- **Recording a driver before it starts**, but for those of the boot: two paths for one act, of which the boot needs the first.
- **Counting the work under way** to know when the devices are settled: a cancelled task leaves a counter wrong; each device says what is under way for it.

## Consequences

- Bindings, specifications and grants of drivers outlive a boot, which ADR 0062 left open.
- An undo leaves the commits by which `devices` records its drivers alone: they follow the binding it takes back.
- At a boot of another generation a specification outside the genesis record that names the former base bundle names the new one.
- The drivers of a first boot take the first grant numbers after those of genesis, before any a plan makes.
- The boot and store disks keep their drivers while they hold the volume roles: another binding for them fails until the next boot.
