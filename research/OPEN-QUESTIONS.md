# Open Questions — MES-SI

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Open research agenda; proposed probes, not new experimental results

## 1. Purpose: preserve the Residual

Mountain-Echo Search asks whether accumulated knowledge can participate in its own discovery, improve its discoverability, and prepare the structural conditions for future computation. The first iteration specifies a minimal kernel, optional localization and grouping mechanisms, and controlled growth. It does not settle the best implementation, its comparative performance, or its biological origin.

This document localizes unresolved questions so that a contributor can advance one bounded problem without accepting the entire framework. A useful Relay may be a counterexample, a better baseline, a smaller interface, a negative result, or a biological observation that changes the engineering question.

Read [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) for evidence status and [Testable Hypotheses](TESTABLE-HYPOTHESES.md) for experimental decision rules. OQ identifiers below are new question identifiers, not additional established claims or replacements for TH identifiers.

### Brain-inspired thinking, without biological overclaiming

The DBM perspective encourages us to reconsider centralized control, passive data, explicit addressing and separation of storage from computation. Locality, limited communication, selective activation, asynchronous response, incremental learning and timely action are useful alternative design constraints. They are not evidence that neurons implement the proposed software records or IR trees. Each engineering question can be investigated independently of biological plausibility.

## 2. Question map and priorities

P0 denotes a prerequisite or a high-risk semantic boundary; P1 denotes a comparative engineering question; P2 denotes a longer-horizon extension. B denotes an independent biological research track, not a lower scientific priority. These priorities are proposed for a resource-constrained first implementation, not universal rankings.

| ID | Question | Priority | Related hypotheses |
|---|---|---|---|
| OQ-001 | Perspective identity and meta-addressing | P0 | TH-001, TH-005 |
| OQ-002 | Bootstrap of horizontal associations | P0 | TH-004, TH-007 |
| OQ-003 | IR formation and representation fairness | P0 | TH-006, TH-012 |
| OQ-004 | Evidence identity and dependence | P0 | TH-006 |
| OQ-005 | Unknown, negative evidence and open-world recognition | P0 | TH-003, TH-006 |
| OQ-006 | Topology and propagation | P1 | TH-001, TH-002 |
| OQ-007 | Variable granularity and alignment | P1 | TH-005, TH-010 |
| OQ-008 | Early recognition and active waiting | P0 | TH-003 |
| OQ-009 | Locality versus optimized conventional retrieval | P1 | TH-001, TH-002 |
| OQ-010 | Concurrent growth and query consistency | P0 | TH-004 |
| OQ-011 | Discoverability credit assignment | P1 | TH-007 |
| OQ-012 | Dynamic collective discoverability | P1 | TH-008 |
| OQ-013 | Response budgets and competing interests | P0 | TH-007, TH-008 |
| OQ-014 | Anticipatory preparation under uncertainty | P1 | TH-009 |
| OQ-015 | Forgetting, drift and maintenance | P1 | TH-004, TH-009 |
| OQ-016 | Recursive method learning | P2 | TH-010 |
| OQ-017 | Retrieval of paths and transitions | P1 | TH-010, TH-012 |
| OQ-018 | Trigger-to-search transfer | P1 | TH-011 |
| OQ-019 | Cross-domain kernel boundaries | P2 | TH-012 |
| OQ-020 | Perspective-sensitive biological activation | B | TH-013 |
| OQ-021 | Shared triggering and biological cost | B | TH-014 |
| OQ-022 | Local plasticity and discoverability | B | TH-015 |
| OQ-023 | Evolutionary origin and alternative explanations | B | TH-016 |
| OQ-024 | Physical in-place computing | P2 | TH-002 |

## 3. Foundations: where does the first call go?

### OQ-001 — Who localizes the Perspective itself?

**Residual.** K0 assumes an explicit perspective identifier. A real sensory or task input may not provide one. Searching all possible perspectives to find the correct entrance could merely relocate the original search problem.

