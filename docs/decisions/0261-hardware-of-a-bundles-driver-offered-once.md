# 0261. Hardware of a bundle's driver offered once

Status: accepted

## Context

Chapter 15 gives a driver the register windows, interrupt bindings and DMA rings of its device. A driver of the kernel image has them as linear fields of its Env, which the kernel builds from the function it claims. The Env of a component that a bundle exports cannot be linear in NaN (nan-language/nan#375), and the kernel does not know the fields a bundle's driver makes of its function.

## Decision

- **Claimed before the start.** The kernel claims the device before an instance of a bundle's driver starts, with what abandons the instance's domain. A device that is gone or held fails the start, as it does for a driver of the image, and a DMA fault or an unplugged device ends the instance from its first moment on.
- **Offered once.** In the field of its `Device` grant the instance receives a `devices::Hardware`, whose `claim` gives the hardware to the first that asks. A keyed task of the driver takes it, holds what it makes of it, and serves the driver's handlers over a channel. What nobody took returns to the keeper when the instance ends.
- **In the shared space alone.** An instance in an isolated space keeps the plain claim of its grant, which does not cross into the space, so its Env is refused as incomplete: nothing maps a device there (nan-language/nan#376).

Alternatives rejected: a capability claiming from the keeper whenever the driver asks, which would call a driver healthy that has no device; the hardware behind a lock or a cown, which hold no linear value.

## Consequences

- Each operation of a bundle's driver on its device goes through the keyed task that holds it.
- The release of what a driver took too late is the driver's: `claim` takes the function that gives it back.
