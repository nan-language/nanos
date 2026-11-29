# 0183. The console's default in dev mode, and the nic condition

Status: accepted

## Context

Chapter 20 dedicates the console by default on a machine with `nic` or a vsock device, and chapter 18's sandbox binding shares it, though the sandbox machine has a NIC: its serial console is the link agents and the transcripts use. Chapter 01 makes `nic` a condition holding while `devices` has an Ethernet NIC bound, which the kernel cannot measure at its start.

## Decision

- In `dev` mode the console is shared by default, whatever devices the machine has.
- Outside `dev` mode it is dedicated by default when a device holds the `nic` role as the console starts, a NIC or a vsock device, and on an unclaimed machine.
- The kernel reads the role from `/live/devices` when it starts `console`; `/sys/config/console` overrides the default either way.
- `net`, which sees its interfaces' media, holds `conditions.nic`: it publishes `/live/machine` again, with the facts the kernel measured, whenever whether an Ethernet interface runs changes.

## Consequences

- A NIC bound after the console started changes its default only at the console's next start.
- `conditions.nic` is false until `net` runs an Ethernet interface, whatever driver it has.