**Candidate directions.** Learned sensory channels, schema registries, hierarchical routing, overlapping perspective descriptors, and MET alignment proposals. Distinguish identity alignment from value alignment and structural alignment. Do not assume that a single canonical taxonomy exists.

**Low-cost probe.** Hide perspective identifiers in a synthetic workload, introduce synonyms and ambiguous feature types, and compare explicit routing, learned routing and exhaustive routing. Count routing work and missed relevant entrances as part of end-to-end cost.

**Relay.** SPEC-003, MET, SIF Localization. A successful probe must report both routing recall and routing cost; a fast router that systematically misses relevant perspectives is not a solution.

### OQ-002 — How do horizontal associations bootstrap?

**Residual.** Finding nodes with the same perspective or compatible values is itself a discovery task. An initially empty association network cannot rely on its future mature structure.

**Candidate directions.** Seeded schemas, small exhaustive local comparisons, incremental buckets, co-activation proposals and occasional global repair. Separate initial construction cost from steady-state maintenance.

**Low-cost probe.** Insert IRs in different orders into an empty library. Compare seeded and unseeded growth against a rebuilt reference index. Measure missed links, insertion cost, order sensitivity and repair work.

**Relay.** SPEC-004 and CDE. Retain the cases where local growth cannot recover a globally useful connection.

### OQ-003 — How much intelligence belongs to the IR frontend?

**Residual.** A powerful encoder may solve most of recognition before MES receives its input. Conversely, an inadequate IR can make every search mechanism fail. A tree may be insufficient for temporal, relational or cyclic structures.

**Probe.** Hold the encoder fixed across retrieval systems, then vary the IR independently. Compare flat features, hierarchical features and relational features on controlled ambiguities. Charge encoding cost and preserve provenance from raw observations.

**Relay.** MES-001, EX-001, EX-002, WE-SIO and OCSRE. Report frontend and retrieval gains separately. Do not infer a brain representation from a successful engineering representation.

### OQ-004 — When are two echoes the same evidence?

**Residual.** Duplicate paths, correlated observations, alternative alignments and composite perspectives can inflate scores. Deduplication by message identifier alone does not resolve semantic dependence.

**Probe.** Construct overlapping groups and correlated feature pairs. Replay identical evidence through multiple paths, then add a genuinely independent observation. Require invariance to duplicate delivery while preserving independent evidence. Compare additive scoring with dependency-aware alternatives.

**Relay.** SPEC-001/002, Scoring Tree and CEVI. Keep evidence identity distinct from source identity and group membership.

### OQ-005 — What does silence mean?

**Residual.** No echo may mean absence, budget exhaustion, failed routing, cancellation or an unavailable node. A novel object may be forced into a familiar class if the system treats ranking as recognition.

**Probe.** Inject missing observations, unknown classes and failed deliveries. Compare explicit unknown states against zero-fill and negative-fill policies. Measure false acceptance, abstention and coverage.

**Relay.** BM-ODWEI and SP-READTI. A negative echo requires a justified comparison; silence alone is not negative evidence.

## 4. Search organization and decision boundaries

### OQ-006 — Chain, graph, group or another topology?

**Residual.** A logical cross-tree chain need not be a physical linear chain. Linear traversal can be slow; hubs can become bottlenecks; overlapping groups can amplify messages.

**Probe.** Use the same member sets and comparator with lists, bounded-degree graphs, hierarchical groups and direct posting access. Measure critical path, total edge visits, duplicate deliveries and update costs under skewed workloads. Vary worker count separately from addressing mode.

**Relay.** SPEC-002 and EX-003. Preserve implementation neutrality: no topology is privileged merely by the mountain metaphor.

### OQ-007 — How should calling granularity be selected?

**Residual.** Broad calls waste work; narrow calls risk excluding the correct candidate. Learned alignment may invalidate distance assumptions or pruning bounds.

**Probe.** Compare fixed and adaptive differential localization using equal recall constraints. Inject distribution shifts and nonmetric comparators. Record widening, branch changes and invalid certificates. Exact pruning requires valid bounds; heuristic pruning must declare approximate coverage.

