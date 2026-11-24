# Baselines and Related Work — MES-SI

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Initial related-work map and proposed comparison protocol; not a systematic review or benchmark report

## 1. Purpose and positioning

A familiar animal can be recognized from partial visual evidence; a familiar melody can be recognized before its final note. MES-SI asks whether a growing knowledge network can organize these searches through perspective-sensitive calling, local echoes, evidence accumulation and validated structural growth.

The mountain metaphor is not a claim that existing retrieval systems lack association, parallelism, learning or local computation. Many such mechanisms are established. The research object is their particular organization around knowledge bodies that participate in discovery and can acquire new discovery capabilities over time.

Brain-inspired thinking, including the DBM design perspective used in this project, invites alternatives to habitual centralized control, passive records and separation of computation from storage. It does not establish a neural implementation. Engineering merit and biological plausibility require independent evidence.

Read [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md) and [Open Questions](OPEN-QUESTIONS.md) alongside this document. Their identifiers and evidence states remain authoritative.

## 2. Related-work map

The references below are representative entry points. References R01–R03 are supported by the public source pages consulted for this draft. R04–R15 are bibliographic leads for subsequent specialist review; their full texts have not been checked in this drafting pass. No priority or exhaustive novelty claim follows from their inclusion.

| Family | Established or relevant mechanism | MES comparison question |
|---|---|---|
| Inverted indexes | Feature-to-record postings, intersection, ranked retrieval | Does knowledge-owned scoring change lifecycle cost? |
| Dynamic pruning | Score bounds and skipping | Does asynchronous calling improve validated early decisions? |
| Metric trees and ANN | Hierarchical or graph-based neighborhood search | Can heterogeneous perspectives and variable granularity improve a matched quality-cost frontier? |
| Associative memory | Cue-driven recall and pattern completion | Can explicit provenance and coverage complement learned memory? |
| Spreading activation | Activation through associative links | Can bounded calling and evidence ownership improve control? |
| Adaptive indexing | Workload-driven physical reorganization | Does discoverability learning add value beyond index adaptation? |
| Publish/subscribe and actors | Addressed or topic-based event delivery and local state | Is the proposed knowledge-owned protocol useful beyond ordinary event routing? |
| Blackboard systems | Multiple knowledge sources contribute to a shared problem | What changes when evidence remains candidate-local? |
| Case-based reasoning | Retrieval, reuse and revision of cases | Can methods and paths learn their own discovery conditions? |
| Caching and prefetching | Preparation for anticipated access | Does persistent structural preparation pay for itself? |
| Neuromorphic and near-memory computing | Event-sensitive computation and hardware locality | Can logical locality translate into measurable physical benefit? |
| Perceptual and decision neuroscience | Associative activation, integration and timely decisions | Which functional analogues survive independent biological tests? |

## 3. Retrieval: the strongest immediate comparison

### 3.1 Inverted indexes and score accumulation

Inverted indexes store associations from terms to records and support efficient posting-list operations. Positional information, query planning and ranked scoring are established parts of information retrieval [R01]. WAND-style skipping uses score bounds and ordered iterators [R02]. These mechanisms are directly relevant to MES, not merely historical alternatives.

For a fixed knowledge snapshot, let P(p) be the candidates reachable through perspective p, and let e(i,p) be the evidence produced by the same comparator for candidate i. With observation weight w(p) and reliability r(p), both a postings accumulator and a MES candidate owner can compute:

```
score(i) = sum(w(p) * r(p) * e(i,p) for unique comparable observations p)
```

Provided they visit equivalent evidence, apply identical deduplication and missingness semantics, and use the same tie policy, their scores agree. This is an equivalence under assumptions, not a performance measurement. Signed evidence and unseen competitors require appropriate bounds; a nonnegative-only pruning implementation is not automatically valid for K0 signed evidence.

MES proposes to move comparison and accumulation toward the knowledge body, expose responses as typed echoes, and make association growth and discovery policy part of the lifecycle. An inverted index can also be sharded, incremental, adaptive and locally aggregated. Such variants must be included rather than describing inverted indexes as inherently passive or centralized.

### 3.2 Differential trees and approximate nearest neighbors

Metric trees and graph-based ANN methods (e.g., HNSW, R04) are natural localization competitors. They can be efficient when a meaningful distance and representation exist. MES differential localization is a candidate plugin, not a replacement by definition. Compare exact metric search where feasible and ANN across a broad recall/latency frontier. For mixed categorical, numeric and relational perspectives, report encoding cost and information loss. Do not provide MES with structural information denied to the baseline.

