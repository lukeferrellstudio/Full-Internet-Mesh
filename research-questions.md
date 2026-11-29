---
layout: default
title: Known Gaps and Open Questions
---

# Known Gaps and Open Questions

[Return to the proposal](./) · [Read the preface](preface.html)

This agenda distinguishes implementation decisions from scientific uncertainties. These items remain open; listing a candidate mechanism is not evidence that it works.

## 19 engineering gaps

| ID | Gap | What must be specified or tested |
| :--- | :--- | :--- |
| E01 | Object identity and manifests | Canonical bytes, hash algorithm, chunking, schema, and verified reconstruction. |
| E02 | Discovery-to-content resolution | How a lossy signal yields candidate identifiers, manifests, and reachable providers. |
| E03 | Semantic Routing Gradients | A forwarding score, neighbor advertisements, loop prevention, fallback, and measured progress. |
| E04 | Replica agreement | Which state must converge, which may differ, and the merge or ordering rules for each. |
| E05 | Delta wire format | Schema, size bounds, event IDs, deduplication, replay limits, expiry, and authentication. |
| E06 | Decoder compatibility | Version negotiation, model distribution, migration, and mixed-version behavior. |
| E07 | Full resource accounting | Include state precision, operators, models, logs, routing tables, and indexes. |
| E08 | Dissemination budgets | Topic scope, fan-out, batching, quotas, backpressure, and bandwidth limits. |
| E09 | Bootstrap and peer discovery | Joining, initial contacts, recovery after contact loss, and resistance to malicious entry points. |
| E10 | Connectivity | NAT traversal, relays, transport choice, local-radio assumptions, and disconnected operation. |
| E11 | Mobile execution | Battery, heat, metered data, background suspension, and user-configured resource limits. |
| E12 | Churn and repair | Placement, correlated outages, shard health checks, repair scheduling, and repair cost. |
| E13 | Rare-content retention | Who keeps unpopular objects, for how long, and what happens when volunteers leave. |
| E14 | Identity and Sybil resistance | Authentication plus a practical policy against one actor appearing as many independent peers. |
| E15 | Poisoning and abuse | Input validation, spam control, trust policy, adversarial ranking, and resource exhaustion. |
| E16 | Privacy and publication | Public/private namespaces, encryption where applicable, metadata exposure, and clear user expectations. |
| E17 | Corrections and tombstones | Author authority, version history, conflict handling, feed suppression, and limits of deletion. |
| E18 | Contribution and governance | Incentives or voluntary participation, quotas, protocol changes, and dispute handling. |
| E19 | Reproducible evaluation | Workloads, equal-budget baselines, metrics, failure injection, mobile measurements, and released results. |

## 14 scientific mysteries

| ID | Question | Evidence that would help answer it |
| :--- | :--- | :--- |
| S01 | Does three-dimensional organization offer a useful advantage? | Ablations against flat vectors and alternative graphs with equal storage and compute. |
| S02 | What can the bounded state retain? | Retrieval quality as independent information and workload diversity increase. |
| S03 | Can local awareness guide global discovery? | Query success across independently evolved states and heterogeneous peer neighborhoods. |
| S04 | Can semantic gradients yield navigable routes? | Hop counts, dead ends, loop rates, and comparison with ordinary routing plus search. |
| S05 | How much agreement is necessary? | Performance as local states diverge while shared schemas and exact identifiers remain compatible. |
| S06 | Can useful memory coexist with stable dynamics? | Retention and discrimination measured alongside contraction, saturation, and noise response. |
| S07 | How does update order affect meaning? | Shuffled-history experiments, order sensitivity, and the cost of restoring agreement. |
| S08 | Does forgetting preserve relevance? | Recall by age, frequency, importance, and rarity, including deliberate resurfacing of old information. |
| S09 | Is there a saturation threshold? | Load sweeps showing when additional events overwhelm useful distinctions. |
| S10 | Do phase or topology improve robustness? | Controlled perturbations with explicit readout definitions and matched baselines. |
| S11 | Can different information types share a useful representation? | Cross-domain queries, modality-specific failures, and model-transfer tests. |
| S12 | Can local summaries compose hierarchically? | Tests of regional/domain aggregation, cross-domain queries, and cumulative information loss. |
| S13 | How does meaning recover after partitions? | Reconnection tests for stale state, divergent history, and renewed discovery of exact versions. |
| S14 | Where is the practical scaling boundary? | Joint storage, bandwidth, energy, availability, and quality curves across increasing populations. |

## Corrections carried into version 1.1

- Path counts describe possible readouts; they cannot multiply the independent bits in a fixed cube.
- A six-neighbor lattice constant cannot be reused for a 26-neighbor graph.
- Complex phase and topological vocabulary require explicit encoding and readout, not analogy alone.
- Nonlinear boundedness, contraction, agreement, and semantic usefulness are separate properties.
- Numerical precision and transformation matrices must be counted in memory totals.
- 100 million devices × 100 MB = 10 PB; 1 billion × 20 GB = 20 EB = 0.02 ZB.
- Erasure coding tolerates specified losses; it cannot guarantee survival after too many shards disappear.
- Short propagation paths do not eliminate the total traffic of wide dissemination.
- A successful hash check establishes byte integrity; signatures establish key attribution, not factual truth.

## First decision gate

Demonstrate an end-to-end publish, discover, resolve, and retrieve cycle with exact verification. Compare the proposed awareness layer with simpler approaches under equal total budgets. If it does not improve a declared discovery or bandwidth metric at acceptable reliability, revise the representation before increasing network scale.
