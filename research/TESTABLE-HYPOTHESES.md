# Testable Hypotheses — MES-SI

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed experimental program; no new benchmark results

## 1. Research purpose

Can knowledge participate in its own discovery, learn how to be found, and improve the conditions of future computation? MES-SI proposes perspective-triggered associative localization, local evidence accumulation, and growing discoverability as a candidate computational organization. This document turns those proposals into experiments that can fail.

The [Claims and Evidence ledger](CLAIMS-AND-EVIDENCE.md) is the authority for CE identifiers and current evidence status. TH-001–TH-012 correspond to CE-011–CE-022; TH-013–TH-016 correspond to CE-023–CE-026. These are new experiment identifiers, not replacements for extension-local hypotheses or SPEC conformance tests. CE-001–CE-010 are prerequisites and bounded computational claims, not established performance advantages.

Brain-inspired thinking (including the DBM design perspective) is a way to escape habitual assumptions about centralized control, passive data, explicit addressing and separation of storage from computation. Limited data movement, selective activation, asynchronous response, local growth and timely decisions are design constraints worth testing. They do not imply that the brain literally implements IR trees, group identifiers or additive software scores.

## 2. Conformance before runtime

Before comparing performance, implement the applicable profiles of [SPEC-001](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md), [SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md), [SPEC-003](../specs/SPEC-003-Variable-Granularity-Localization.md) and [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md). Declare unsupported profiles explicitly.

- Use exhaustive comparison as a correctness oracle on tractable snapshots. Differentially test signed scores, ties, missing observations, retries, overlapping groups and concurrent updates.
- Preserve semantic evidence identity, provenance and coverage. Unknown, filtered, unavailable and unvisited are not negative evidence. Discovery offers are not echoes or execution authority.
- Exact early stopping requires valid bounds on all relevant competitors, including unseen candidates. Approximate stopping must declare its risk and coverage.
- Validate snapshot isolation, cancellation fences, bounded propagation and rollback before timing adaptive or concurrent implementations.
- A failed conformance gate blocks the affected performance claim; retain the failing trace as a Residual.

The five executable Examples are starting fixtures, not a substitute for these gates or independent replication.

## 3. Common experimental contract

### 3.1 Baselines and controls

| ID | Comparator | Role |
|---|---|---|
| B0 | Exhaustive matching, vectorized where appropriate | Correctness oracle and dense workload reference |
| B1 | Optimized inverted index with posting intersection/union and scoring | Primary sparse retrieval comparator |
| B2 | Dynamic metric tree or ANN index, where its metric is applicable | Approximate localization comparator |
| B3 | Sharded inverted index with local aggregation and batching | Isolate placement and communication effects |
| B4 | Frozen MES with identical IR and comparator | Isolate growth and policy learning |
| B5 | Adaptive conventional index or retrieval policy | Control for adaptation rather than architecture |

Match IR information, comparator, query semantics, hardware, concurrency, memory budget and tuning opportunity. If a baseline cannot express a relation, report that limitation and provide an equivalent representation when feasible. Do not compare an optimized MES against an intentionally naive baseline. Report cold and warm cache conditions separately. Count index construction, training, updates and maintenance rather than hiding them in preprocessing.

### 3.2 Workload and metrics

Start with synthetic IRs at N = 1,000, 10,000 and 100,000, varying perspective cardinality, skew, correlation, missingness and update rate. These are proposed scales, not measured capacity. Add independent object, synthetic or licensed music, and method-task workloads. Preserve chronological splits for adaptive experiments; separate tuning from final evaluation. Include dense, adversarial, out-of-distribution and no-match queries.

Report exact agreement or recall@k, precision@k, false acceptance, abstention, coverage, time to validated answer, p50/p95/p99 latency, throughput, node visits, comparisons, messages, bytes, synchronization, memory and lifecycle cost. Count caller calls separately from internal propagation. Measure energy only with a documented instrument or explicitly labeled proxy. Software locality is not proof of physical in-place computation.

For learning experiments report training and validation costs, rejected proposals, maintenance, drift, rollback and negative transfer. For prospective preparation charge unused and expired structures. Report per-workload results rather than only pooled averages.

### 3.3 Decision rules

Before final evaluation, register a primary metric, a practical improvement threshold, a quality non-inferiority margin, resource limits and the analysis plan. As illustrative defaults for engineering pilots, consider 10% cost reduction and at most one percentage point recall loss; exact modes require exact semantic agreement. These defaults are not universal and must be justified or revised before test exposure. Use paired queries and repeated independent seeds; choose sample size using pilot variance and the desired detectable effect. Report paired confidence intervals and tail behavior. Control multiplicity for confirmatory families or label analyses exploratory.

