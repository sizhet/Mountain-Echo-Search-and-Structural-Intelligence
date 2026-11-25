# MPOI — Testable Hypotheses

**Relay Piece:** RP-001 — Beyond Mountain-Echo Search: Multi-Plane Organizational Intelligence  
**Parent:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed experimental protocol; engineering hypotheses remain open  
**License:** Apache-2.0 (inherited from parent repository)

## 1. Purpose and research boundary

MPOI proposes that computational organization can become an independently learnable and evolvable object. The question is not whether an alternative representation, index, or graph can be useful: established computational methods already demonstrate that possibility. The question is under which conditions the explicit integration of native-object preservation, organizational independence, cross-plane residuals, typed relay, and governed structural evolution produces measurable benefits.

This document operationalizes H-001 through H-010 from [RP-001](../RP-001-Beyond-Mountain-Echo-Search.md), preserving their identifiers and meanings. Claim and evidence references resolve to [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md). The four specifications remain normative within their declared profiles; this research plan does not add mandatory interfaces.

The seven executed reference fixtures registered in the evidence ledger are starting points, not independent replications or integrated benchmarks. No new experiment is reported as executed here. All thresholds and sample sizes below are proposed starting settings, to be frozen before confirmatory testing or revised transparently during a separate pilot.

## 2. Shared experimental contract

### 2.1 Conformance before runtime

- K0: versioned native objects, at least two additional planes, projection, execution, typed outputs, and bounded resource accounting.
- K1: applicable K0 contracts plus semantic alignment, evidence lineage, residual and bounded relay.
- K2: applicable K1 contracts plus candidate structural deltas, validation, authorized publication and retirement.

The 112 candidate checks in the four SPEC documents must be tracked individually as PASS, FAIL, NOT_RUN or NOT_APPLICABLE with justification. A profile is not conformant merely because a demonstration succeeds. Unsupported optional capabilities must be declared. Safety and authority violations are not averaged away by performance gains.

### 2.2 Controlled comparisons

Use the same native snapshots, input tasks, target semantics, quality requirements, hardware and resource limits wherever feasible. Separate algorithm choice from organizational choice by holding one fixed while varying the other. If an external plane receives additional observations, give the matched-information baseline access to those observations as well. Report the additional-information experiment separately.

Use optimized conventional alternatives, including their normal caching, indexing and maintenance mechanisms. A native scan is an explanatory baseline, not sufficient evidence of superiority. Compare against the best eligible baseline selected on development data, not retrospectively on the test set.

### 2.3 Metrics and costs

Record correctness, coverage, precision, recall, task success, latency (median and p95), throughput, peak memory, data movement, build cost, update cost, validation cost, relay cost and governance cost as applicable. Report units and measurement boundaries. Unknown quantities remain unknown.

For a fixed evaluation horizon, define:

```
C_total = C_build + C_query + C_update + C_probe
        + C_relay + C_validate + C_switch + C_retire
```

Each term must be disjoint or explicitly reconciled to prevent double counting. Include baseline costs under the same rules. Report memory and energy separately unless a defensible conversion is predeclared. A modeled work unit is not elapsed time. For matched-quality tasks with positive baseline cost, relative cost reduction is `(C_baseline - C_candidate) / C_baseline`. When quality differs, use a predeclared noninferiority margin or a Pareto comparison, not an arbitrary scalar score.

### 2.4 Proposed confirmatory decision rules

For efficiency hypotheses, an initial target is at least 10% lower primary cost at equal required correctness or at a predeclared quality noninferiority margin. For approximate retrieval, a starting recall margin is one percentage point; for exact retrieval, require exact agreement within declared scope. For quality hypotheses, a starting target is five percentage points absolute improvement on the primary task metric. These are research targets, not established effect sizes.

Use paired workload-level comparisons and 95% confidence intervals where stochastic sampling supports inference. A positive result requires the lower confidence bound to exceed the predeclared benefit threshold; a scoped negative result may be declared when the upper bound is below that threshold. Otherwise report inconclusive. Deterministic exhaustive checks use exact assertions rather than artificial confidence intervals. Any invariant failure is a failure of the tested contract, irrespective of aggregate statistics.

## 3. Hypothesis registry