**Relay.** SPEC-003 and MET. Test whether global recognition can safely finish before all local alignments finish.

### OQ-008 — When should the system answer or wait?

**Residual.** A leading score is not necessarily a safe decision. Unseen competitors, missing decisive evidence and delayed echoes may reverse the ranking.

**Probe.** Replay identical observations in different arrival orders, including a late decisive observation. Compare fixed thresholds, margin policies, certified bounds and active waiting. Measure time to validated answer, error and abstention under deadlines.

**Relay.** SP-READTI and EX-002. Separate provisional action readiness from final recognition; cancellation must fence late responses.

### OQ-009 — Where is the advantage over an inverted index?

**Residual.** Feature-to-object associations and local scoring can be mathematically equivalent to posting lists and distributed aggregation. A new name does not establish a new performance frontier.

**Probe.** Compare MES with optimized inverted indexes, including sharded local aggregation and batching, using identical IRs, quality, hardware and tuning budgets. Sweep selectivity, update frequency and communication cost. Report memory, build cost, latency tails, bytes and total lifecycle work.

**Relay.** TH-001/002 and database researchers. A null result may identify a useful organizational abstraction without a speed advantage. Report crossover regions, not only favorable workloads.

### OQ-010 — How can growth coexist with active queries?

**Residual.** Changing group membership, comparators or bounds during a query may mix incompatible evidence. Distributed commits may fail partially.

**Probe.** Interleave queries with insertions, group splits, comparator revisions and rollbacks. Use a snapshot oracle and inject retries and failures. Check immutable finalized results, revision consistency, bounded propagation and recoverability before benchmarking concurrency.

**Relay.** SPEC-004, CDE and OCSRE. A local growth proposal is not authorization to publish a global change.

## 5. Growing discoverability

### OQ-011 — Which structure deserves credit for discovery?

**Residual.** A successful answer may depend on a descriptor, group, routing policy, comparator or solver. Reinforcing every activated node confuses participation with contribution.

**Probe.** Replay queries with one component removed or frozen. Compare local credit heuristics with controlled ablations. Include false offers and missed discoveries, and evaluate on chronological held-out tasks.

**Relay.** EX-004, EXT-002 and DGML-IFL. A discovery offer is not an echo; a relevant echo is not proof that a method solves the task.

### OQ-012 — How should knowledge learn to be found together?

**Residual.** Similarity, complementarity, competition, dependency, contextual readiness and resource locality may demand different, overlapping groups. Frequent co-activation alone does not establish useful grouping.

**Probe.** Compare fixed groups, learned co-activation groups and utility-validated groups. Charge propagation, maintenance and split/merge costs. Include workloads where grouping is harmful and test whether the system learns to ungroup.

**Relay.** EXT-003, SPEC-002/004. Evaluate individual and collective discoverability separately.

### OQ-013 — How can active knowledge avoid becoming noisy knowledge?

**Residual.** Proactive offers may overwhelm a caller, monopolize resources or suppress less frequent but valuable candidates. A local objective can conflict with the subject's global objective.

**Probe.** Simulate competing method bodies with bounded offer quotas, priorities, subscriptions and cancellation. Introduce a rare high-value candidate and an overactive low-value candidate. Measure starvation, false offers, missed discoveries and budget violations.

**Relay.** SPEC-004, multi-center CCC and SBDI. Discovery must not grant execution authority. Silence can be a learned useful behavior.

### OQ-014 — What is worth preparing before demand arrives?

**Residual.** A future entrance, alignment structure or group may never be used. Preparation can consume resources needed for current work or bias future decisions.

**Probe.** Replay chronological workloads with frozen, reactive and anticipatory policies plus adaptive index/cache baselines. Charge unused preparation, validation, expiry and rollback. Compare cumulative net cost and quality under stable and shifting demand.

