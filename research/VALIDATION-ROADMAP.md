# Validation Roadmap — MES-SI

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed implementation and validation plan; no new benchmark results

## 1. Purpose and resource discipline

The objective is not to build every proposed intelligence structure at once. It is to discover which structural changes produce reproducible computational value, under which conditions, and at what lifecycle cost.

MES-SI asks whether knowledge can participate in its own discovery, accumulate evidence locally, learn how to be found collectively, and improve the conditions of future computation. Each of these questions deserves an independently falsifiable experiment.

Brain-inspired thinking, including the DBM design perspective, motivates alternatives to passive data, centralized coordination and habitual separation of storage from computation. Selective activation, local computation, limited data movement, incremental growth and timely response are useful design constraints. Neither software locality nor a successful engineering experiment establishes a biological mechanism.

For a small human–AI research team, the recommended strategy is **Minimum Viable Validation (MVV)**: build the smallest executable contrast capable of distinguishing two competing explanations. Prefer a reusable correctness oracle and a discriminating negative result over a large demonstration without controls.

The governing documents are [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), and [Open Questions](OPEN-QUESTIONS.md). Their CE, TH, B, C and OQ identifiers remain authoritative. This roadmap introduces stage and work-package labels, not replacement claim identifiers.

## 2. Starting assets and evidence boundary

| Asset | Starting contribution | Remaining work |
|---|---|---|
| [SPEC-001](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) | K0 evidence and snapshot semantics | Reference implementation and K01–K16 checks |
| [SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) | Calling, grouping, propagation and completion | CE01–CE18 checks; actual scheduling experiments |
| [SPEC-003](../specs/SPEC-003-Variable-Granularity-Localization.md) | Alignment, refinement and bound contracts | VL01–VL20 checks; localization controls |
| [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md) | Versioned growth and discoverability | GD01–GD24 checks; learning and recovery |
| [EX-001](../examples/EX-001-Recognizing-an-Animal.md) | Object recognition fixture | Scale, hidden perspectives and dense collisions |
| [EX-002](../examples/EX-002-Recognizing-a-Song-from-a-Fragment.md) | Relative interval and fragment fixture | Streaming, noise and sequence controls |
| [EX-003](../examples/EX-003-Individual-versus-Group-Calling.md) | Calling equivalence and propagation accounting | Real concurrency and placement controls |
| [EX-004](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md) | Descriptor improvement fixture | Autonomous learning and held-out tasks |
| [EX-005](../examples/EX-005-From-Danger-Trigger-to-Search.md) | Trigger-kernel reuse fixture | Learned transfer versus matched controls |

The Examples report small executable demonstrations. Reproduce them before extending them. Their reported outcomes are not independent replication, full SPEC conformance, or large-scale performance evidence. The 78 proposed SPEC checks are an inventory, not a passed test count.

## 3. Stage map and dependency gates

| Stage | Scope | Hypotheses | Required exit artifact |
|---|---|---|---|
| V0 | Semantic kernel and applicable conformance | CE-001–CE-010 checks | Oracle, traces, supported-profile manifest |
| V1 | Sparse retrieval, placement, incremental maintenance | TH-001, TH-002, TH-004 | Matched quality-cost and lifecycle benchmark |
| V2 | Adaptive localization and timely recognition | TH-003, TH-005, TH-006 | Coverage, certification and error-cost frontier |
| V3 | Growing individual and collective discoverability | TH-007–TH-010 | Chronological adaptation and net-value report |
| V4 | Transfer and generalization | TH-011, TH-012 | Matched transfer experiment and independent adapters |
| VB | Independent biological investigation | TH-013–TH-016 | Specialist evidence and explicit inference limits |

```mermaid
flowchart TD
    A[V0: Semantic conformance] --> B[V1: Search and lifecycle]
    B --> C[V2: Adaptive localization]
    C --> D[V3: Growing intelligence]
    D --> E[V4: Transfer and generalization]
    F[VB: Independent biological research] -. informs design .-> A
    B -. residual .-> A
    C -. residual .-> B
    D -. residual .-> C
    E -. residual .-> D
```

The arrows express recommended dependencies, not a compulsory implementation sequence. A narrowly scoped V3 experiment may proceed with a conforming frozen kernel without waiting for all V2 benchmarks. A failed gate blocks claims relying on that gate, not unrelated research. VB has no engineering-success prerequisite.

## 4. V0 — Minimum viable semantic kernel

### WP-00: Reproduction and oracle