A hypothesis is supported only within the registered workload and constraints when the interval supports the required benefit and quality gates pass. A result that rules out the required benefit, or violates a hard gate, rejects that scoped claim. An interval spanning the decision boundary is inconclusive. Failure to establish an advantage is not proof of universal inferiority. Preserve all three outcomes.

## 4. Retrieval and localization hypotheses

### TH-001 — Sparse activation reduces unnecessary work (CE-011)

**Mechanism:** Perspective calls activate relevant associations instead of comparing every IR. **Experiment:** sweep N, posting selectivity, feature skew and correlation; compare K0 MES with B0, B1 and applicable B2. Use identical exact scores or matched approximate recall. **Primary outcome:** comparisons and total query cost at matched quality; secondary memory and tail latency. **Prediction:** sparse workloads reduce work relative to dense enumeration; any incremental advantage over B1 must survive optimized postings and batching. **Failure:** B1 matches or exceeds the registered quality-cost frontier, or dense activation eliminates the gain. Record the crossover, not just favorable sparse cases. EX-001 motivates the fixture, not the scaling claim.

### TH-002 — Local accumulation reduces coordination (CE-012)

**Mechanism:** evidence accumulates at candidate owners. **Experiment:** compare central aggregation, MES local aggregation and B3 using identical placement, replication, score semantics and network conditions. Sweep partition skew, query concurrency and echo size. **Primary outcome:** bytes transferred per validated query; secondary synchronization, messages and latency. **Prediction:** local accumulation can avoid movement of intermediate evidence when compact summaries suffice. **Failure:** routing, ownership skew or required provenance offsets savings. Include a same-placement distributed index control to distinguish locality from the MES naming scheme.

### TH-003 — Asynchronous competition enables earlier recognition (CE-013)

**Mechanism:** partial evidence and valid remaining-score bounds permit early decisions; Active Waiting protects ambiguous cases. **Experiment:** replay identical evidence arrivals with delayed decisive observations, negative evidence, unseen competitors and timeouts. Compare full wait, certified early stopping and calibrated approximate stopping; include an optimized baseline with equivalent stopping rules. **Primary outcome:** time to validated answer at matched error and abstention. **Failure:** invalid certificates, excessive premature decisions, or no meaningful latency gain after bound computation. Report exact and approximate regimes separately. EX-002 is a sequence fixture, not an asynchronous benchmark.

### TH-004 — Incremental growth reduces lifecycle cost (CE-014)

**Mechanism:** new IRs attach locally to existing associations. **Experiment:** replay insertion, deletion, replacement and drift under mixed query/update workloads; compare incremental MES, incremental B1/B5 and periodic rebuild. **Primary outcome:** amortized lifecycle cost over a fixed horizon, with query quality, update visibility and memory constraints. **Failure:** stale links, inconsistent snapshots, maintenance amplification or degraded retrieval erase the gain. Include garbage collection and recovery after failed commits.

### TH-005 — Variable granularity improves the quality-cost frontier (CE-015)

**Mechanism:** coarse calling, refinement, widening and switching allocate localization effort selectively. **Experiment:** compare fixed buckets, fixed differential trees, adaptive localization and applicable ANN methods on heterogeneous densities and distribution shifts. Hold comparator and information access fixed. **Primary outcome:** cost at matched recall, with exact certification where claimed. **Failure:** premature pruning, expensive refinement or learned alignment errors dominate. Ablate WIDEN and learned alignment separately; log every heuristic exclusion.

### TH-006 — Composite perspectives reduce false matches (CE-016)

**Mechanism:** relation, sequence and subtree perspectives distinguish candidates with identical isolated features. **Experiment:** generate feature-collision pairs, shuffled musical intervals and incompatible method preconditions. Compare atomic-only, composite and conventional relational/sequence retrieval with the same information. **Primary outcome:** false acceptance at matched true acceptance; secondary representation and alignment cost. **Failure:** no reduction on collision cases or unacceptable cost/recall tradeoff. Do not count multiple representations of one observation as independent evidence.

## 5. Growing discoverability and method learning

### TH-007 — Residual-driven discoverability improves future retrieval (CE-017)