**Relay.** EXT-004, MET and CDE. Future opportunities are evaluation targets, not already observed evidence. Use shadow proposals and bounded commitments before enabling autonomous preparation.

### OQ-015 — What should the network forget?

**Residual.** Permanent accumulation creates stale links, outdated descriptors and maintenance debt. Aggressive pruning may erase rare useful knowledge.

**Probe.** Alternate recurring and drifting task regimes. Compare decay, utility-based retirement and no forgetting. Track rediscovery cost, rare-task recall, memory and recovery after rollback. Distinguish retiring a discovery link from deleting underlying knowledge.

**Relay.** MES-005 and SPEC-004. Preserve provenance and retention constraints; a dormant structure may retain future value.

## 6. Method learning and capability transfer

### OQ-016 — Can MES learn better methods of searching itself?

**Residual.** MET may propose better routing, grouping or alignment methods, but recursive adaptation can consume more resources than it saves or destabilize validation.

**Probe.** Freeze the solver and compare fixed MES, a tuned conventional adaptive policy and MET-proposed search deltas. Use separate training, validation and chronological test windows. Limit recursion depth and charge proposal generation and rejection.

**Relay.** EXT-002 and MET. Distinguish solution intelligence, discoverability intelligence and discovery method intelligence. Require versioned methods, fallback and independent validation.

### OQ-017 — How can a path become discoverable?

**Residual.** A useful method may be a state transition, path slice or conditional sequence rather than a named node. Matching endpoints does not establish valid intermediate steps.

**Probe.** Construct a small task graph with successful and failed historical paths sharing endpoints. Retrieve by preconditions, transition relations and resource constraints. Validate retrieved paths against current state before execution.

**Relay.** MET MTUs, SOS Transition Retrieval, TaskGraph-to-ActionGraph and CDE. Measure retrieval relevance separately from path feasibility and execution success.

### OQ-018 — Does learning a trigger help learn a search?

**Residual.** EX-005 demonstrates designed kernel reuse, not a measured benefit from learning a source task. Shared code is not necessarily transferred intelligence.

**Probe.** Train agents on a synthetic danger-response task, then test a distinct association-search task. Compare transferred structure, randomly initialized structure, matched pretraining on unrelated tasks and a conventional retrieval learner. Equalize compute and information budgets; report negative transfer and adaptation cost.

**Relay.** EXT-001, TH-011 and Function Tunnel research. A positive engineering transfer result would not establish evolutionary ancestry.

### OQ-019 — What is the smallest genuinely transferable kernel?

**Residual.** Objects, music and methods share some discovery semantics but differ in alignment, temporal context and validation. A universal interface may become too broad to be useful.

**Probe.** Implement three domains with a frozen calling/echo kernel and declared plugins. Record kernel modifications, adapter effort, unsupported semantics and quality relative to domain-specific baselines.

**Relay.** SIF and SBDI. Treat a necessary domain-specific plugin as a boundary discovery, not a failure to force universality.

## 7. Independent biological and physical research

### OQ-020 — Is associative activation perspective-sensitive?

**Question.** Can independent cues selectively recruit partially overlapping memory representations, with integration depending on relational context? Competing explanations include distributed similarity, recurrent completion and other associative mechanisms.

**Probe direction.** Begin with a specialist literature review and existing ethically collected neural or behavioral datasets. Compare cue-specific and conjunction-specific predictions against alternative models. Behavioral recognition speed alone cannot identify a neural topology.

### OQ-021 — Does shared triggering reduce biological coordination cost?

**Question.** Are shared activation pathways distinguishable from independent parallel activation, and do they reduce coordination or energy under matched behavioral outcomes?

**Probe direction.** Seek established experimental paradigms with temporal and connectivity measurements. Define what counts as a shared pathway and distinguish measured energy from activity proxies. A common behavioral response is not proof of a shared physical trigger.

### OQ-022 — Can local plasticity improve future discoverability?

**Question.** Can experience change the probability or timing of later memory recruitment without simply strengthening all representations or changing recognition criteria?

