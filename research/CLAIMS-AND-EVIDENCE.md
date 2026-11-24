# Claims and Evidence — MES-SI

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Research evidence ledger; limited executable fixtures, open engineering and biological hypotheses

## 1. Purpose

Mountain-Echo Search asks whether accumulated knowledge can participate in its own discovery: relevant perspectives call associated structures, local nodes respond, candidate knowledge bodies accumulate evidence, and experience changes how future discovery occurs.

This document separates what is defined, what is demonstrated in small computational examples, what remains an engineering hypothesis, and what remains a biological hypothesis. It is an invitation to Collective Learning, not a declaration that the proposed architecture has surpassed existing search systems or explains the brain.

Read [MES-001](../papers/MES-001-Why-Can-We-Recognize-So-Quickly.md) for the motivating phenomenon and [MES-002](../papers/MES-002-The-Mountain-Echo-Search-Skeleton.md) for the computational skeleton.

## 2. Evidence vocabulary

| Status | Meaning | What it does not establish |
|---|---|---|
| D — Defined | A construct or interface has been explicitly specified | Correct implementation or empirical benefit |
| A — Analytical | A conditional mathematical or logical consequence of stated assumptions | That the assumptions hold in a deployed system |
| F — Fixture-supported | A bounded synthetic example has reported executable checks | Full conformance, scalability or generalization |
| H — Engineering hypothesis | A measurable benefit or capability is proposed | An observed improvement |
| B — Biological hypothesis | A possible functional analogue or evolutionary relationship | A neural mechanism or historical ancestry |
| O — Open | Evidence is insufficient or the question remains unresolved | Either confirmation or refutation |

Statuses are not a single ordinal confidence scale. A definition may be precise while its performance hypothesis remains open. A fixture can support a narrow consequence without supporting a broader claim. Evidence against a hypothesis must remain visible.

The ledger uses stable `CE-xxx` identifiers. These identify claims in this document, not the conformance tests in the SPEC files or the hypothesis identifiers in extension documents. Future registries should cross-reference these identifiers rather than silently renumber them.

## 3. Source and execution inventory

| Evidence ID | Repository source | Available evidence | Boundary |
|---|---|---|---|
| E01 | [SPEC-001](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) | K0 records, scoring, coverage and snapshot contract | Proposed specification |
| E02 | [SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) | Calling modes, echo contracts, completion and deduplication | Proposed specification |
| E03 | [SPEC-003](../specs/SPEC-003-Variable-Granularity-Localization.md) | Localization plans, bounds, refinement and MET interfaces | Proposed specification |
| E04 | [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md) | Growth profiles, discovery signals, validation and rollback | Proposed specification |
| E05 | [EX-001](../examples/EX-001-Recognizing-an-Animal.md) | Synthetic animal ranking, ambiguity, insertion and budget checks | Small synchronous fixture |
| E06 | [EX-002](../examples/EX-002-Recognizing-a-Song-from-a-Fragment.md) | Exact relative-interval and fragment matching checks | Synthetic sequences, no audio perception |
| E07 | [EX-003](../examples/EX-003-Individual-versus-Group-Calling.md) | Calling-mode equivalence and event accounting | No actual parallel execution |
| E08 | [EX-004](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md) | Descriptor modification and held-out toy evaluation | Human-designed delta, tiny workload |
| E09 | [EX-005](../examples/EX-005-From-Danger-Trigger-to-Search.md) | Trigger reuse, exhaustive score comparison and rollback | Artificial agent, no evolutionary experiment |
| E10 | [EXT-001](../extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md) | Candidate shared-trigger and function-tunnel interfaces | Cross-project conformance pending |
| E11 | [EXT-002](../extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md) | Candidate recursive MES–MET architecture | No autonomous method learning demonstrated |
| E12 | [EXT-003](../extensions/EXT-003-From-Individual-to-Collective-Discoverability.md) | Candidate grouping purposes and growth policies | No learned-group benchmark |
| E13 | [EXT-004](../extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md) | Candidate preparation lifecycle and cost model | No prospective workload evaluation |

The examples report successful execution of their embedded assertions during their preparation. This ledger records those reports; it does not treat them as independently replicated experiments. The four specifications describe proposed conformance checks, not completed conformance suites. No external literature review, neural dataset, hardware benchmark or independent replication is included in this release ledger.

