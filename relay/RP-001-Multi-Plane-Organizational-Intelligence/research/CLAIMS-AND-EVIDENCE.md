# MPOI — Claims and Evidence

**Relay Piece:** RP-001 — Beyond Mountain-Echo Search: Multi-Plane Organizational Intelligence  
**Parent:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Research governance ledger; proposed architecture, partially exercised reference fixtures  
**License:** Apache-2.0 (inherited from parent repository)

## 1. Purpose and reading contract

MPOI investigates whether native objects can retain their identity and authoritative computation while alternative organizational planes expose different computational opportunities, exchange evidence, localize residuals, and evolve under explicit constraints.

This ledger separates what has been defined, what follows analytically under stated assumptions, what has been exercised in executable examples, and what remains an empirical research question. It is not a certification of the architecture, a claim of biological discovery, or a claim of priority over existing indexing, transformation, multi-view, or adaptive database techniques.

The nine structural principles in [RP-001](../RP-001-Beyond-Mountain-Echo-Search.md) retain their original identifiers. The claim IDs below are local to this ledger. H-001 through H-010 retain the meanings assigned in the main text. Specifications govern interfaces; examples illustrate and test subsets of those interfaces; extensions propose further research. This ledger does not silently amend any specification.

## 2. Evidence classes and status vocabulary

| Class | Meaning | Permitted conclusion |
|---|---|---|
| D | Definition or design contract | A requirement has been stated, not implemented |
| A | Analytical or mathematical argument | A conclusion follows within explicit assumptions |
| F | Executed synthetic fixture | A particular executable example passed its assertions |
| E | Controlled engineering experiment | A measured result within a specified implementation and workload |
| X | External observation or empirical dataset | A finding conditional on provenance, measurement and calibration |
| B | Biological observation or hypothesis | Inspiration or independently established biological finding, as applicable |

Use `DEFINED`, `ANALYTIC_CONDITIONAL`, `FIXTURE_SUPPORTED`, `OPEN`, `CONTRADICTED`, or `SUPERSEDED` to describe individual claims. Multiple labels may apply to different parts of a claim. A fixture-supported claim is not promoted to engineering validation without a controlled implementation test. No E-class performance benchmark or independently validated biological mechanism is registered in this revision.

A failed comparison gate is not a negative observation about the underlying object. Missing evidence is not zero evidence. A repeated derived observation does not create an independent source. An unresolved claim remains an Explicit Leftover rather than being assigned artificial certainty.

## 3. Structural claim register

| Claim | Structural principle | Bounded assertion | Evidence | Status / principal boundary |
|---|---|---|---|---|
| C-001 | MPOI-SD-001 Native Object Preservation | Alternative projections can retain native identity and leave authoritative source state unchanged | EV-01, EV-05, EV-06, EV-08, EV-09 | DEFINED; FIXTURE_SUPPORTED for immutable examples; distributed ownership open |
| C-002 | MPOI-SD-002 Multi-Plane Organization | Multiple task-specific organizations can refer to the same object population | EV-01, EV-05, EV-06, EV-08 | FIXTURE_SUPPORTED; general interoperability open |
| C-003 | MPOI-SD-003 Organizational Implementation Neutrality | Distinct implementations may satisfy the same declared output contract | EV-02, EV-05, EV-06 | FIXTURE_SUPPORTED for DFT/FFT and three routing topologies; arbitrary substitution not guaranteed |
| C-004 | MPOI-SD-004 Semantic Coupling and Algorithmic Decoupling | Plane algorithms can vary without changing native comparison semantics when the interface contract is preserved | EV-02, EV-06 | FIXTURE_SUPPORTED; interface and maintenance coupling remain |
| C-005 | MPOI-SD-005 Learnable Organizational Planes | A bounded policy can select and replace organizations under changing workloads | EV-04, EV-09, EV-11 | FIXTURE_SUPPORTED for finite candidates; autonomous learning open |
| C-006 | MPOI-SD-006 Latent Information Revelation | A transformed or reorganized representation can expose task-relevant structure; external observations can add information | EV-05, EV-07, EV-08 | ANALYTIC_CONDITIONAL and FIXTURE_SUPPORTED; independent evidence gain not established |
| C-007 | MPOI-SD-007 Cross-Plane Residual | Aligned outputs can produce typed discrepancies that guide investigation | EV-03, EV-05, EV-07, EV-10 | FIXTURE_SUPPORTED; general localization accuracy open |
| C-008 | MPOI-SD-008 Cross-Plane Computational Relay | Typed results can feed another computation while retaining provenance and budget constraints | EV-03, EV-07, EV-11 | FIXTURE_SUPPORTED for local models; distributed delivery and causal claims open |
| C-009 | MPOI-SD-009 Organizational Plane Discovery | Candidate creation, replacement and retirement can be framed as a bounded search problem | EV-04, EV-09, EV-11 | DEFINED; finite selection exercised; open-ended invention open |

