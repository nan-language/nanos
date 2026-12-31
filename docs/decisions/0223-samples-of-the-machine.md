# 0223. Samples of the machine

Status: accepted

## Context

Chapter 17 keeps a `MachineSample` of each second in which a CPU ran: the CPUs' time, interrupts and wake-ups, the memory, what the store did and what each network interface carried. ADR 0059 kept none and sampled the accounts on a timer of a second, which wakes an idle machine for ever, while chapter 08 has the core arm no timer on one. Keeping a sample is work of `journal`, `store` and the drivers, so that a sample kept each second makes the next second one to sample. The counts of a device, of the store and of an interface are made in domains that may trap or be replaced, and outlast them.

## Decision

- **Counted where it happens.** The core shares atomic counters with what does the work: one set per bus path with its drivers, their interrupt fns and the keeper, one count of interrupts per CPU, one set with the `store` instance, and one per interface behind `net`'s capability to count its transfers. Alternative rejected: asking each instance at each sample, a message per instance and second, whose answer is lost with an incarnation that traps.
- **Deferrable sampling.** One task of the core samples each second on an account whose timers never wake a CPU. The scheduler's `idle` hook notes that the machine rests, no CPU working and no timer due within 1 s, and the first switch after it stirs the sampler, which then samples the second the rest began in. Alternatives rejected: a timer per second, a wake-up a second for ever; and noting the rest in the sampler, which would have to look at the CPUs again after each second.
- **Samples of their own keeping wait.** The samples of a second in which only the instances that keep samples worked, another working when it takes a message or runs for 1% of a CPU, are held in the core until another second gives some or 60 wait. Alternative rejected: holding only those of seconds in which no other account was charged, which an instance waking to look at its channels ends.
- **Streams.** `/journal/metrics/machine` holds one stream per resolution beside those of the accounts, each a hundredth of `/journal` out of the metrics' share, and one merge serves both kinds of samples.
- **Facts told by records.** The core's board composes `/live/machine` when it is read: `storage` from the record of the unit holding the store, `power` from the devices listed, and the epoch of the checkpoints of instances that state none follows. Alternative rejected: `devices` and `store` writing `/live/machine`, a record of three writers.

## Consequences

- Superseded in ADR 0059: that every second is sampled, that no `MachineSample` is taken and that samples hold no wake-ups, I/O or network bytes.
- `CpuSample.interrupts` counts the interrupts of devices: NaN's runtime tells no count of the timer interrupts and inter-processor interrupts a CPU takes.
- Samples that wait are lost when the machine stops.
- An entry of a stream holds at most 64 KiB, which bounds a sample to 768 CPUs and 32 interfaces.
