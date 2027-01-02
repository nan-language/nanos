# 0258. Vectors placed by count

Status: accepted

## Context

Chapter 04 puts the vector of a device's only queue on the CPU of the device's NUMA node holding the fewest device vectors. A driver takes its vectors itself, through the function it holds, each on the CPU it names (`PciFunction.msix` and `.msi` of NaN). Only the keeper, which hands functions to drivers, knows the CPUs' nodes and the vectors of the other devices, and only the AML evaluator can read the proximity domain of a root bridge.

## Decision

- **The counts live beside the devices'.** `devices::Tallies`, which the keeper holds, has a seat for each CPU: its node and how many vectors of devices it holds. The tally a driver is handed with its device counts its vectors on them, those of its per-CPU queues included, and places the others: it counts the vector on the CPU it chooses in one atomic step, so that two drivers that start together do not both take the same one.
- **The driver asks when it takes the vector.** Only it knows how many it takes and which belong to a queue of a CPU.
- **A device lies where its root bridge does.** `devices.aml` lists the root bridges of its namespace with their segment, first bus and `_PXM`, and `devices` tells the keeper, as it does with the external-facing ports. Where the node is unknown or holds no CPU, every CPU is taken into account.
- **A device's vectors are counted until the keeper has its function back.** The next driver starts with none.

Alternatives rejected: placing by the interrupts each CPU took, which would have to move vectors in use and which the runtime of NaN does not tell; the keeper choosing one CPU when it hands the function over, which would count a vector for a driver that names all its CPUs; a CPU drawn from the device's path, uneven on a machine with few devices.

## Consequences

- The vectors the keeper takes itself, for hot-plug ports and the faults of the IOMMUs, stay on the boot CPU and are not counted: no driver asks for them.
- NaN delivers the line of a platform device to the boot CPU; a driver of one counts it there.
- A vector already on its CPU stays there when another driver ends.