**Mechanism:** missed discoveries and false offers modify descriptors without necessarily changing the solver. **Experiment:** freeze solver versions; compare frozen descriptors, human-designed updates, learned updates and adaptive B5 with equal training exposure. Use chronological held-out tasks and independent applicability labels. **Primary outcome:** discovery recall at matched precision and response budget; also measure downstream validated solution quality. **Failure:** gains vanish on held-out tasks, signals overwhelm callers, or solver changes explain the gain. EX-004 reports a five-task fixture, not autonomous learning.

### TH-008 — Learned collective discoverability improves group routing (CE-018)

**Mechanism:** knowledge bodies learn useful shared triggers and group memberships. **Experiment:** compare no-group, fixed-group, learned-group and adaptive conventional routing, crossing addressing mode with actual scheduling mode. Include similarity, complementarity, competition and dependency workloads; vary overlap and drift. **Primary outcome:** lifecycle cost at matched retrieval quality and response budget. **Failure:** group maintenance, duplicate events or correlated false activation exceed savings. EX-003 already illustrates that fewer caller calls can coexist with more processed events. Measure both.

### TH-009 — Anticipatory growth yields prospective net value (CE-019)

**Mechanism:** prepare reusable entrances, alignments or group structures before a future task arrives. **Experiment:** freeze preparation decisions at a chronological cutoff; compare no preparation, conventional caching/prefetching/adaptive indexing and MES preparation with equal budgets. Include workload shifts and tasks that never arrive. **Primary outcome:** net realized value = avoided query cost minus preparation, validation, maintenance and eviction cost, in declared comparable units. Quality and authority are hard gates. **Failure:** net value is nonpositive or fails to exceed adaptive comparators. Forecasts are not observed evidence; no future task information may leak into preparation.

### TH-010 — MET improves MES discovery methods (CE-020)

**Mechanism:** learn calling, alignment, grouping and stopping policies from validated residuals. **Experiment:** compare frozen, hand-tuned, generic adaptive and MET-guided policies under equal optimization and evaluation budgets. Use nested chronological validation, held-out domains and policy rollback. **Primary outcome:** end-to-end lifecycle utility at matched quality. **Failure:** tuning cost, overfitting or policy instability offsets benefits. Ablate each learned policy component; distinguish learning a method from selecting a predefined configuration. The MES–MET interface remains a candidate design.

### TH-011 — Learned trigger structures transfer across tasks (CE-021)

**Mechanism:** experience in one task changes a reusable trigger structure that accelerates learning another. **Experiment:** train artificial agents on a source danger-detection task; transfer learned structures to associative retrieval. Compare scratch, random initialization, unrelated-source transfer and matched-capacity controls; equalize target training and report source training cost. **Primary outcome:** target examples or compute required to reach a registered quality threshold; secondary total lifecycle cost. **Failure:** no advantage over controls, or negative transfer. Reusing hand-coded trigger functions (EX-005) demonstrates compatibility, not learned transfer. Include foraging/navigation source tasks to test whether danger is special.

### TH-012 — Abstract interfaces transfer across domains (CE-022)

**Mechanism:** the same call/echo/accumulation/growth contracts serve objects, music and methods. **Experiment:** independent adapters implement common interfaces with domain-specific comparators; compare against domain-specific implementations and shared conventional retrieval abstractions. **Primary outcome:** domain-specific implementation and integration effort, with conformance and domain quality gates. Record adapter size, semantic changes, engineering time and exceptions. **Failure:** each domain requires incompatible core semantics or shared interfaces impose excessive quality/cost penalties. Shared terminology alone is not transfer.

## 6. Biological and evolutionary hypotheses

These are separate research tracks, not engineering acceptance tests. The following are candidate operationalizations requiring collaboration with domain specialists, literature review, ethical approval where applicable, and appropriate statistical design. No neural or comparative data have been analyzed here.

### TH-013 — Perspective-sensitive associative activation (CE-023)

**Prediction:** partial cues selectively recruit associated representations, with cue-dependent temporal and representational patterns before full recognition. **Design:** use existing suitable neural/behavioral datasets or approved partial-cue recognition experiments; compare sparse associative, recurrent pattern-completion and feedforward models with matched predictive capacity. **Outcomes:** held-out neural/behavioral prediction, activation selectivity and temporal ordering. **Discriminator:** test cue combinations and novel feature conjunctions rather than recognition speed alone. **Failure:** the operational model provides no incremental predictive value or predicts activation patterns contradicted by data. Functional similarity does not establish literal IR nodes.

### TH-014 — Shared triggers reduce biological coordination cost (CE-024)