| ID | Primary question | Claims | Starting evidence | Profile |
|---|---|---|---|---|
| H-001 | Computational accessibility | C-001, C-002, C-006 | EV-05, EV-06 | K0 |
| H-002 | Algorithmic decoupling | C-003, C-004 | EV-05, EV-06 | K0 |
| H-003 | Localization advantage | C-002, C-004 | EV-06 | K0 |
| H-004 | Latent structure revelation | C-006 | EV-05, EV-07 | K0/K1 |
| H-005 | Falsification and localization | C-007, C-012 | EV-07, EV-10 | K1 |
| H-006 | Composite computation by relay | C-008 | EV-07, EV-11 | K1 |
| H-007 | Method discovery and transfer | C-010, C-011, C-016 | EV-08 | K1/K2 |
| H-008 | Organizational plane discovery | C-005, C-009, C-016 | EV-09, EV-13 | K2 |
| H-009 | Constrained evolution governance | C-005, C-013, C-014 | EV-09, EV-11 | K2 |
| H-010 | Cross-domain contract reuse | C-001–C-009 | EV-01–EV-11 | K0–K2 |

## 4. Detailed experimental hypotheses

### H-001 — Alternative organization improves computational accessibility

**Hypothesis.** For a declared task family, an alternative organization can reduce the work required to expose task-relevant information without changing native semantics or inventing independent evidence.

**Design.** Extend EX-001 with signal lengths 128 through 65,536, varying spectral sparsity, noise, off-bin frequencies and query repetition. Compare direct time-domain correlation, targeted frequency evaluation, FFT and cached spectral representations. Separate full-spectrum tasks from single-frequency queries. Include transform construction and reconstruction when required by the task.

**Independent variables:** representation, algorithm, query frequency, signal length and noise. **Primary outcome:** lifecycle cost at matched detection or reconstruction quality. **Controls:** identical samples, frequency resolution, error tolerances and precision.

**Success:** meet the shared cost target in a preregistered workload region, with source integrity and quality preserved. **Disconfirmation:** no meaningful net gain against optimized alternatives in that region. **Counterexample:** a single targeted frequency query may be cheaper than constructing a full spectrum. Magnitude-only representations cannot support arbitrary reconstruction.

**Boundary:** a gain from FFT alone supports established mathematics, not a distinctive MPOI advantage. Compare the additional interface and reuse costs separately.

### H-002 — Plane algorithms can change independently of native algorithms

**Hypothesis.** Implementations satisfying a common plane contract can be substituted without invasive changes to native computation.

**Design.** Swap DFT/FFT and chain/group/range-tree adapters in EX-001/002. Freeze native schema, comparator and scoring implementation; record hashes and API changes. Test version invalidation, unsupported operations, ties, missing values and deliberately incompatible adapters. Compare with a conventional plugin architecture using the same algorithms.

**Primary outcomes:** exact contract agreement, native modifications required, adapter engineering effort and substitution downtime. **Success:** all applicable substitution checks pass, no native semantic changes are required, and incompatible substitutions are rejected. **Disconfirmation:** a purported compatible swap requires changes to native algorithms or silently changes meaning. A declared incompatible adapter is not itself a counterexample to the conditional hypothesis.

**Boundary:** successful substitution demonstrates an interface property, not elimination of semantic coupling. Conventional plugins may achieve the same result.

### H-003 — Multi-plane organization improves localization

**Hypothesis.** Task-specific perspective organization can improve candidate localization at matched coverage and lifecycle cost.

**Design.** Extend EX-002 from 32 objects to populations of 10^3, 10^4 and 10^5, varying value cardinality, skew, missingness, update frequency and query selectivity. Compare native scan, optimized inverted/range index, appropriate ANN retrieval, and MES chain/group/tree adapters. Use exact exhaustive oracles on manageable partitions and independently checked full-population queries where feasible.

**Primary outcomes:** recall at a fixed cost budget, or cost at fixed recall; report candidate coverage, routing tests, native comparisons and update burden separately. **Success:** a predeclared workload region meets the shared benefit threshold against the strongest eligible baseline. **Disconfirmation:** no improvement or increased false exclusions. **Stress:** unseen contenders, correlated perspectives, duplicate echoes, stale memberships and skewed groups.

**Boundary:** a shared logical call is not constant physical work. An unactivated object is not automatically a negative match. Early termination requires a valid remaining-evidence or coverage certificate.

### H-004 — Alternative planes reveal useful latent structure