Extract the executable Example fixtures into independent test files. Record the source revision, Python version, invocation and actual output. Do not silently change expected results to match an implementation.

Implement an exhaustive oracle over an immutable IR snapshot. For K0, compute the signed weighted evidence score once per eligible observation, retain coverage separately, and distinguish unknown from explicit negative evidence. Define tie handling, candidate eligibility and deterministic ordering. Compare complete rankings only over equivalent candidate scopes; separately account for unseen candidates and any zero-score eligibility rules.

Implement the smallest MES adapter using explicit perspective IDs, adjacency associations and candidate-owned accumulators. A single-process implementation is sufficient for logical locality; no distributed runtime is required yet.

### WP-01: Conformance and adversarial fixtures

Use fixed fixtures plus seeded generated cases: empty queries, missing perspectives, conflicting evidence, duplicate delivery, negative scores, ties, no-match cases, overlapping groups, bounded cycles, budget exhaustion, stale revisions and cancellation. Test exact top-k only when its scope and remaining bounds justify the claim. Discovery signals must never become evidence or execution authority by themselves.

Declare the actual profiles supported. Start with K0, then introduce G0, L0 and GR0 only as needed. More advanced profiles require their own applicable checks. Unsupported tests are reported as NOT IMPLEMENTED, not PASS.

**Gate:** exact agreement with the oracle under declared exact semantics, all applicable hard invariants satisfied, and reproducible failure traces for any unresolved case. A semantic discrepancy stops the affected timing comparison.

**Deliverable:** a small executable reference kernel, test manifest and machine-readable conformance report. This alone is a useful first Relay.

## 5. V1 — Establish the engineering value of the kernel

### WP-10: The primary sparse retrieval contrast (TH-001)

Compare B0 exhaustive matching, B1 optimized inverted index and MES K0. B1 must use efficient posting traversal and equivalent scoring, not a deliberately weak implementation. Share the IR representation and comparator wherever possible. Include B2 when the metric is appropriate.

Begin with N = 1,000 synthetic IRs and a fixed seeded query stream. Sweep perspective cardinality, posting density, skew, correlations and missingness. Increase to 10,000 and 100,000 only after correctness and instrumentation are stable. These are proposed scales, not capacity claims. Include a dense workload where sparse activation is expected to lose its advantage.

Measure comparisons, candidate visits, latency distribution, throughput, peak memory and index construction cost. Record logical caller calls and internal propagation separately. Report crossover regions rather than a single average speedup.

### WP-11: Placement and local accumulation (TH-002)

Compare central aggregation, candidate-owned aggregation and B3 sharded index with local aggregation. Hold placement, replication, batching and evidence semantics constant. Start with a deterministic message-cost simulator; then, if justified, run separate processes or machines. Simulated messages are not measured network traffic.

Measure bytes, messages, synchronization, ownership skew, provenance overhead and time to validated answer. Add C3 actor/pub-sub or blackboard controls when routing architecture is the experimental variable. If B3 explains the entire benefit, record that result as a useful localization of the mechanism.

### WP-12: Incremental lifecycle (TH-004)

Replay insertions, deletions, replacements and queries against versioned snapshots. Compare incremental MES, incremental B1/B5 and rebuild strategies. Charge construction, update, invalidation, garbage collection, recovery and maintenance. Measure update visibility and query quality during change.

**Gate:** matched semantic quality and a reproducible cost comparison. A positive performance advantage is not required to complete the stage. If no practical advantage over B1/B3 survives, narrow the claim to the observed regime or redirect effort toward growing discoverability rather than scaling an unproductive implementation.

## 6. V2 — Adaptive localization and recognition

### WP-20: Early recognition (TH-003)

Replay identical timestamped evidence arrivals for full-wait, certified early-stop and calibrated approximate-stop policies. Include an optimized comparator with equivalent pruning and stopping capabilities. Vary delayed decisive observations, negative evidence, unseen candidates and cancellation. Record time to validated answer, coverage, false acceptance, abstention and late-echo handling. A fast wrong answer is not a successful early recognition.

### WP-21: Variable granularity (TH-005)

Compare direct associations, fixed buckets, differential trees, adaptive refinement and applicable B2 methods. Implement L1 before considering learned L2 policies. Exercise COARSE, REFINE, WIDEN, BRANCH, SWITCH and STOP where supported. Record the cost of alignment and certificate computation. Separate exact bounds from heuristic routing. Ablate widening and learned alignment.

### WP-22: Composite perspectives (TH-006)