**Prediction:** some cues recruit a shared intermediate activation mechanism rather than merely independent parallel pathways. **Design:** compare shared-latent and independent activation models using cue combinations, timing, and existing ethically obtained perturbation data where available. **Outcomes:** out-of-sample response prediction and justified neural cost proxies. **Discriminator:** shared dependence under perturbation and generalization to new cue combinations; common input and correlated measurement noise are confounds. **Failure:** independent pathways explain observations equally well, or shared activation does not reduce the specified proxy. Do not equate neural activity counts with energy without validation.

### TH-015 — Local learning changes memory discoverability (CE-025)

**Prediction:** learning changes cue-dependent accessibility even when underlying content remains available. **Design:** longitudinal cue-retrieval tasks with matched exposure, recognition controls, attention controls and retention tests. Compare encoding-strength, attention and retrieval-link models. **Outcomes:** cue-specific retrieval probability, latency and independent content-retention measures. **Failure:** apparent accessibility changes are fully accounted for by encoding or attention, or the predicted cue-specific effect is absent. Behavioral results alone do not establish synaptic locality.

### TH-016 — Danger triggering contributed to generalized search (CE-026)

**Prediction:** a specified ancestral trigger mechanism and generalized associative retrieval exhibit homologous, developmentally or phylogenetically informative relationships beyond generic functional similarity. **Design:** comparative literature synthesis and phylogenetically controlled analysis of defensible traits across species; distinguish homology from convergence. Compare four accounts: danger-to-search generalization, common ancestor, independent origins followed by integration, and functional analogy without shared mechanism. Include foraging, navigation and social selection as alternatives. **Outcomes:** comparative model fit, uncertainty in ancestral-state reconstruction, and mechanistic evidence. **Failure:** predicted trait ordering or mechanistic continuity is contradicted, or alternative accounts explain data as well. If historical evidence cannot discriminate, retain the question as open. The E0–E5 sequence in MES-006 is functional, not a dated evolutionary lineage. TH-011 cannot establish TH-016.

## 7. Bottom-up execution order

| Stage | Entry gate | Experiments | Deliverable |
|---|---|---|---|
| V0 | Reproduce Examples; applicable SPEC conformance | CE-001–010 checks | Correctness traces and explicit unsupported profiles |
| V1 | Exact scoring and matched baseline | TH-001, 002, 004 | Sparse/dense and lifecycle benchmark |
| V2 | Valid coverage and stopping | TH-003, 005, 006 | Recognition and localization frontier |
| V3 | Versioned growth and rollback | TH-007–010 | Chronological adaptation benchmark |
| V4 | Stable core interfaces | TH-011, 012 | Transfer and independent adapters |
| VB | Specialist protocol and ethical/data approval | TH-013–016 | Separate biological evidence ledger |

V0–V4 are proposed engineering stages, not completed milestones. VB is independent; engineering progress does not require a biological conclusion.

## 8. Experiment record template

```yaml
experiment_id: TH-001-run-001
claim_ref: CE-011
status: planned
protocol_version: v0.1.0
implementation_commit: null
spec_profiles: []
conformance_report: null
baseline_commits: []
workload_manifest: null
train_validation_test_split: null
hardware_and_runtime: null
seeds: []
primary_metric: null
practical_effect_threshold: null
quality_margin: null
resource_limits: null
analysis_plan: null
raw_artifacts: []
observed_effect: null
confidence_interval: null
quality_gate_passed: null
outcome: not_run
residuals: []
replication_status: not_attempted
```

Record exclusions, failed runs and deviations before interpreting results. Archive raw traces, configurations, dataset licenses and executable scripts. Update the evidence ledger only with scoped conclusions. A failed experiment should produce a localized Residual: representation, addressing, activation, alignment, scoring, decision, growth, workload or measurement. Do not silently redefine the hypothesis after observing outcomes.

## 9. Explicit leftovers and Collective Learning

The principal unresolved issues are fair equivalence with optimized distributed indexing; meta-localization of perspective identities; learning costs and attribution of gains; physical locality; calibration under missing evidence; and the biological origin of shared triggering. The proposed thresholds and workloads are starting points requiring preregistration and domain justification. No external literature search or new benchmark execution is claimed in this document.

Independent researchers can take one hypothesis, implement one comparator, reproduce one fixture or contribute one counterexample without adopting the entire SI framework. A negative result that identifies the boundary of useful grouping or growth is a successful Relay contribution.

Related documents: [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Open Questions](OPEN-QUESTIONS.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Validation Roadmap](VALIDATION-ROADMAP.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md). Links to subsequent planned research files are reserved for repository completion.

> Let the brain inspire the question. Let the specification constrain the experiment. Let the evidence decide the answer. Let the residual open the next Relay.
