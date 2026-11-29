---
layout: default
title: Relational State Meshes
---

# Relational State Meshes

## An evolving-state internet across everyday devices

**Version 1.1 · Research proposal · November 28, AD 2026**

[Standalone preface](preface.html) · [Known gaps and open questions](research-questions.html) · [Repository](https://github.com/lukeferrellstudio/Full-Internet-Mesh) [Relational State Meshes](relationalstatemeshes.md)

## Preface: the central invention

The central proposal is to separate **informational awareness from physical possession of information**. Each participating device maintains a compact, evolving relational state that helps it discover relevant information. Exact content remains distributed across the mesh and is fetched when needed.

Imagine 100 million handheld devices contributing storage, computation, and connectivity. New information and changes propagate as compact updates between peers. Those updates reshape local states, potentially allowing devices to discover relevant material without carrying every underlying object or a complete global catalog.

This applies to **any digitally representable information**: documents, code, records, observations, messages, images, audio, video, and changing application state. The proposed combination of bounded relational state, incremental propagation, and associative discovery is the subject of this research. The three-dimensional lattice is a candidate mechanism within that architecture.

The goal is an **evolving-state internet** whose participants maintain useful, partial awareness of a much larger information environment. The unresolved challenge is turning that awareness into reliable discovery and exact retrieval under real storage, bandwidth, energy, and connectivity limits.

![Two layers of the proposed mesh: compact awareness updates between devices, and exact content retrieval from distributed storage.](assets/images/mesh-architecture.svg)

*Conceptual architecture. Arrows show proposed message paths, not measured network performance.*

## 1. What is established, proposed, and unknown?

| Status | Meaning in this proposal |
| :--- | :--- |
| Established building blocks | Content hashes, peer lookup, replicated state, gossip dissemination, and erasure coding provide useful starting points. Their guarantees depend on their specific protocols and assumptions. |
| Proposed integration | Bounded relational state on devices, updated through compact messages, supports associative discovery alongside a separate exact retrieval layer. |
| Research hypothesis | A spatial lattice and relational readout may retain useful discovery signals more efficiently than alternative summaries under some workloads. |
| Unproven outcome | Reliable semantic routing, useful long-term memory, and practical operation across 100 million mobile devices remain to be demonstrated. |

This document specifies a direction and a test program. It does not claim a working implementation, a measured compression advantage, or a complete replacement for existing internet infrastructure.

## 2. Three cooperating layers

| Layer | Stores or computes | Necessary accounting |
| :--- | :--- | :--- |
| Relational awareness | Bounded summaries of subscribed topics, recent changes, and possibly routing hints | State size, precision, false positives, missed results, and freshness |
| Protocol and discovery | Decoder or model, peer contacts, identities, version metadata, candidate manifests, and lookup rules | Model size, routing tables, logs, indexes, signatures, and update costs |
| Exact content | Objects or reconstructable shards, addressed by cryptographic hashes | Storage, redundancy, repair traffic, retention, and online availability |

No single small cube is assumed to contain an exact global index. Any content identifiers, manifests, or peer tables held outside it count toward the full system budget. Large shared models also count, including their distribution and upgrades.

### From a new object to an exact result

1. **Publish:** a device stores an object, computes its content hash, and creates versioned metadata. Durable publication requires enough peers to accept the object or its shards.
2. **Advertise:** a bounded update describes the change to relevant peers. Topic selection, quotas, expiry, and duplicate suppression control its spread.
3. **Discover:** a query interacts with local relational state to propose topics, candidate objects, or peers worth asking. This semantic step is the main experimental component.
4. **Resolve:** a separate lookup mechanism resolves a candidate identifier to providers and a manifest. A conventional distributed hash table is a practical baseline.
5. **Retrieve and verify:** the requester fetches sufficient data, reconstructs if needed, and verifies the content hash. Author signatures and version rules establish provenance; a matching hash alone does not establish truth.

**Semantic Routing Gradients** is a working name for a possible mechanism that uses local state to choose promising peers. A semantic similarity score does not automatically provide a network route. The project must define the score, how neighbors advertise useful state, how forwarding makes progress, and how searches escape loops or dead ends.

## 3. The lattice and its information budget

A 10 × 10 × 10 lattice has 1,000 voxels. With three 8-bit channels per voxel, it contains **24,000 bits = 3,000 bytes** before metadata. Its physical configuration count is exactly 2^24,000.

Reading different paths through the same cube can generate many sequences. Those sequences share the same stored values. Counting paths or possible interpretations does not increase the independent information physically stored in the cube. If a path key, decoder, model, or external database supplies additional information, that information belongs in the accounting.

| Candidate mechanism | What it might contribute | What must be demonstrated |
| :--- | :--- | :--- |
| Local and skip-path traversal | Structured readout of distributed patterns | Better discovery per total byte and unit of computation |
| Rule-constrained transitions | Compact representation of predictable changes | Explicit transition rules and cost of exceptions/history |
| Complex-valued channels | Phase-sensitive representation and readout | Defined encoding, numerical precision, and measured retrieval benefit |
| Topological features | Summaries that tolerate selected perturbations | Which invariants retain useful information and at what cost |

The earlier path-count expression mixed possible paths with independently stored states. It is not a capacity multiplier. The earlier self-avoiding-walk constant for a six-neighbor cubic lattice also cannot be applied to a 26-neighbor lattice. Neither quantity establishes an encoding advantage.

Neural-network weights illustrate how learned structure can support generalization, but they are not a lossless archive of all training information. Similarly, a bounded relational cube may summarize patterns while losing details. Exact facts and files require the separate content layer.

## 4. How state might evolve

A candidate real-valued update is:

```text
v_next = Q(tanh(A v + B u - γ L v))
```

Here, `v` is the local state, `u` an accepted update, `A` a mixing or retention operator, `B` an input projection, `L` a positive-semidefinite graph Laplacian, `γ ≥ 0` a coupling strength, and `Q` the chosen quantization rule. This is an experimental family, not a completed protocol. Complex-valued variants need separate definitions and analysis.

The negative Laplacian term expresses diffusive coupling under this sign convention. For fixed operators, real-valued `tanh` before quantization, and an identical input, `||A - γL||₂ < 1` is a sufficient contraction condition for that update map. A bound on `A` alone is insufficient for the combined operator. Quantization, changing operators, message order, and different inputs require additional analysis. Bounded numerical values do not establish preserved information, semantic usefulness, or agreement between peers.

A dense 3,000 × 3,000 float32 matrix occupies **36 MB**. A vector of 3,000 float32 values occupies **12 KB**, while 3,000 complex64 values occupy **24 KB**. Returning to a 3 KB state requires quantization, with its error measured. Sparse, structured, shared, or implicit operators could reduce cost, but must be specified.

### Agreement and individual state are different requirements

Devices can hold different topic subscriptions and different lossy awareness states. They still need interoperable schemas and a reliable way to resolve exact objects and versions.

Where replicas must agree on records, use an explicit merge or ordering protocol. Nonlinear updates are generally sensitive to arrival order; replaying the same events in another order may produce another cube. Delta-state CRDTs offer an established approach for suitable replicated data types, but an arbitrary nonlinear cube update is not automatically a CRDT. [1]

## 5. A scenario with 100 million handheld devices

The following is capacity arithmetic, using decimal units. It is a scenario, not a claim about adoption, available storage, or the size of the world's archive.

| Contribution per device | Devices | Aggregate raw capacity |
| :--- | ---: | ---: |
| 100 MB | 100 million | 10 PB |
| 1 GB | 100 million | 100 PB |
| 20 GB | 100 million | 2 EB |
| 50 GB | 100 million | 5 EB |
| 20 GB | 1 billion | 20 EB |

**20 EB is 0.02 ZB.** The earlier draft incorrectly treated this scale as sufficient for a multi-zettabyte archive. No claim about storing the entire internet follows from these totals. Usable unique capacity is lower after redundancy, metadata, reserved space, and retention policies. Online retrievability also depends on which devices are reachable and where each object's shards reside.

For illustration, three full copies of every object would reduce a 10 PB raw pool to at most about **3.33 PB of unique payload**, before other overhead. Erasure coding changes that tradeoff; it provides recovery only while enough valid shards remain available.

![Capacity examples for 100 million devices: 100 MB each yields 10 PB, 1 GB yields 100 PB, and 20 GB yields 2 EB. A separate bandwidth example shows the cost of sending every update to every device.](assets/images/mesh-scale.svg)

### Small updates still have a global cost

Broadcasting one 256-byte update to 100 million devices requires about **25.6 GB of aggregate delivered payload**, before duplicates and protocol overhead. At 1,000 such events per second, each device would receive **256 KB/s**, or about **22.1 GB/day**, and aggregate delivery would reach **25.6 TB/s**.

The design therefore needs selective dissemination: subscriptions, domains, regional neighborhoods, aggregation, and demand-driven queries. A device's useful awareness will be partial. Broad reach is a network property to investigate, not a promise that every phone continuously processes every event.

Logarithmic dissemination rounds in favorable gossip models do not imply logarithmic total network traffic. Real performance depends on topology, fan-out, loss, churn, partitions, duplicate suppression, and phone background-execution limits.

### What kind of mesh?

The initial prototype can operate as a peer overlay over existing internet connections. Direct local radio links and store-and-forward encounters are additional transport possibilities. An internet overlay still relies on underlying connectivity. An independent radio mesh needs adequate physical paths, radio capacity, gateways where applicable, and explicit delay expectations. Naming either system a mesh does not supply those links.

## 6. Known gaps and scientific mysteries

The full [research agenda](research-questions.html) separates **19 engineering gaps** from **14 scientific questions**. The most consequential are:

- How a lossy relational state produces candidates that can be resolved to exact content.
- Whether semantic routing makes reliable progress through peers whose states differ.
- How much useful information survives repeated updates, and which information is forgotten.
- Whether a three-dimensional lattice outperforms simpler summaries with equal total resources.
- How the network limits spam, poisoning, forged identities, and repeated replay.
- How it handles partitions, rare content, mobile battery limits, and long-term repair.

Signed messages identify keys; they do not prove independent people or truthful observations. Damping repeated signals cannot replace event deduplication or Sybil resistance. A public mesh should also make its publication model explicit: a correction or tombstone can change cooperative feeds, but cannot guarantee erasure of copies already distributed.

## 7. The first experiment

Start with a reproducible simulator and a declared corpus containing text, structured records, code, and media metadata. Use exact object hashes as ground truth. Run small correctness cases before increasing the simulated population; large-scale simulation alone does not establish mobile feasibility.

| Experiment | Comparison | Report |
| :--- | :--- | :--- |
| Associative discovery | Lattice vs equal-budget vector summary and conventional index/sketch | Recall, precision, false positives, bytes per successful discovery |
| Exact resolution | Semantic proposals plus hash lookup vs ordinary hash lookup with known IDs | Lookup success, hop count, latency, failed providers |
| Evolving memory | Ordered, shuffled, duplicated, and lost updates | Drift, reproducibility, recall by age, forgetting behavior |
| Churn and partitions | Multiple uptime and failure-correlation patterns | Retrieval availability, recovery time, repair traffic |
| Adversarial traffic | Replay, fabricated updates, and many malicious identities | Resource amplification, poisoning impact, rejection accuracy |
| Device feasibility | Measured runs on real handheld devices | Battery use, memory, CPU time, thermal effects, background traffic |

Predeclare datasets, budgets, and success thresholds. Count all models, indexes, routing metadata, and repair traffic. Release seeds and raw measurements. The next milestone is a repeatable end-to-end demonstration: publish an object, propagate an update, discover it from another peer, and retrieve verified bytes under loss and churn.

## 8. Related foundations

1. Paulo Sérgio Almeida, Ali Shoker, and Carlos Baquero, [Delta State Replicated Data Types](https://arxiv.org/abs/1603.01529). A foundation for incremental replicated state with explicit merge and dissemination properties; not a proof of convergence for the proposed nonlinear lattice.
2. Petar Maymounkov and David Mazières, [Kademlia: A Peer-to-peer Information System Based on the XOR Metric](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia.pdf). A concrete baseline for peer lookup by identifiers; semantic routing remains a separate proposed component.

These foundations help distinguish established components from the proposed integration. A broader prior-art review and measured comparison are still needed before asserting novelty or superiority.

---

The project's ambition is a shared, evolving information environment sustained by everyday devices. Its central test is whether bounded local awareness can make a distributed body of exact information usefully discoverable at a practical cost.

<meta name="google-site-verification" content="AzkITxRXrDqBoxsbuh_W4DbR6m4XM0apkyDfPNGRV0I" />

<link rel="canonical" href="https://lukeferrellstudio.github.io/Full-Internet-Mesh/" />