## 4. Computational claims

| ID | Claim and scope | Status / evidence | Required next evidence |
|---|---|---|---|
| CE-001 | Vertical IR ownership and horizontal perspective associations can coexist in one explicit knowledge representation. | D, F / E01, E05 | Larger heterogeneous IRs; update integrity |
| CE-002 | A perspective call can activate associated nodes that compute candidate-specific echoes. | D, F / E01, E05 | Full kernel conformance and provenance |
| CE-003 | Under identical comparisons, unique observation contributions and complete scope, local accumulation can reproduce centralized additive scores. | A, F / E01, E07, E09 | Randomized differential tests including signed evidence and missing values |
| CE-004 | Logical group addressing is distinct from parallel scheduling and physical work. | D, A, F / E02, E07 | Actual concurrent and distributed measurements |
| CE-005 | Overlapping groups need not inflate evidence when contributions are deduplicated by semantic identity. | A, F / E02, E07 | Conflicting echoes, retries and concurrency tests |
| CE-006 | A partial score and valid bounds on remaining contributions can certify a ranking before all comparisons finish. | A / E03 | Certificate validation, unseen candidates, ties and changing snapshots |
| CE-007 | A new IR can be attached to existing associations and change the candidate competition. | F / E05, E06 | Incremental update cost, deletion and snapshot isolation |
| CE-008 | A discovery signal can be separated from applicability evidence and execution authority. | D, F / E04, E08 | Adversarial signals, policy and permission tests |
| CE-009 | A descriptor can change method discovery without changing the method's solver. | F / E08 | Controlled larger task sets and actual solver outcomes |
| CE-010 | An explicit trigger kernel can be reused for action preparation and associative retrieval in an artificial agent. | F / E09 | Independent implementations and transfer-cost experiments |

### 4.1 Conditional equivalence, not automatic superiority

For a fixed query snapshot and a unique evidence contribution per observation, let the candidate score be

`score(i) = sum_p weight(p) * reliability(p) * evidence(i,p)`.

If two implementations evaluate the same contributions and apply the same conflict, missing-data and ranking rules, they produce the same mathematical score (subject to numerical precision). The location of the accumulator does not change that identity. It may change communication, scheduling, storage or coordination costs. Those effects require measurement.

Unknown, unavailable, unvisited and filtered observations must not silently become negative evidence. A score over activated candidates is not automatically a global top-k certificate. A routing membership is not a match. A discovery offer is not an Echo.

For early recognition, a lower bound for the proposed winner must exceed the upper bounds of all relevant competitors, including unseen candidates, if a unique exact winner is claimed. Heuristic stopping remains useful but must be labeled approximate or provisional. See E03 for the conditions on remaining evidence and certificates.

## 5. What the examples actually support

### 5.1 Animal recognition (E05)

The complete synthetic fixture ranks fox 2.8, cat 1.7 and dog 1.2 after nine comparisons. The first observation is ambiguous; a budget of six produces a partial ranking; an empty query produces no evidence. Inserting a wolf increases the comparison count to twelve in this fixture and changes the competitive landscape.

Supported: explicit perspective routing, local scoring and insertion are expressible in a small program. Not supported: animal recognition accuracy, sparse scaling, physical locality or superiority to an inverted index. The toy comparisons are not calibrated probabilities.

### 5.2 Musical fragments (E06)

Eight reported assertions cover insufficient evidence, exact interval matching, transposition through relative intervals, middle-fragment matching, ambiguity, budget interruption, no match and changed ambiguity after insertion. The query `[72,74,77,76]` initially identifies A; after insertion it matches A and D. Adding the next note distinguishes A again in the fixture.

Supported: sequence-position consistency and incremental information can matter for recognition. Not supported: real-time audio transcription, noisy melody recognition, tempo robustness or actual streaming efficiency.

### 5.3 Calling modes (E07)

| Mode | Caller calls | Propagation edges | Processed events | Comparisons |
|---|---:|---:|---:|---:|
| Individual | 6 | 0 | 6 | 6 |
| Parallel individual (plan only) | 6 | 0 | 6 | 6 |
| Group | 1 | 6 | 7 | 6 |
| Hierarchical group | 1 | 9 | 10 | 6 |