Use EX-001 feature collisions, EX-002 interval permutations and EX-004 incompatible method preconditions. Compare atomic perspectives with relational, sequence and subtree perspectives; include C1 positional or exact substring controls. Hold available information constant. Count representation and alignment costs and avoid double counting dependent observations.

**Gate:** valid coverage and stopping semantics, matched quality or registered non-inferiority, and a measured error-cost frontier. Preserve examples where additional structural information is unnecessary or harmful.

## 7. V3 — Growing discoverability and future readiness

![Triple co-evolution of knowledge, search structure and search method](../figures/Fig-007-Triple-Co-Evolution.png)

### WP-30: Individual discoverability (TH-007)

Freeze the solver and its applicability oracle. Extend EX-004 using chronological training, validation and held-out task streams. Compare frozen descriptors (B4), human-designed changes, learned changes and B5/C4 adaptive conventional retrieval. Measure discovery recall at matched precision and response budget, downstream solution quality, rejected changes and rollback cost. This isolates learning how to be found from learning how to solve.

### WP-31: Collective discoverability (TH-008)

Extend EX-003 with learned overlapping groups, competing and complementary methods, and changing task contexts. Cross logical addressing mode with scheduling mode. Compare no-group, fixed-group, learned-group and conventional adaptive routing. Measure duplicate activations, missed candidates, communication and group maintenance. A reduction in caller calls is not sufficient evidence of reduced total work.

### WP-32: Anticipatory preparation (TH-009)

Use chronological workload replay. At each cutoff, permit preparation using only previously available evidence. Compare no preparation, cache/prefetch/materialization controls (C5), adaptive indexing and MES preparation under equal budgets. Charge unused preparations, validation, maintenance and retirement. Include workload shifts and opportunities that never arrive.

For a declared horizon H and common cost unit, record:

`NetValue(H) = avoided_query_cost - preparation_cost - validation_cost - maintenance_cost - retirement_cost`.

Use a matched counterfactual for avoided cost; do not count forecast savings as realized savings. Keep quality, privacy and authorization as independent hard gates. Report sensitivity to the cost conversion and horizon.

### WP-33: Learning discovery methods (TH-010)

Introduce MET only after a fixed-policy reference is available. Compare frozen, hand-tuned, generic adaptive and MET-guided calling, alignment, grouping and stopping policies under equal tuning budgets. Begin with one policy component. Use nested chronological validation, versioned policies and rollback. Distinguish selecting a predefined configuration from learning a reusable method.

**Gate:** growth proposals are validated, versioned and reversible; evaluation uses independent future tasks; all learning and maintenance costs are included. A negative net value is an admissible research outcome. Do not deploy proactive discovery without bounded response and permission controls.

## 8. V4 — Capability transfer and generalization

### WP-40: Trigger transfer (TH-011)

EX-005 demonstrates a possible reuse of a trigger kernel, not learned transfer. Construct a source task in which trigger associations are learned rather than manually supplied. Transfer a declared subset of learned structure to a new search task. Compare a fresh learner, danger-task pretraining, matched non-danger pretraining and a transferred learner with equivalent exposure (C6). Control architecture, data, training budget and target information. Measure samples and compute to reach a fixed target quality, final performance and negative transfer.

### WP-41: Independent domain adapters (TH-012)

Freeze the core calling, evidence, coverage and growth contracts. Implement independent adapters for object IR, synthetic or appropriately licensed musical fragments, and method-task retrieval. Compare with domain-specific B1/B2/C1/C4 systems. Record adapter effort, domain-specific exceptions, quality and cost. Reuse of an interface alone does not establish general intelligence or improved transfer.

**Gate:** independently reproducible transfer contrasts and a clear accounting of which core mechanisms remain unchanged. Record domain-specific requirements as Explicit Leftovers rather than hiding them in the frontend.

## 9. VB — Independent biological and physical research

TH-013 concerns perspective-sensitive associative activation; TH-014 concerns shared triggering and coordination; TH-015 concerns local learning and future discoverability; TH-016 concerns the possible evolutionary contribution of danger triggering to generalized search.

Start with specialist literature review and competing explanations, not an experiment designed to confirm the mountain metaphor. For TH-016 distinguish danger-origin, common-ancestor, independent-origin/integration and functional-analogy hypotheses. Consider foraging, navigation and other selection pressures. Behavioral resemblance is insufficient to infer homologous circuitry or evolutionary direction.

Any human or animal study requires appropriate expertise, ethics approval where applicable, and suitable data access. No such study is commissioned or completed here. Physical in-place computing (OQ-024) may be investigated separately through measured memory traffic, placement and energy on documented hardware. Software operation counts are not biological energy measurements.