**Probe direction.** Compare cue-specific learning, general familiarity and response bias using existing data or specialist-designed studies. Seek independent evidence for altered access rather than only improved task accuracy.

### OQ-023 — Did danger triggering contribute to generalized search?

**Question.** MES-006 proposes a functional route from survival-relevant triggering to associative activation. It is not an established evolutionary sequence.

**Competing hypotheses.** Danger-trigger structures generalized into search; both inherited a common ancestral mechanism; they arose separately and later integrated; or their similarity is only functional. Foraging, navigation, reproduction and social interaction are alternative selective pressures.

**Probe direction.** Comparative neuroscience and ethology, phylogenetically informed comparisons, developmental evidence and explicit alternative predictions. Avoid inferring historical ancestry from a modern engineered analogy. Specialist review and applicable ethics approval are prerequisites for new animal or human studies.

### OQ-024 — Is logical locality physically realizable at useful cost?

**Residual.** A Python object accumulating its own score demonstrates logical placement, not physical compute-in-memory. Hardware routing, synchronization, memory bandwidth and power may dominate.

**Probe.** First instrument software messages and bytes. Then compare distributed or near-memory prototypes with equivalent optimized conventional implementations. Measure actual energy with documented instruments, and report hardware-specific constraints.

**Relay.** Neuromorphic and near-data computing communities. Do not extrapolate simulated message counts into biological energy savings.

## 8. Minimal Relay packages

| Package | First question set | Smallest useful contribution |
|---|---|---|
| R-A: semantic kernel | OQ-004/005/008/010 | Failing trace and reproducible conformance test |
| R-B: addressing | OQ-001/002/003/007 | Hidden-perspective or incremental-bootstrap fixture |
| R-C: fair performance | OQ-006/009 | Matched inverted-index benchmark with cost accounting |
| R-D: growing knowledge | OQ-011/012/013/015 | Controlled growth ablation, including rejected deltas |
| R-E: future readiness | OQ-014/016 | Chronological replay with preparation and learning costs |
| R-F: transfer | OQ-017/018/019 | Small path or cross-task transfer fixture |
| R-G: biological and physical | OQ-020–024 | Specialist evidence review or instrumented comparison |

For a small research team, start with R-A and R-C on a tractable synthetic workload. R-B can begin independently with a deliberately hidden perspective identifier. Do not build all adaptive plugins before establishing whether the minimal kernel is correct and useful. Biological work can proceed independently through Collective Learning.

## 9. Recording and closing a question

Use the following proposed record format. A question can be partially resolved within a specified scope without being globally closed.

```yaml
question_id: OQ-001
status: OPEN # OPEN | PARTIAL | RESOLVED_IN_SCOPE | REFRAMED
related_claims: [CE-011, CE-015]
related_hypotheses: [TH-001, TH-005]
scope: null
implementation_revision: null
probe_protocol: null
baseline_and_budget: null
artifact_refs: []
observed_result: null
negative_evidence: []
remaining_residuals: []
next_relay: null
```

A proposed answer is not closure. Record the actual observation, comparison, scope and limitations; preserve counterexamples and inconclusive results. Update the [Claims and Evidence ledger](CLAIMS-AND-EVIDENCE.md) only when evidence meets its admission rules. If a question changes the interface, submit a versioned specification delta rather than silently changing semantics.

## 10. Closing perspective

The deepest open question is not simply whether mountain-echo search is fast. It is whether knowledge, its discovery relationships and the methods that discover it can grow together under measurable constraints, without sacrificing correctness or exhausting resources.

The brain may inspire alternative computational organizations; it does not relieve us of the responsibility to validate them. A conventional index may outperform a proposed MES implementation. A learned group may need to dissolve. A future preparation may never pay for itself. Each is a valuable Residual when it is localized and made available for Relay.

> Let the unresolved question become an addressable research object. Let the smallest discriminating experiment call the relevant knowledge. Let its evidence, including failure, determine the next structural Delta.