### 3.1 Additional research claims

| Claim | Assertion | Evidence | Boundary |
|---|---|---|---|
| C-010 | Method path organization can reveal candidates missed by domain-only retrieval | EV-08 | Synthetic exact-path oracle; no actual method transfer demonstrated |
| C-011 | Applicability is distinct from structural similarity | EV-08 | Manually declared prerequisites; semantic inference not tested |
| C-012 | Discriminating probes can reduce a finite hypothesis set | EV-10 | Deterministic, mutually exclusive hypotheses; unknown and combined causes open |
| C-013 | A failed single delta need not invalidate every descendant | EV-11 | Constructive counterexample to unconditional pruning; not a general pruning algorithm |
| C-014 | Retirement can be preferable to continued maintenance | EV-09 | Modeled costs and supplied workload forecast; not a measured operational benefit |
| C-015 | Brain-inspired constraints may motivate useful computational organizations | EV-12 | OPEN; no mapping to actual neural circuitry or evolutionary ancestry established |
| C-016 | Discovery and investigation paths may be transferable learning objects | EV-13 | OPEN; proposed record structure, not a demonstrated learning capability |

## 4. Evidence register and source navigation

| Evidence | Class | Source | Scope |
|---|---|---|---|
| EV-01 | D | [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md) | Object and plane references, descriptors, snapshots, execution contracts |
| EV-02 | D | [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md) | Membership, alignment, invocation, authority and response collection |
| EV-03 | D | [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md) | Evidence lineage, comparison gates, typed residuals and bounded relay |
| EV-04 | D | [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md) | Candidate deltas, validation, publication and retirement |
| EV-05 | A/F | [EX-001](../examples/EX-001-Fourier-Transform-as-an-Alternative-Computational-Plane.md) | Transform and reconstruction |
| EV-06 | F | [EX-002](../examples/EX-002-Mountain-Echo-Search-as-a-Secondary-Organizational-Plane.md) | Alternative localization topologies |
| EV-07 | F | [EX-003](../examples/EX-003-CDS-and-Cross-Plane-Credit-Risk-Revelation.md) | Conditional comparison, evidence lineage and scenario relay |
| EV-08 | F | [EX-004](../examples/EX-004-Method-Learning-across-Organizational-Planes.md) | Method retrieval and applicability |
| EV-09 | F | [EX-005](../examples/EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md) | Workload-dependent organization selection |
| EV-10 | F | [EXT-003](../extensions/EXT-003-Cross-Plane-Falsification-and-Residual-Localization.md) | Finite hypothesis elimination |
| EV-11 | F | [EXT-004](../extensions/EXT-004-CDE-and-the-Evolution-of-Organizational-Planes.md) | Coordinated deltas and versioned publication |
| EV-12 | D/B hypothesis | [EXT-001](../extensions/EXT-001-Multi-Plane-Intelligence-and-Brain-Inspired-Computing.md) | Functional inspiration and open biological questions |
| EV-13 | D | [EXT-002](../extensions/EXT-002-MET-and-Organizational-Plane-Discovery.md) | Discovery method records and transfer hypotheses |