**Hypothesis.** Alternative representations or external observation planes improve detection of task-relevant structure under controlled information availability.

**Design.** Use two arms: (A) derived representations of identical signals or object data; (B) synthetic credit scenarios with independently generated observations and controlled shared confounders. Compare native-only detection, conventional feature engineering or joined-table models, and MPOI projections. In arm B include a matched-information conventional model. Use independently generated ground-truth events, not the residual itself as the label.

**Primary outcome:** held-out detection recall at a fixed false-positive rate (initial target 5%), with calibration and uncertainty reported. **Success:** five-point recall improvement at the fixed false-positive constraint in a declared arm. **Disconfirmation:** no incremental detection benefit after matching information and tuning budgets. **Stress:** correlated evidence, leakage, risk-premium shifts and misaligned horizons.

**Boundary:** derived representations do not add independent observations. CDS-implied probabilities are not physical default probabilities without a validated mapping; the synthetic credit arm is not an empirical financial forecast.

### H-005 — Aligned residuals improve falsification and localization

**Hypothesis.** Typed residuals, comparability gates and discriminating probes improve fault localization without increasing unsupported falsification.

**Design.** Inject known faults into EX-001/002/003 and EXT-003: reconstruction loss, stale membership, routing omission, comparator defect, metric mismatch, snapshot mismatch, and combined or unknown causes. Randomize fault placement independently of the localization policy. Compare scalar residual ranking, conventional diagnostic rules, passive comparison, and active typed-probe selection under equal probe budgets.

**Primary outcomes:** top-k cause recall, false localization rate, probe cost and correct abstention. **Success:** improve cause recall by the shared quality target or reduce probe cost by the shared cost target, while not increasing false localization beyond a predeclared margin. **Disconfirmation:** alignment errors or false certainty offset the gains. **Hard checks:** NOT_COMPARABLE results must not be treated as numerical contradictions; exhaustion of a finite hypothesis list must preserve an unknown-cause leftover.

**Boundary:** a residual is an investigation trigger, not automatically a falsification. The true cause may be outside the candidate set.

### H-006 — Typed relay improves composite computation

**Hypothesis.** Explicit cross-plane relay contracts can improve composite computation reliability or cost relative to direct orchestration.

**Design.** Build a local K1 pipeline from observation through alignment, residual, downstream scenario computation and receipt. Compare direct function composition, conventional typed dataflow/event orchestration and MPOI relay using the same operations. Inject retries, duplicates, stale outputs, cycles, cancellation and budget exhaustion. Extend to asynchronous execution only when its declared contract is implemented.

**Primary outcomes:** correct end-to-end outputs, provenance completeness, duplicate-effect rate, total coordination cost and recovery behavior. **Success:** zero observed hard-contract violations and a predeclared improvement in error rate or lifecycle cost against an eligible baseline. **Disconfirmation:** coordination overhead or semantic errors outweigh benefits; duplicate evidence is counted as independent; relay exceeds its authorized budget.

**Boundary:** computational dependence is not causal propagation in the world. A downstream proposed delta is not an authorized write.

### H-007 — Plane learning improves method discovery and transfer

**Hypothesis.** Organizing methods by solution path, prerequisites and residual signatures improves discovery and validated transfer on unseen tasks.

**Design.** Extend EX-004 using executable methods in scheduling, diagnosis and search. Hold out entire task families and method variants, not random near-duplicate descriptions. Compare domain retrieval, multi-field retrieval, embedding retrieval, exhaustive applicability checks and path-plane retrieval with identical method inventories and adaptation budgets. Include path-similar but incompatible methods.

**Primary outcome:** actual held-out task success after adaptation and execution. Secondary metrics: retrieval recall, invalid recommendations, gate evaluations and adaptation cost. **Success:** at least five-point task-success gain or 10% lower total cost at matched success. **Disconfirmation:** retrieval gains fail to translate into successful execution or create excessive adaptation burden.

**Boundary:** exact synthetic path labels are not evidence that a system can infer useful paths from real methods. Measure extraction errors separately. Do not train on held-out oracle labels.

### H-008 — MET discovers useful candidate planes

**Hypothesis.** Residual-driven discovery methods can generate useful organizational candidates with positive net utility on unseen workloads.

