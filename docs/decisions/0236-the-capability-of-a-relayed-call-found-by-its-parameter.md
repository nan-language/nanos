# 0236. The capability of a relayed call found by its parameter

Status: accepted

## Context

An instance in an isolated space calls through a gate, a source or a store View by a crossing call whose handles are the other capabilities the call names, and the kind puts its own among them in the call it hands the target's runner ([0165](0165-capabilities-in-calls-of-isolated-instances.md)). An encoded call writes each capability as its index among the handles, which stand in the order of the parameters' names: the View comes after the `reader` of `sealed`, the `port` of `subscribe` and the `source` of `merge`.

## Decision

Each kind names the parameter its protocol's operations take its capability by: `gate`, `source` or `view`. Its code in the isolated space and the core each read, in the encoded call, the index that parameter holds: the former takes the space's own capability out of the handles there, and the latter puts the core's in. The core refuses a call without that parameter, or whose index lies past the handles.

Alternatives rejected:

- **Every handle passed, the space's own among them:** a program would name one grant's View in a call through another's, whose port reads the standing of its own grant alone ([0218](0218-capabilities-stand-on-their-grant.md)), and use it after its revocation.
- **Parameters named so that a kind's own comes first:** nothing would hold the next operation to the rule, and a call breaking it reaches its target with two capabilities exchanged.

## Consequences

- Supersedes 0165's order of the handles, the View first and then those the call names.