The evidence sources are not thirteen independent empirical observations. Several describe the same architecture, and the fixtures share assumptions and authorship. Do not sum their count into a confidence score.

## 5. Executed fixture evidence

All seven fenced Python reference programs in EX-001 through EX-005, EXT-003 and EXT-004 were extracted and rerun in separate Python processes during preparation of this ledger on 2026-11-25. Each exited successfully with assertions enabled. The outputs below are from that rerun, rounded for readability. No source program was modified. This is a reproducibility check in the current environment, not an independent replication.

### EV-05 — Fourier transformation

A 128-sample signal contains 5 Hz and 13 Hz components at amplitudes 1 and 0.5 under the specified sampling convention. Direct DFT and FFT agree to a maximum absolute difference of 1.303e-12. Full reconstruction error is 6.670e-16; removing the second component yields RMSE 0.35355339. Source fingerprint is unchanged.

The full complex DFT is invertible in exact arithmetic. Its magnitude-only projection is not: negating a signal preserves its magnitude spectrum while changing the source. This counterexample prevents treating every alternative representation as lossless. Frequency accessibility is not new observational evidence. Leakage, aliasing, nonstationarity and noise require separate tests. No timing benchmark was run.

### EV-06 — Mountain-Echo organization

| Measure | Chain | Group | Tree |
|---|---:|---:|---:|
| Logical addresses | 2 | 2 | 2 |
| Routing tests | 64 | 16 | 18 |
| Membership visits | 64 | 24 | 24 |
| Native comparisons | 40 | 40 | 40 |
| Activated objects | 20 | 20 | 20 |

The three implementations produce the same candidate sets, scores and rankings. The maximum score agrees with the exhaustive oracle; 12 objects remain unactivated. The source fingerprint is preserved. The unseen-candidate bound is specific to the declared scoring and routing predicates. The fixture does not prove full-population ranking equivalence for unactivated objects. Group routing is cheaper than tree routing in this particular fixture, not universally. Index construction, physical communication and maintenance are excluded from these counts.

### EV-07 — Conditional credit-risk revelation

Synthetic issuers A, B and C have rating-model five-year PDs of 5%, 4% and 3%; market-model implied probabilities are 13%, 6% and 3%. An explicitly hypothetical mapping gives 9%, 2% and 0%, yielding conditional residuals of +4, -2 and -3 percentage points. A is flagged for investigation. A guarantee scenario produces modeled losses of 3.0 and 5.4 monetary units, a difference of 2.4. The fixture preserves one quote root, rejects incompatible comparison requests, and exercises replay, conflict and budget exhaustion.

These probabilities are constructed values, not empirical default estimates. Risk-neutral and physical probabilities are not interchangeable. The mapping is not calibrated; the simplified spread model is not a full CDS valuation model. A positive residual is not evidence of a rating error without further validation. The motivating Groundbrkr article is inspiration, not independently verified empirical evidence in this ledger. The relay is a computational dependency, not proof of economic contagion.

### EV-08 — Method discoverability

| Policy | Precision | Recall | Gate evaluations |
|---|---:|---:|---:|
| Domain only | 0.50 | 0.3333 | 0 |
| Domain plus gate | 1.00 | 0.3333 | 4 |
| Exhaustive plus gate | 1.00 | 1.00 | 24 |
| Path plane plus gate | 1.00 | 1.00 | 9 |

Eight synthetic methods and three queries produce six admitted method-query pairs under the specified oracle. Path-based retrieval reduces gate evaluations by 62.5% against exhaustive gating. A method with matching path but missing monotonicity prerequisite is withheld. This is a favorable exact-path fixture, not an estimate of real-world retrieval accuracy or speed. The zero gates of the domain-only baseline mean omitted checks, not zero work. Actual adaptation and execution success remain untested.

### EV-09 — Workload-dependent evolution

| Phase | Selected policy | Operation WU | Transition WU | Probe WU | Revision |
|---|---|---:|---:|---:|---:|
| 1 | TOP | 100 | 68 | 2000 | 1 |
| 2 | TOP | 740 | 0 | 2000 | 1 |
| 3 | GROUP | 1800 | 68 | 2000 | 2 |
| 4 | SCAN | 0 | 4 | 2000 | 3 |

