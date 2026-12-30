# 0203. Subscriptions held by the core

Status: accepted

## Context

`supervisor`, `policy`, `net`, `link` and `console` follow their records through subscriptions, and a trial branch taken into `main` runs as `main` from then on. `store` held both in its memory: once it restarted, nobody followed anything until the next reboot, and a trial that had ended began again. `store` keeps no checkpoint, being where checkpoints are kept, and a port does not persist.

## Decision

The core holds the subscriptions, each with the last commit it knows of, and the trial branch taken, for the time of a boot; `store` reaches them through a capability of its Env. Once mounted, it tells each subscription of the commits an earlier incarnation left it without word of, with the paths they changed. A View makes a read that a stop of `store` ended once more.

Alternatives rejected:

- **Subscribing again:** every subscriber would have to learn of the restart, from a request that waits for it, then read again all that it follows.
- **Reading again until it succeeds:** a read that stops the store would keep it stopping.

## Consequences

- What follows the store does not notice its restarts.
- An instance that restarts is still told through the subscriptions of its earlier incarnations, whose Views and port it keeps, and ignores what they tell. An instance holds 128 subscriptions at most, the oldest ending first, so that they do not fill the memory of the core.