Complete results agree in the fixture. Overlap and cyclic references are handled by deduplication; budget interruption is explicitly incomplete. The hierarchy adds events. This is useful counterevidence to any unconditional claim that grouping reduces total work. Caller-call compression is not a measured latency improvement.

### 5.4 Method discoverability (E08)

| Held-out synthetic outcome | Before | After |
|---|---:|---:|
| True discovery | 1 | 2 |
| False discovery | 1 | 0 |
| Missed discovery | 2 | 1 |
| Correct silence | 1 | 2 |
| Precision | 1/2 | 2/2 |
| Recall | 1/3 | 2/3 |

The human-designed descriptor delta improves this five-task fixture without modifying the solver. One dispatch task remains missed. These fractions are descriptive counts, not population estimates. The fixture is too small to establish generalization; an equally adaptive conventional index must be included in future comparisons.

### 5.5 Danger trigger to search (E09)

The artificial agent reuses a trigger kernel across action readiness, event retrieval and method retrieval. Six complete queries reportedly agree with exhaustive positive scoring. A deliberately unsupported alias increases processing cost without improving evidence; rollback restores behavior.

Supported: functional reuse is possible in the constructed architecture. Not supported: learning transfer, evolutionary ancestry, improved survival or neural implementation.

## 6. Open engineering claims

| ID | Hypothesis | Discriminating test / failure condition |
|---|---|---|
| CE-011 | Sparse perspective activation reduces work at matched retrieval quality. | Vary feature frequency and N; reject advantage if optimized indexing matches or beats work and quality. |
| CE-012 | Local evidence accumulation reduces communication or synchronization. | Compare identical placement and score semantics; count bytes, messages, synchronization and latency. |
| CE-013 | Asynchronous competition enables useful earlier recognition. | Compare time to validated answer at matched error and abstention; test delayed decisive evidence. |
| CE-014 | Incremental association maintenance reduces lifecycle cost. | Include insertion, deletion, rebuilding, memory, drift and query degradation. |
| CE-015 | Variable-granularity localization improves the quality–cost frontier. | Compare fixed and adaptive neighborhoods with matched recall; include refinement and missed candidates. |
| CE-016 | Composite perspectives reduce false matches. | Use adversarial feature collisions; account for representation and alignment cost. |
| CE-017 | Residual-driven discoverability improves future method retrieval. | Compare frozen and adaptive descriptors, matched training exposure, chronological held-out tasks. |
| CE-018 | Learned collective discoverability improves group routing. | Compare fixed, learned and no-group policies including overlap and maintenance; test workload shifts. |
| CE-019 | Anticipatory structural growth produces positive prospective net value. | Freeze preparation before future workloads; charge unused structures, validation and eviction. |
| CE-020 | MET can improve the discovery methods of MES. | Compare fixed, hand-tuned and learned policies with equal optimization budgets; require held-out gains. |
| CE-021 | Trigger structures learned in one task reduce the cost of learning another. | Compare transfer, scratch and matched-capacity controls; include unrelated tasks and negative transfer. |
| CE-022 | The same abstract interfaces transfer across objects, music and methods. | Implement independent adapters; measure domain-specific code and semantic changes, not merely shared names. |

All entries in this section have status H. No performance gain is established by their inclusion. See [MES-003](../papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md), [MES-005](../papers/MES-005-Growing-Search-Intelligence.md) and E10–E13 for the proposed mechanisms.

## 7. Brain-inspired thinking without biological overclaiming

Rapid recognition, selective attention, associative recall and timely action preparation motivate the design. They do not identify a unique implementation. The DBM-oriented design stance asks what computational alternatives become visible when storage and computation need not be separated, control need not be centralized, and accumulated structures can participate locally in subsequent computation.

These are engineering constraints and opportunities: locality, limited movement, selective activation, asynchronous response, incremental growth, resource budgets and tolerance of incomplete evidence. They are not assertions that the brain literally uses software IR trees, explicit posting lists, discrete group IDs or the proposed score equation.

| ID | Biological question or hypothesis | Status | Evidence needed |
|---|---|---|---|
| CE-023 | Perspective-sensitive associative activation has a functional analogue in neural recognition. | B | Operational neural predictions, behavioral and neural data, competing models |
| CE-024 | Shared triggers or group-like activation reduce recognition coordination costs in biological systems. | B | Defined neural cost proxies, timing and causal intervention; distinguish parallel independent activation |
| CE-025 | Local learning changes future discoverability of memories. | B | Longitudinal or causal evidence separating encoding, retrieval and attention |
| CE-026 | Early danger-trigger structures contributed to generalized associative search. | B | Comparative, developmental and phylogenetic evidence; explicit alternative histories |