## 10. Common measurement and decision protocol

Use the baseline registry B0–B5 and controls C1–C6 without renumbering. Register workload generation, seeds, data splits, hardware, versions, tuning budget, quality constraints, primary metric and practical effect threshold before final evaluation. Use the illustrative thresholds in TESTABLE-HYPOTHESES only after justification; exact modes require exact agreement. Determine sample size from pilot variance. Report paired uncertainty intervals, tail latency, cold/warm conditions, and multiplicity handling where appropriate.

Report all costs in their native units before converting to a common utility. Separate query work, critical-path latency, communication, memory and lifecycle costs. Do not equate logical calls with physical operations. Compare Pareto frontiers where a single utility would obscure tradeoffs.

Use three scoped hypothesis outcomes: SUPPORTED, REJECTED, INCONCLUSIVE. Conformance failure is a separate BLOCKED status for dependent benchmarks. Do not upgrade a fixture-supported claim to a general claim on the basis of one favorable workload.

## 11. Suggested resource envelope and stop rules

The following is a planning allocation, not a schedule or measured effort estimate. One unit represents one equal research-effort block chosen by the team. External specialist research is excluded.

| Stage | Initial effort units (of 20) | Release condition |
|---|---:|---|
| V0 | 5 | Oracle and reproducible semantic checks |
| V1 | 5 | Strong B1 contrast and cost instrumentation |
| V2 | 3 | One discriminating localization/recognition experiment |
| V3 | 5 | One chronological growth experiment before broader learning |
| V4 | 2 | One transfer contrast or independent adapter |

Reallocate after each gate. Do not purchase hardware, build a distributed platform or train a large model merely to complete a stage. First run a cheap discriminating probe. Stop or narrow an experiment when a hard invariant fails, a strong baseline eliminates the proposed benefit, resource limits are exceeded, or the evidence cannot distinguish the hypotheses. Preserve the residual and the next cheapest informative experiment.

## 12. Reproducible artifacts and Relay handoff

Suggested future layout (not present or required in v0.1.0):

```text
validation/
  kernel/
  tests/
  baselines/
  workloads/
  protocols/
  runs/<run-id>/
    manifest.yaml
    conformance.json
    metrics.csv
    traces.jsonl
    analysis.md
    residuals.md
```

A minimal run manifest:

```yaml
run_id: proposed-v1-001
status: planned
stage: V1
work_package: WP-10
claims: [CE-011]
hypotheses: [TH-001]
profiles: [K0]
baselines: [B0, B1]
source_revision: null
workload_revision: null
seeds: []
quality_gate: exact_agreement
primary_metric: comparisons_per_validated_query
practical_threshold: null
resource_budget: null
conformance_report: null
raw_results: null
outcome: null
remaining_residuals: []
next_relay: null
```

Null values are deliberate placeholders, not evidence. Each completed run should include the exact invocation, environment, raw outputs, deviations, negative results and a reproducible minimal counterexample when applicable. Update the claims ledger with scoped evidence rather than replacing earlier evidence. Link open questions and the planned [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md). A Relay contributor may deliver a single oracle test, strong baseline, counterexample, adapter or specialist review without implementing the full framework.

## 13. First recommended implementation slice

1. Reproduce EX-001 and EX-003; retain their original outputs.
2. Extract the K0 comparator and exhaustive oracle into a shared test harness.
3. Implement direct perspective associations and candidate-owned accumulation.
4. Implement an optimized B1 with identical scoring and candidate semantics.
5. Run a small sparse/dense workload sweep with complete cost accounting.
6. Publish the results, including any absence of advantage, before adding adaptive grouping or MET.

This is the shortest proposed route to a discriminating MES-specific engineering question. It is not a claim that B1 will be inferior. If the kernel is equivalent in cost, the next Relay can investigate growth and discoverability as distinct hypotheses rather than repeatedly benchmarking the same mechanism.

## 14. Explicit leftovers

The roadmap does not solve perspective identity discovery, association bootstrap, learned grouping credit assignment, physical locality, autonomous MET, or biological evolutionary inference. The first kernel assumes explicit perspective IDs; later experiments must remove that assumption and charge the resulting localization cost (OQ-001–003). Proposed workload scales, effort allocations and stage gates are adjustable research choices. No new implementation, benchmark or independent replication is reported in this document. Figure and registry links refer to planned repository assets.

> Build the smallest discriminating experiment. Let conformance govern runtime. Let strong baselines govern claims. Let residuals govern the next Relay.