**Design.** Extend EX-005 and EXT-002 with workload drift, previously unseen perspective combinations and misleading residuals. Compare static selection, adaptive indexing, cost-based design search, random operator search and MET-guided discovery under equal candidate/probe budgets. Distinguish selection from a fixed library, composition of known operators, and generation outside the initial library. Report each separately.

**Primary outcome:** realized lifecycle utility on held-out workload traces after all discovery and switching costs. Record forecast error, rejected candidates, no-change decisions and novelty relative to the declared operator library. **Success:** meet the shared cost target at matched quality, including discovery cost. **Disconfirmation:** generated candidates provide no net benefit or systematically overfit the development workload.

**Boundary:** selecting TOP or GROUP from a supplied library is not open-ended invention. A useful no-change decision is a legitimate outcome.

### H-009 — CDE governs bounded organizational evolution

**Hypothesis.** CDE can constrain organizational evolution while preserving native authority, evidence history and valid publication semantics.

**Design.** Extend EXT-004 with CREATE, REORGANIZE, REPLACE_ALGORITHM, SPLIT, MERGE, REWIRE_RELAY, RETIRE and RESTORE. Compare a conventional transactional configuration manager and a bounded search controller. Generate adversarial sequences with conflicting revisions, repeated deltas, dependent bundles, exhausted budgets and interrupted publication. Enumerate small state spaces and use seeded property-based tests for larger spaces.

**Primary outcomes:** invariant violations, termination, budget accounting, valid recovery and feasible-plan coverage. **Success:** zero observed violations across the declared suite; every bounded search terminates or returns an explicit stop status; no invalid intermediate state becomes active. **Disconfirmation:** any unauthorized publication, unaccounted work, nontermination within the declared limits, or invalid recovery. Compare utility and search work separately.

**Stress:** a failed individual delta may be repairable by a coordinated bundle. NoSubtree pruning requires a sound certificate over descendants. Equal topology does not imply equal path-sensitive state. Recovery publishes a new validated revision, not a silent history rewrite.

**Boundary:** finite tests cannot establish universal safety; formal invariant arguments and concurrency testing remain necessary.

### H-010 — Plane contracts transfer across domains

**Hypothesis.** Shared organizational-plane contracts reduce the cost of implementing comparable computational capabilities in distinct domains without erasing domain semantics.

**Design.** Implement signal analysis, associative recognition and method retrieval with a common K0/K1 kernel; add scheduling evolution for K2. Compare domain-specific implementations and conventional reusable plugin/dataflow frameworks. Freeze the shared kernel before the held-out domain; log every change, adapter and exception. Use matched acceptance suites and independent reviewers where available.

**Primary outcomes:** engineering effort to reach equivalent acceptance, domain-specific rewrite burden, shared contract reuse, regression defects and operational overhead. **Success:** at least 10% lower measured integration effort on held-out domains at matched correctness, without unacceptable runtime overhead. **Disconfirmation:** domain-specific rewrites or semantic compromises offset reuse. Record developer familiarity and order effects; lines of code alone are not effort.

**Boundary:** cross-domain examples sharing terminology do not establish executable interoperability. No claim of universal computation or biological equivalence follows.

## 5. Ablation matrix

| Ablation | Hold fixed | Remove or vary | Main hypotheses |
|---|---|---|---|
| A-01 | Native data and task | Alternative representation | H-001, H-004 |
| A-02 | Comparator and scoring | Routing topology | H-002, H-003 |
| A-03 | Model and task | Additional external observations | H-004 |
| A-04 | Evidence inputs | Alignment gate / lineage handling | H-005, H-006 |
| A-05 | Probe budget | Active discriminating probe policy | H-005 |
| A-06 | Downstream operations | Typed relay vs direct orchestration | H-006 |
| A-07 | Method inventory | Path and prerequisite organization | H-007 |
| A-08 | Candidate operators and budget | Learned proposal policy | H-008 |
| A-09 | Workload trace | Adaptive evolution vs frozen organization | H-008, H-009 |
| A-10 | Acceptance requirements | Shared kernel vs domain implementation | H-010 |

Unsafe ablations are isolated sandbox experiments only. Never disable publication authority or evidence controls in a live system. Record interaction effects: alignment and lineage, for example, may jointly affect downstream correctness.

## 6. Workload, sampling and reproducibility plan