Total modeled cost is 10,780 WU versus 19,200 WU for always scanning, a reduction of 8,420 WU (43.85%). WU denotes an artificial work unit, not wall time or energy. The probe charge is a fixed modeled allowance, not a measured profiling cost. The experiment supplies the workload forecast and candidate library; it does not discover new algorithms. Query results agree with the oracle within the fixture. A tuned adaptive index or incremental maximum-maintenance algorithm could alter the comparison substantially.

### EV-10 — Discriminating probes

Four candidate explanations are reduced to three and then one (`stale_membership`) using two deterministic probes. An unmatched observation pattern leaves no compatible hypothesis rather than forcing a choice. The fixture validates set elimination under its declared signatures; it does not validate noisy observations, multi-cause faults, or optimal probe selection.

### EV-11 — Coordinated delta evolution

The trial gate sequence is `[False, False, True]`: SPLIT alone and REWIRE_RELAY alone fail, but their staged bundle passes. Remaining probe budget is zero, modeled gain is 35 WU, and publication history is `[0, 1, 2]`. Unauthorized and stale-revision commits are rejected by the local model. Recovery creates a new revision rather than erasing history. This is a constructive example of repairable intermediate failure, not a proof of distributed atomicity, arbitrary rollback, or CDE termination in general.

## 6. Hypothesis-to-evidence bridge

The following table is a bridge to the planned [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md), not a replacement for preregistered experiments.

| Hypothesis | Current evidence | Required next test / disconfirming outcome |
|---|---|---|
| H-001 Accessibility | EV-05, EV-06 | Equal semantics and full costs against optimized alternatives; no net benefit disconfirms scoped advantage |
| H-002 Decoupling | EV-05, EV-06 | Swap plugins under unchanged native API; invasive native changes defeat the claim for that interface |
| H-003 Localization | EV-06 | Compare recall, cost and update burden with strong inverted/range indexes; no Pareto improvement |
| H-004 Latent structure | EV-05, EV-07 | Held-out detection with controlled evidence availability; no incremental utility |
| H-005 Falsification | EV-07, EV-10 | Inject faults and confounders; excessive false localization or false alarms |
| H-006 Relay | EV-07, EV-11 | Compare typed relay with direct orchestration; overhead or semantic errors outweigh benefit |
| H-007 Method transfer | EV-08 | Held-out tasks with actual execution and adaptation; retrieval gain fails to translate into task success |
| H-008 Plane discovery | EV-09, EV-13 | Candidate generation on unseen workloads with equal search budgets; no positive net utility |
| H-009 CDE governance | EV-09, EV-11 | Adversarial budget, concurrency, cycle and recovery tests; invariant violation or nontermination |
| H-010 Cross-domain reuse | EV-01–EV-11 | Implement shared kernel in multiple domains; integration and rewrite costs exceed reuse benefit |

All ten general hypotheses remain open at engineering scale. Evidence of a mechanism in one fixture is not evidence of its comparative superiority across workloads.

## 7. Counterexample and negative-evidence register

| ID | Counterexample or threat | Required treatment |
|---|---|---|
| CX-01 | Magnitude-only Fourier representation loses phase | Declare loss and prohibit unsupported inverse reconstruction |
| CX-02 | Small value domain favors group over tree | Learn topology selection; do not impose universal hierarchy |
| CX-03 | Unactivated object is treated as negative match | Preserve unknown coverage; require certified bound or abstain |
| CX-04 | Market and physical PD differ in conditioning | Reject direct comparison or label conditional mapping |
| CX-05 | Repeated quote appears through multiple relays | Deduplicate roots and assess dependence |
| CX-06 | Matching method path lacks prerequisite | Withhold execution; preserve adaptation opportunity |
| CX-07 | Update-heavy workload defeats materialized top result | Reevaluate full lifecycle cost and permit retirement |
| CX-08 | Every listed explanation fails | Preserve leftover; expand hypothesis space |
| CX-09 | Single delta fails but coordinated bundle succeeds | Prune only with a valid descendant-scope certificate |
| CX-10 | Identical topology reached with different budgets or histories | Require path-sensitive equivalence before state folding |
| CX-11 | External source introduces correlated bias | Measure calibration and dependence; avoid confidence inflation |
| CX-12 | Strong conventional baseline achieves same result more cheaply | Narrow or reject comparative architecture claim |