The evolutionary model in [MES-006](../papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md) is a functional sequence, not a dated biological lineage. Competing explanations include common ancestry of triggering and retrieval, independent origins followed by integration, and functional analogy without shared mechanism. Foraging, navigation and social interaction are alternative selection pressures. Fast recognition alone cannot discriminate these accounts.

Associative memory, spreading activation, sparse coding, recurrent processing and evidence accumulation are relevant research neighborhoods. Their relationship to MES requires a dedicated literature comparison; this ledger does not claim novelty over them.

## 8. Novelty and baseline discipline

MES is a proposed integration of perspective-triggered localization, local evidence computation, adaptive discoverability and co-evolution. Individual mechanisms have recognizable counterparts in existing computing. An inverted index can reproduce many of the same candidate sets; a distributed index can also perform local scoring. Actor systems, event-driven computation, content-addressable memory, adaptive indexing and approximate nearest-neighbor methods are relevant comparators.

The important question is not whether a baseline can be renamed as MES. It is whether a precisely defined organization yields a reproducible capability or cost advantage under specified conditions. A result showing equivalence to an existing mechanism is a valid contribution.

Use identical input representations, comparator semantics, candidate scope, quality targets and hardware where feasible. Allow baselines batching, caching, parallelism and comparable adaptive rules. Separate representation gains from routing gains and learning gains. Report construction, maintenance and communication costs, not just query time. Compare exact retrieval separately from approximate retrieval.

## 9. Measurement and evidence admission

A future evidence record should contain:

```yaml
evidence_id: EV-new-unique-id
claim_ids: [CE-011]
status: proposed
artifact_revision: null
implementation_profile: null
workload_and_split: null
baseline_and_configuration: null
seed_and_environment: null
quality_target: null
metrics_and_units: null
raw_results_location: null
uncertainty_and_repetitions: null
negative_results: []
limitations: []
review_status: unreviewed
```

This is a template, not an executed experiment. Admit measured evidence only with reproducible inputs, code revision, actual outputs and stated limitations. Record retrieval precision/recall, ranking error, coverage and abstention; record work, messages, bytes, memory, update cost and measured latency distributions separately. Do not infer physical in-place computation from object-oriented code. Do not infer wall-clock latency from event counts.

For learning experiments, isolate training, validation and held-out workloads. Freeze policies before prospective evaluation. Report repeated trials and uncertainty where appropriate. Preserve failed experiments, regressions and rollback costs. A claim may be narrowed, contradicted or superseded without deleting its history.

## 10. Explicit Leftovers and Relay priorities

The most important immediate residual is the optimized inverted-index comparison at matched semantics and quality. Next are full K0 conformance, actual asynchronous execution, variable-granularity certificate checks and growth under changing workloads. Autonomous MET, learned groups and anticipatory preparation should follow only after the simpler mechanisms have credible baselines.

Perspective identity discovery, bootstrap of association networks, composite alignment, physical locality, memory pressure, inhibition and forgetting remain open. The biological program is independent of the engineering program: an engineering success neither proves neural ancestry nor requires it.

A contributor can relay one fixture replication, one counterexample, one optimized baseline, one corrected claim or one independently measured delta. Record what changed and which claim it bears on. The proposed companion documents are [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md), [OPEN-QUESTIONS](OPEN-QUESTIONS.md), [BASELINES-AND-RELATED-WORK](BASELINES-AND-RELATED-WORK.md), [VALIDATION-ROADMAP](VALIDATION-ROADMAP.md) and [STRUCTURAL-CLAIMS-REGISTRY](STRUCTURAL-CLAIMS-REGISTRY.md). These are planned repository links until those files are added.

## 11. Closing principle

> Let the brain inspire alternative computational structures. Let specifications clarify what is proposed. Let experiments decide what works. Let residuals, including negative evidence, guide the next Relay.

The value of this research program lies not in making every claim succeed, but in making each claim sufficiently clear that Collective Learning can improve, delimit or reject it.