Begin with deterministic fixtures and exhaustive small-state tests. For stochastic synthetic pilots, start with 30 independent seeds per workload stratum, using paired seeds across policies. This is a planning number, not a power calculation. Estimate variance on pilot data and set confirmatory sample size for the smallest meaningful effect before opening the test set. Split by independent workload, task family or time block; avoid treating repeated queries from one trace as independent samples.

Freeze development, validation and test partitions; log seeds, generator versions, source revisions, dependency versions, machine configuration, warm-up policy, timeout and failure handling. Randomize benchmark order and report cold and warm results separately. Use workload-level bootstrap or an appropriate paired analysis; report uncertainty and all failures. For multiple confirmatory claims, predeclare a primary outcome per hypothesis and a multiplicity procedure (e.g., Holm adjustment within a declared family). Exploratory findings remain labeled exploratory.

Do not discard timeouts, failed candidates or negative runs. Count consumed resources even when a candidate is rejected. Preserve raw traces and a reproducible aggregation script. For external datasets, document permissions, provenance, missingness and temporal cutoffs. Do not use future observations to predict earlier outcomes.

## 7. Experimental result record

```text
HypothesisRunRecord(
    run_id, hypothesis_id, protocol_revision,
    implementation_revision, profile, conformance_report_ref,
    dataset_ref, split_ref, seed, environment_ref,
    baseline_refs, intervention_ref, resource_budget,
    primary_metric, threshold, uncertainty_method,
    raw_trace_refs, aggregate_result_ref,
    evidence_lineage_refs, counterexample_refs,
    outcome, scope, explicit_leftovers
)
```

Suggested outcomes: `NOT_RUN`, `SUPPORTED_IN_SCOPE`, `DISCONFIRMED_IN_SCOPE`, `INCONCLUSIVE`, `INVALID_PROTOCOL`. These are experiment outcomes, not replacements for the claim statuses in the evidence ledger. A failed protocol must be retained and explained; rerunning under a revised protocol requires a new revision and run ID.

## 8. Staged validation and stopping gates

| Stage | Work | Exit gate |
|---|---|---|
| T0 | Reproduce existing fixtures | Reference assertions and known counterexamples recorded |
| T1 | K0 implementation | Applicable K0 conformance checks pass |
| T2 | Static controlled benchmarks | H-001–004 scoped results and costs recorded |
| T3 | K1 evidence and relay | Applicable K1 checks pass; H-005/006 tested |
| T4 | Method discovery and K2 evolution | Applicable K2 checks pass; H-007–009 tested |
| T5 | Held-out transfer and replication | H-010 and transfer tests; independent replication invitation |

H-004 external-evidence comparisons requiring K1 alignment belong after the relevant K1 gate. H-007 static retrieval may be piloted earlier; learned evolution requires K2. Stop a stage when hard invariants fail, resources are exhausted, or the declared quality oracle is unavailable. Preserve partial results rather than silently relaxing the gate. The companion MVP roadmap will detail implementation dependencies and deliverables.

## 9. Brain-inspired questions: separate research track

EXT-001 motivates functional hypotheses about shared triggering, local computation, adaptive association and organizational forgetting. Engineering tests may evaluate their computational usefulness, but cannot establish neural mechanisms or evolutionary ancestry. A biological study would require independently defined neural observables, competing biological models, appropriate ethical approvals where applicable, and domain-expert review. No biological result is inferred from H-001–H-010.

## 10. Research relay and navigation

- [Main research text](../RP-001-Beyond-Mountain-Echo-Search.md)
- [Claims and evidence](CLAIMS-AND-EVIDENCE.md)
- [SPEC-001 — Kernel](../specs/SPEC-001-Organizational-Plane-Kernel.md)
- [SPEC-002 — Interfaces](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md)
- [SPEC-003 — Evidence, residual and relay](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md)
- [SPEC-004 — Discovery and evolution](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md)
- [Open residuals and relay](OPEN-RESIDUALS-AND-RELAY.md) (planned companion)
- [MVP validation roadmap](MVP-VALIDATION-ROADMAP.md) (planned companion)

A valuable relay contribution may be a stronger baseline, a smaller counterexample, a more discriminating probe, an independently implemented adapter, or a negative result that narrows the applicable workload region. Update the evidence ledger only with traceable results and explicit scope. Do not promote a hypothesis merely because a related fixture passes.

> Preserve semantics before comparing performance.  
> Measure the full cost of organizational intelligence.  
> Let falsification determine where the next structural delta belongs.