CX-01, CX-02, CX-04–CX-09 are illustrated by executed fixtures or their explicit counterexamples. CX-03 is a contract and analytical concern; CX-10–CX-12 remain research threats, not executed results.

## 8. Baselines and attribution discipline

Fourier analysis, FFT, inverted indexes, range trees, materialized views, multi-field retrieval, graph processing, event-driven orchestration, adaptive indexing and constrained search are established families of techniques. MPOI does not claim to have invented them. The research contribution under investigation is a common organization-level contract and a governed discovery/evolution loop that can coordinate such methods across domains.

A fair benchmark must include tuned conventional alternatives, not just exhaustive scans. Hold task semantics, data access, accuracy targets, hardware and tuning budgets constant. Include projection construction, memory, maintenance, alignment, communication, validation, retirement and recovery costs. Report quality and cost separately where units cannot be meaningfully combined. Use workload drift and held-out cases, record seeds and failures, and report uncertainty across runs. An implementation that merely renames a secondary index is not sufficient evidence of architectural novelty.

## 9. Evidence promotion and conformance governance

The four specifications propose 24, 26, 30 and 32 conformance checks respectively (112 total). These are planned checks, not 112 passing tests. Executed example assertions may inform future conformance tests but cannot be counted as full kernel conformance without a traceable test-to-contract mapping.

Promotion sequence: definition review; executable fixture; independent oracle; integrated conformance; controlled baseline benchmark; held-out transfer; independent replication. K0, K1 and K2 are capability profiles, not evidence grades. Each profile requires its own declared coverage and pass criteria. A higher profile does not retroactively certify lower-profile requirements.

For every future result preserve the following fields:

```text
ClaimEvidenceRecord(
    claim_id, claim_revision, evidence_id, evidence_class,
    source_refs, source_revision, execution_environment,
    protocol_ref, input_snapshot, assumptions, oracle_ref,
    baseline_refs, metric_refs, measured_results, uncertainty,
    dependence_assessment, coverage, counterexample_refs,
    validation_status, unresolved_leftovers, reviewer_notes
)
```

This is a non-normative research ledger schema. It supplements rather than replaces the EvidenceRecord and provenance contracts in SPEC-003. Record negative and inconclusive results with the same care as positive results. Corrections should supersede earlier records while preserving their lineage. Never upgrade a claim merely because a new document repeats it.

## 10. Explicit leftovers and Relay priorities

The most immediate gaps are a shared executable kernel, systematic conformance mapping, strong baseline comparisons, realistic lifecycle cost measurements, independent evidence calibration, asynchronous relay behavior, method adaptation trials and open-ended plane generation. Biological questions require independent neuroscience evidence and are not resolved by software demonstrations.

Prioritize K0 native preservation and replacement tests, then K1 alignment and lineage tests, then K2 bounded publication and recovery. The planned [MVP validation roadmap](MVP-VALIDATION-ROADMAP.md) should define gates and artifacts for each stage. The planned [open residuals and relay register](OPEN-RESIDUALS-AND-RELAY.md) should retain unresolved issues with owners or invitation scopes rather than implying that every gap has an implementation solution.

## 11. Research conclusion

The current evidence supports a limited but useful conclusion: alternative computational organizations can be represented and exercised in small reference fixtures while preserving declared native semantics; aligned discrepancies, typed relay and constrained organization selection can be demonstrated under explicit assumptions. The broader claims of scalable organizational intelligence, autonomous method learning, cross-domain superiority and biological correspondence remain research hypotheses.

**Preserve the claim boundary. Preserve the evidence lineage. Let counterexamples guide the next relay.**
