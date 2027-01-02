# 0260. Configuration of what starts before the store

Status: accepted

## Context

An instance's Env is built with its configuration record, which the runner reads in the store as the instance starts. The drivers of a boot start before the store, which needs some of them, so that the settings chapter 15 lets a person give a console's line could not reach its driver. A subscription of `supervisor` tells it of the records changed while the machine runs, not of those an earlier boot wrote.

## Decision

- **A start never waits for a store that has not started.** A driver started before it reads no record and runs on its defaults: a UART keeps the line as the firmware left it.
- **`supervisor` has the drivers take their records once the store answers**, in the step of the start order that brings devices to their bindings, before `link` and `console` start on them. It orders an Env rebuild, as for a record that changed.
- **The runner rebuilds an Env only for another record.** It keeps the number of the commit that wrote the record each Env was built from, and compares it with the record as it stands when a rebuild is ordered. A driver that started after the store, or a restart of `supervisor`, costs no restart of a driver, nor does an instance created in the commit that writes its record.

Alternatives rejected: a View of its record in the driver's Env, which would have drivers depend on the store that depends on them, and apply a record by another rule than every other instance; `devices` reading the settings and handing them over with the device, a second way to configure an instance; waiting for the store in the driver's start, which the boot disk's driver cannot.

## Consequences

- At a boot with a record, the driver of the console restarts once before anything uses it.
- The output the core itself writes before then goes out with the firmware's settings.