SPEC-003 allows multiple entrances, refinement, widening, branching and switching. Compare a fixed tree with adaptive policies using the same comparator and memory allowance. Include adversarial overlap, dense neighborhoods and invalidated bounds. A visited node count is not a latency measurement.

### 3.3 Compositional and temporal retrieval

Positional postings [R01] and sequence matching already address order and adjacency. EX-002 must therefore be compared with interval n-gram positional indexes and exact substring matching, not only unordered bags of notes. A later noise-tolerant experiment should include dynamic time warping or an appropriate sequence alignment method. Transposition invariance obtained by relative intervals is a representation choice shared by all comparators.

## 4. Associative memory and activation

Spreading activation and associative memory are important antecedents (R05–R07). Their cue-driven organization is close to the mountain metaphor. Recurrent systems may recover patterns from incomplete cues; graph activation may propagate across related concepts. MES cannot claim novelty merely because one cue activates many linked entities.

The comparison target is explicit ownership of observations, bounded propagation, coverage, provenance and the distinction between routing and evidence. An activation is not necessarily positive evidence; silence is not necessarily rejection. Compare fixed graph propagation, learned association weights and MES typed echoes on the same tasks. For memory models lacking explicit evidence records, evaluate native recall quality and separately account for additional explanation interfaces. Do not assume a symbolic evidence representation is necessary for all recognition.

Open question OQ-001 remains central: how a perspective entrance is discovered without presupposing a perfect feature dictionary. Charge the frontend and meta-addressing costs, or declare an oracle entrance shared by every baseline. OQ-002 asks how associations bootstrap; a prebuilt graph does not answer it.

## 5. Distributed computation, shared triggering and locality

Actors and publish/subscribe systems (R08–R09) provide close implementation analogues for knowledge-owned state, group addresses and asynchronous notifications. A MES implementation may use these systems directly. Compare direct addressed messages, topic publication, batched fan-out and hierarchical routing. Hold recipient sets and echo semantics fixed when isolating routing.

EX-003 illustrates why caller invocation count is insufficient: group addressing can reduce external calls while increasing internal events. Track logical calls, routing operations, deduplication, local comparisons, response bytes, queue delay and critical path separately. Group membership is not matching evidence. Concurrent execution is not shared addressing.

Blackboard architectures (R10) offer a useful contrasting organization of knowledge-source activation and coordination. Include a shared accumulator and a partitioned accumulator, not only a single-threaded coordinator. Local ownership can create hotspots and additional routing. Use identical placement and network constraints to distinguish architecture from deployment effects.

Logical in-place computing means that evidence handling is associated with knowledge ownership. Physical in-place computing requires measured placement and movement; a Python object method is not evidence of near-memory hardware. Neuromorphic and processing-in-memory systems (R11–R12) are potential implementation relays, not proof of MES speed or energy efficiency. Measure bytes and energy with documented tools; include routing and synchronization.

## 6. Learning and structural growth

### 6.1 Adaptive conventional indexing

Database cracking reorganizes data incrementally during query processing [R03]. This is a particularly strong precedent for knowledge-search co-evolution. MES must not claim to originate workload-driven growth, incremental maintenance or preparation for future queries. Compare adaptive conventional indexes on chronological workloads, with equivalent observation access and update budgets.

The candidate delta is the combination of knowledge-owned discovery descriptors, validated association and group changes, and discoverable search methods that can themselves evolve. Compare independently:

- Frozen versus adaptive routing with unchanged knowledge bodies.
- Frozen versus adaptive discovery descriptors with unchanged solving methods.
- Fixed versus learned grouping, controlling exposure and evidence semantics.
- Fixed versus learned search policy, controlling training and feedback costs.
- Joint growth versus each isolated mechanism and an adaptive conventional control.

A benefit produced by ordinary adaptive indexing should be attributed to that mechanism, not automatically to MES as a whole.

### 6.2 Case-based reasoning and method learning

Case-based reasoning (R13) already connects retrieval, reuse, revision and retention. Learning to rank and relevance feedback [R01] also improve discovery from experience. Compare a metadata and rule-based method catalog, learned ranking, nearest-case retrieval, and MES method discovery using identical method implementations. Test EX-004's distinction between an offered method and verified applicability. Count invalid offers, missed admissible methods, verification costs and downstream task success. A retrieved path fragment must be checked against current preconditions; it is not execution authority.

MET is a candidate relay: its method-learning machinery could improve localization and discovery policies. This is not evidence that MET has already learned a superior policy. Use frozen-method and frozen-discovery controls to separate solving, discoverability and discovery-method intelligence. Include task graph and path retrieval only when comparable representations and ground truth are available.

