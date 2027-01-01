# 0246. Ports joined by the operations of their protocols

Status: accepted

## Context

Chapter 07 lets a wire join two protocols when each operation its port carries has the same operation hash in both, or types that accept one another. The protocol hash covers every operation, so it changes with each one added. The runner, the previews of `link` and the switch of generations asked for equal protocol hashes, or for a client protocol the kernel image lists for its component: every release of a program's protocol parted it from its clients, and every release of a base protocol parted all programs from the base instances.

NaN's artefacts tell the operation hashes of each protocol, and std tells none of them at run time. The schemas of the protocols a bundle's ports call come with [nan-language/nan#368](https://github.com/nan-language/nan/issues/368).

## Decision

- **Admission records list protocols.** The record of a bundle gives, for each protocol its components serve or its ports call, the name and the hash of each operation. The base bundle's lists every protocol of the kernel image, since base instances call the ports they are given.
- **One rule judges every port.** A client protocol reaches a server protocol when each operation under the port's mask has one hash in both. The core applies it at each Env build, from the protocols it reads with a bundle's code and, for the base bundle, at boot. `link` applies it to the wires of a plan and of a new generation, from the records in the tree.
- **The protocol stays at the port.** Operations of one hash have one encoding, so past its port a call is one of the server's protocol. Intakes, recordings, dead letters and replays hold no protocol hash, and no component is given the schemas of its clients' protocols.
- **A port outlives the releases of its target.** The protocols it takes can change while it is held, so the copies of it that others hold, such as the subscriptions of the store, go on when its target changes bundle. It ends with its wire, when the wire changes, and with its target.
- **An update waits for its peers.** A commit may move both ends of a wire, in any order. The update that comes first asks for its port again for up to 5 s.

Alternatives rejected:

- **Reading the types of operations from the texts of API snapshots**: the kernel would hold a second implementation of NaN's schemas.
- **Minting a new port at each release of the target**: the copies other instances hold would end with every live update.
- **Ordering the updates of a commit by their wires**: wires may form a cycle.
- **Judging the clients again at each change of their server**: the plan that changes it is refused when a wire would no longer join, and a call whose encoding does not decode fails alone.

## Consequences

- An operation whose types gained a field keeps apart the releases before and after it until NaN OS reads the schemas of client protocols.
- `update` and `generation` no longer ask for equal protocol hashes, as ADRs 0124 and 0170 have them.
- A message a program sent itself before an update is lost, and told by `port.undecodable`, when its new code no longer has the operation.
- On a machine started without the genesis record of its build, the base bundle lists no operation, and wires join by protocol hashes alone.
