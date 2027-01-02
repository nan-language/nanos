# 0259. Link power told to the driver

Status: accepted

## Context

Chapter 15 has the driver of a block device enable the power management of its PCI Express link under `PowerPolicy.Auto`. NaN gives this operation to the holder of the function alone, which is the driver, while the policy lies in `/sys/config/devices`, which `devices` reads and a person can change at any time.

## Decision

- **A flag beside the function.** The keeper hands a driver, with its function, a `devices::LinkPower`: whether the link saves power, and a signal posted at each change. `devices` orders the keeper to set it when a block device's driver runs and when its policy changes, and the keeper keeps it for the device's next driver.
- **The driver writes the link.** It does so as its instance resumes, and a keyed task turns each change into a message of its own. A link with nothing to manage, such as that of a device of the root complex, is left alone.

Alternatives rejected: a configuration record of the driver, whose change would restart the driver of the disk the machine boots from; an operation of `Block`, which every holder of a port on the driver could call; a policy read only as the driver starts, which would leave a change without effect until the next boot.

## Consequences

- Drivers of the other classes are handed the flag and leave it.
- The order of `devices` and the start of the driver need none between them: the flag set before the driver runs is read as it resumes, and one set after is a change.