### 6.3 Anticipatory preparation

Caching, prefetching, materialization and adaptive index construction are strong alternatives to EXT-004. Use the same prediction signals, chronological split, memory and preparation budget. Compare no preparation, recency/frequency caching, workload-informed indexing, and MES preparation. Include distribution shifts and preparations that are never used. Charge validation, expiry and rollback as well as creation and maintenance. A prediction or preparation is not an observation of the future.

## 7. Biological related work and competing explanations

Sparse coding, recurrent processing, associative learning and evidence accumulation are relevant functional analogues (R05–R07, R14–R15). They are not evidence for a literal IR tree, a same-perspective chain or an explicit query identifier in the brain. The existence of fast recognition does not exclude parallel exhaustive comparison at some neural level.

MES-006 and EX-005 distinguish convergent triggering (many cues lead to a shared response) from divergent activation (a cue activates several candidate memories or functions). The software demonstration establishes only a possible reuse pattern. Alternative evolutionary accounts include a shared ancestral mechanism, independent mechanisms later integrated, or similar functions realized by different mechanisms. Foraging, navigation and social behavior are alternative selection pressures. Comparative neuroscience, developmental and circuit evidence are required to discriminate these accounts.

TH-013–TH-016 / CE-023–CE-026 remain biological hypotheses. No engineering experiment can establish their evolutionary chronology. Seek specialist review, noninvasive or existing ethical data where appropriate, and preregistered discriminating predictions. Avoid equating software operation counts with neural energy or latency.

## 8. Baseline registry and experiment assignment

The B0–B5 identifiers below preserve the registry in TESTABLE-HYPOTHESES.md. Additional C-series controls are local to this document; they supplement rather than replace those identifiers.

| ID | Comparator | Main role |
|---|---|---|
| B0 | Exhaustive matching, vectorized as applicable | Correctness oracle; dense workload |
| B1 | Optimized inverted index with scoring | Primary sparse retrieval comparison |
| B2 | Dynamic metric tree or ANN | Neighborhood localization |
| B3 | Sharded inverted index with local aggregation and batching | Placement, communication and ownership |
| B4 | Frozen MES, identical IR and comparator | Growth and policy ablation |
| B5 | Adaptive conventional index or retrieval policy | Adaptation and lifecycle cost |
| C1 | Positional sequence index and exact substring matching | Temporal structure |
| C2 | Fixed spreading activation and associative retrieval | Cue-driven recall |
| C3 | Actor/pub-sub routing and shared/partitioned blackboard | Calling and coordination |
| C4 | Fixed and learned method catalog/case retrieval | Method discoverability |
| C5 | Cache/prefetch/materialization controls | Anticipatory benefit |
| C6 | Fresh learner, non-danger pretraining, matched transferred learner | Trigger transfer and alternative origins |

| Hypotheses | Required comparison focus |
|---|---|
| TH-001–002 | B0/B1/B3; fixed semantics and placement |
| TH-003 | B1/B3 with valid early stopping; C3 |
| TH-004 | B1/B4/B5 with updates and maintenance |
| TH-005–006 | B1/B2, C1 when applicable; matched structural features |
| TH-007–008 | B4/B5/C3/C4; growth and grouping ablations |
| TH-009 | B4/B5/C5; chronological workload and unused preparation |
| TH-010 | B4/B5/C4; equal training budget and held-out tasks |
| TH-011–012 | C6 and domain-native comparators; transfer cost and quality |
| TH-013–016 | Independent biological competing models; not B0–B5 benchmarks |

## 9. Fairness contract and reproducibility

Conformance before runtime: apply the relevant SPEC-001–004 profiles, verify exact scores against B0 on tractable cases, and retain failures. For approximate modes report quality-cost curves, not isolated best timings. Declare unknown coverage rather than fabricating a complete answer. Use the same snapshot, information, comparators, tie rules, query distribution, resource ceilings and tuning opportunity. Include frontend, localization, routing, comparison, aggregation and decision time. Separate cold and warm cache, build and update costs, and online versus offline adaptation. Report p50/p95/p99, throughput, memory, bytes, comparisons, recall@k and abstentions. Use independent seeds, paired queries and confidence intervals under a preregistered decision rule.

A lifecycle accounting model is:

```
C_total = C_build + C_train + C_validate + C_updates
        + C_queries + C_maintenance + C_rollback
```

Use consistent units or report a vector rather than summing incomparable quantities. Report preparation cost even when unused. If exact quality differs, a latency advantage is not a valid exact comparison. A faster approximate system may still be valuable at a declared quality level. Include break-even workload, dense and skewed cases, and negative results. Do not exclude failed queries from latency statistics without reporting them.

