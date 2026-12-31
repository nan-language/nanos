# 0219. Generations merge into the branch

Status: accepted

## Context

The boot of a new generation wrote the principal, bundle and component of the base instances' specifications, and nothing else. A generation that wires a base instance to another, grants it something or declares a dir could not reach a machine already installed: its new kernel ran with the wiring and grants of the generation the machine was installed with. Copying the new genesis over the branch would undo what the owner changed. Grants were numbered in the order the code built them, so a grant added in the middle renumbered the others.

## Decision

- **The branch keeps the definition it was brought to.** The genesis record separates what the generation defines, its `Definition`, from what it ships: the admission records and types. The store writes the definition at `/sys/genesis` with genesis and with each generation's commit.
- **Three-way merge.** At a boot whose definition differs from the one the branch holds, each specification field, wire, grant, declaration, configuration and principal's record takes the new definition's value where the branch still holds the former definition's, and keeps the branch's value otherwise. Base instances and grants the definition no longer lists go.
- **The image's code always.** The principal, bundle and component of a base specification follow the running image at every boot, since the kernel runs no other.
- **Fixed numbers.** A base grant's number names one field of one base instance in every generation. The kernel image's grants have the numbers below 1,024, a machine's own start there. A grant a generation adds takes a number none gave before.
- **The policy is not merged:** the owner signs it.

Alternatives rejected:

- **The former genesis record read from the boot volume:** the slot it lies in may have been replaced, and a revert of the generation's commit must take the definition back with it.
- **The genesis commit #1 as the former definition:** history thins, and a machine passes through more than two generations.
- **The whole genesis record in the tree:** the admission records are already in `/sys/code`.

## Consequences

- Reverting a `generation <n>` commit takes the definition back too, so the next boot brings the changes again.
- What an owner changes in a base specification is no longer followed by generations, field by field.
- A machine installed before this decision numbers its base grants in the former order and its own from 54, so its next generation's grants may meet them: the trial then fails its health gate and the machine returns to its generation.
- `/sys/genesis` holds the vendor's part of the machine only: the owner's records are given to the store apart ([ADR 0169](0169-generations-built-on-the-host.md)).