The first experiment should be B0/B1/B3 versus K0 on identical synthetic IRs. Add B2 where its metric applies. Then turn on one growth mechanism at a time using B4/B5. Only then test joint adaptation and cross-domain transfer. The five examples are fixtures, not independent benchmarks.

## 10. Candidate structural delta and explicit leftovers

MES's research proposition is an integration: vertical knowledge bodies and horizontal perspective associations; typed calling and local evidence; optional variable-granularity localization; bidirectional discovery; validated growth of individual and collective discovery descriptors; and co-evolution of knowledge, search structures and search methods. Each component has substantial precedents or analogues. Whether this integration supplies a distinct and useful capability is open.

A strong related-work relay should identify an existing system that already implements the combination, reproduce an equivalent baseline, or expose a counterexample. Such work is a contribution, not a threat to the project. If conventional mechanisms achieve the same results at lower cost, retain that result, narrow the claim and reuse the better mechanism.

Remaining priorities: verify the bibliography and expand primary literature on modern dynamic pruning, learned indexes, content-addressable memory, active databases, self-organizing agent networks, continual retrieval learning and neuroscience; check historical SI interfaces before asserting compatibility; implement the comparators and independently reproduce the fixtures. No exhaustive novelty search, formal comparative neuroscience review or new performance experiment has been performed here.

## 11. Representative references and review queue

**Public source pages consulted for this draft**

- R01. Manning, C. D., Raghavan, P., & Schütze, H. (2008). *Introduction to Information Retrieval*. Cambridge University Press. [Companion book](https://nlp.stanford.edu/IR-book/). Particularly chapters 1–2, 4–9.
- R02. Stanford CS276. *Efficient Scoring* lecture notes. [PDF](https://web.stanford.edu/class/cs276/handouts/efficient_scoring_cs276_2013_1.pdf). WAND implementation entry point; verify original WAND and block-max publications in the next review.
- R03. Idreos, S., Kersten, M., & Manegold, S. (2007). Database Cracking. CIDR, 68–78. [Publication page](https://stratos.seas.harvard.edu/publications/database-cracking). See also [Adaptive Indexing in Modern Database Kernels](https://stratos.seas.harvard.edu/publications/adaptive-indexing-modern-database-kernels) (Idreos, Manegold & Graefe, 2012).

**Further bibliographic leads — full-text verification pending**

- R04. Malkov & Yashunin. Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs. IEEE TPAMI (2020). [DOI](https://doi.org/10.1109/TPAMI.2018.2889473).
- R05. Collins & Loftus (1975). A spreading-activation theory of semantic processing. Psychological Review. [DOI](https://doi.org/10.1037/0033-295X.82.6.407).
- R06. Hopfield (1982). Neural networks and physical systems with emergent collective computational abilities. PNAS. [DOI](https://doi.org/10.1073/pnas.79.8.2554).
- R07. Olshausen & Field (1996). Emergence of simple-cell receptive field properties by learning a sparse code for natural images. Nature. [DOI](https://doi.org/10.1038/381607a0).
- R08. Hewitt, Bishop & Steiger (1973). A universal modular ACTOR formalism for artificial intelligence. IJCAI.
- R09. Eugster et al. (2003). The many faces of publish/subscribe. ACM Computing Surveys. [DOI](https://doi.org/10.1145/857076.857078).
- R10. Nii (1986). Blackboard systems. AI Magazine (two-part survey).
- R11. Davies et al. (2018). Loihi: A neuromorphic manycore processor with on-chip learning. IEEE Micro. [DOI](https://doi.org/10.1109/MM.2018.112130359).
- R12. Mutlu et al. (2019). Processing data where it makes sense: Enabling in-memory computation. Review lead; verify publication version before formal citation.
- R13. Aamodt & Plaza (1994). Case-based reasoning: Foundational issues, methodological variations, and system approaches. AI Communications.
- R14. Ratcliff (1978). A theory of memory retrieval. Psychological Review.
- R15. LeDoux (2012). Rethinking the emotional brain. Neuron. [DOI](https://doi.org/10.1016/j.neuron.2012.02.004).

## 12. Collective Learning invitation

Readers may contribute a stronger baseline, a source correction, a reproducible negative result, a more economical growth mechanism or a biological alternative. Record the affected CE, TH and OQ identifiers, implementation revision, comparison contract and remaining residual. A contribution need not accept the full SI framework.

> Let established methods set the standard. Let new structural combinations earn their value through fair comparison. Let negative evidence improve the next Relay.

**License:** Apache-2.0 (project license).
