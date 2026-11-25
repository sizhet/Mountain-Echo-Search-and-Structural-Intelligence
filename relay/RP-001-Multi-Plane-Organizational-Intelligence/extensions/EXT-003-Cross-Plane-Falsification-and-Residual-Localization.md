# EXT-003 — Cross-Plane Falsification and Residual Localization

*From Alternative Computational Perspectives to Bounded, Discriminating Investigation*

**MES-SI Relay Piece RP-001 | Multi-Plane Organizational Intelligence (MPOI)**  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0  
**Status:** Exploratory extension; proposed research mechanisms and validation program  
**License:** Apache-2.0, inherited from MES-SI

## Abstract

An alternative organizational plane may reveal a discrepancy that is expensive, difficult or impossible to formulate in the original computational organization. This extension connects MPOI with cross-perspective equivalence and validation intelligence (CEVI) and dynamic-growing method learning with iterative falsification/localization (DGML-IFL). It proposes a bounded investigation process in which independently organized computations expose discrepancies, identify competing explanations, request discriminating probes and relay the resulting evidence. A residual is treated as a localization opportunity rather than automatic proof of error. The architecture preserves native authority, evidence lineage, comparison semantics and unresolved alternatives. Its research target is not a universal truth detector but an intelligence structure that learns where and how to investigate its own limitations.

## 1. Research position

The [core paper](../RP-001-Beyond-Mountain-Echo-Search.md) distinguishes Native Object Intelligence, Organizational Plane Intelligence and Cross-Plane Intelligence. This extension concentrates on the third level, particularly MPOI-SD-006, SD-007 and SD-008: latent information revelation, cross-plane residual and computational relay.

A plane can be internally consistent and still conceal a limitation. A revenue-oriented organization may not expose contingent credit exposure; a domain-oriented method index may conceal a transferable solution path; a magnitude-only spectrum may conceal phase loss. These are different failure mechanisms, not instances of one universal statistical discrepancy.

Three opportunities should remain separate:

- **Revelation by Transformation:** a different representation makes an existing structure computationally accessible.
- **Localization by Reorganization:** a different access topology reveals candidates or relationships previously missed.
- **Falsification by Alternative Perspective:** a valid alternative observation or computation challenges a scoped claim through a declared rejection rule.

The third may use the first two, but does not follow automatically from them. Even two deterministic computations on the same input can expose an implementation error; they do not thereby supply independent observations of the world.

The proposed advance is to make investigation a persistent computational responsibility shared by organizational planes, rather than a one-off comparison performed outside the system. Conventional testing, database queries, statistical diagnostics and graph analysis remain legitimate implementations and baselines.

## 2. CEVI: equivalence before disagreement

A comparison must answer a particular question for a particular subject and scope. Equal numbers may denote different quantities; unequal numbers may be compatible under different conditioning. The CEVI connection is therefore a discipline of comparison, not a claim that all perspectives can be normalized into a single score.

Before evaluating a discrepancy, record:

| Dimension | Required question |
|---|---|
| Subject | Are the objects or populations actually aligned? |
| Perspective | What property or relationship is being evaluated? |
| Metric | Are quantity, unit, orientation and aggregation compatible? |
| Time | Are horizon, observation cutoff and revision appropriate? |
| Conditioning | Are assumptions and counterfactual scenarios compatible? |
| Granularity | Which components and populations are covered or excluded? |
| Evidence | What is observed, derived, simulated or assessed? |
| Decision | What conclusion would this comparison authorize? |

[SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md) governs mapping fidelity; [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md) governs the actual comparison decision. EXACT alignment is not equivalent to COMPARABLE outputs. CONDITIONALLY_COMPARABLE outputs support a conditional residual only when the stated conditions are satisfied. NOT_COMPARABLE outputs produce an ExplicitLeftover rather than a manufactured numerical difference.

An inability to compare can itself motivate a new mapping, measurement or organizational plane. It is an alignment problem, not a quantified disagreement. The resulting question may be different from the original one and must be recorded as such.

## 3. Residual families and localization targets

Residuals should be typed by their meaning, not only their numerical magnitude. The following research taxonomy supplements, but does not modify, the normative ResidualRecord contract.

| Family | Example | Candidate localization target |
|---|---|---|
| Reconstruction | Inverse transform differs from source | Projection loss, implementation, numerical tolerance |
| Coverage | Exhaustive oracle finds an omitted candidate | Membership, routing, granularity, stale index |
| Prediction | Native observation differs from prediction | Model, observation, conditioning, native change |
| Relational | Two dependency views disagree | Missing edge, identity mapping, relation semantics |
| Applicability | Retrieved method fails prerequisite gate | Descriptor, target constraints, adaptation |
| Resource | Actual work exceeds declared budget model | Topology, workload drift, algorithm, maintenance |
| Decision | Two policies recommend incompatible actions | Objective, authority, risk tolerance, constraints |

For aligned outputs, retain the SPEC-003 form:

$$R_{ij}=D_{ij}(A_{i\rightarrow j}(Y_i),Y_j).$$

A residual may be scalar, vector, set-valued or structural. For example, a missing-candidate set is often more actionable than an aggregate recall score. Preserve its direction and affected references. Do not add unlike residual families unless a justified decision model establishes common semantics.

If aligned scalar estimates have valid bounds [a,b] and [c,d], the difference lies in [a-d,b-c] under the shared conditions. A bound crossing zero does not establish agreement; a bound excluding zero does not alone establish model falsity. Statistical rejection additionally requires a valid uncertainty model and rejection criterion. Shared sources and mapping uncertainty must be retained.

Localization is a search over candidate explanations. A useful initial partition is native state, source observation, projection, membership/topology, algorithm, metric, alignment, conditioning and relay lifecycle. More than one cause may be present. A localization candidate is not a diagnosis until discriminating evidence supports it.

## 4. DGML-IFL: iterative investigation rather than immediate correction

![Cross-plane evidence, residual and relay](../figures/Fig-003-Cross-Plane-Evidence-Residual-and-Relay.png)

*Figure 3 (planned): independently organized outputs enter a semantic comparison gate. Typed residuals or explicit leftovers can initiate bounded investigations and further computation.*

The following loop is proposed as a research-level orchestration policy over SPEC-003:

```mermaid
flowchart TD
 O[Observe outputs] --> A[Align and compare]
 A -->|Unresolved| L[Preserve leftover and request alignment]
 A -->|Comparable| R[Construct typed residual]
 R --> H[Generate competing explanations]
 H --> P[Select discriminating probe within budget]
 L --> P
 P --> E[Collect evidence with lineage]
 E --> J[Evaluate scoped claim and update candidates]
 J -->|Further justified work| H
 J -->|Stop or propose change| S[Archive result and unresolved alternatives]
```

The loop is not required to be centralized. A plane may detect a discrepancy locally, another may provide a probe, and a third may evaluate the result. Each participant retains its own algorithms and authority.

The DGML-IFL connection is the reuse of investigation paths: which discrepancy triggered the inquiry, which explanations competed, which probe distinguished them, and which assumptions prevented generalization. Failed probes should be retained as method-learning evidence, not discarded merely because they did not resolve the problem.

A candidate investigation record is:

```text
InvestigationRecord(
    investigation_id, claim_ref, comparison_refs, residual_refs,
    localization_candidate_refs, probe_plan_refs, evidence_refs,
    falsification_assessment_refs, relay_receipt_refs,
    root_execution_id, budget_policy_ref, stop_reason,
    proposed_delta_refs, unresolved_leftovers
)
```

This is a non-normative composition of existing records, not a new mandatory kernel interface. FalsificationAssessment retains the SPEC-003 outcomes SUPPORTED_WITHIN_SCOPE, CONTRADICTED_WITHIN_SCOPE, INCONCLUSIVE and INVALID_COMPARISON. A probe that cannot distinguish explanations must not be recorded as decisive evidence.

## 5. Active cross-plane probing

A plane need not wait passively for a complete result from another plane. Within its declared capabilities it may request a new measurement, alternative computation, finer-grained localization or independent verification.

A useful probe identifies the claim, competing explanations, predicted outcomes under each explanation, required observations, expected cost and rejection rule. If two hypotheses predict the same result, that probe cannot distinguish them. If predictions are uncertain, a probe may reduce uncertainty without resolving the claim.

For a small hypothesis set, a simple candidate policy ranks probes by the number of unresolved hypothesis pairs they can distinguish per estimated work unit. This is only a heuristic; it assumes declared predictions and comparable costs. Probabilistic information gain is an alternative when calibrated probabilities are available. Neither policy should manufacture priors or ignore safety and authority constraints.

A probe request can use a SPEC-003 TRIGGER envelope with a reference to the probe description, or a RESIDUAL envelope requesting localization. The receiving plane validates the operation, snapshot, scope, authority and reserved budget. The response is an OUTPUT or EVIDENCE reference with lineage. No new payload kind is required. A proposal to change native state or organization uses the existing DELTA contract and remains subject to authorization and SPEC-004 validation.

A weak signal can justify a cheap read-only probe without justifying a costly intervention. Repeated requests must not create independent support from the same observation. Branch budgets are partitioned, retries are idempotent, and an unresolved investigation terminates explicitly when its resource allocation expires.

## 6. Bottom-up fixtures

### 6.1 Fourier: locating representation loss

Use the signal in [EX-001](../examples/EX-001-Fourier-Transform-as-an-Alternative-Computational-Plane.md): a 128-sample sum of bin-5 and bin-13 sinusoids with amplitudes 1 and 0.5. The complete complex spectrum reconstructs the source within numerical tolerance. Removing the second component produces an RMSE of approximately 0.353553.

Suppose a reconstruction discrepancy is detected. Candidate explanations include intentional filtering, lost phase, incorrect normalization and stale source revision. First inspect projection loss and source revision; then compare against a direct DFT oracle and reconstruct with complete complex coefficients. The probes have different discriminating roles. A declared filter loss does not falsify the transform algorithm. A mismatch against a valid oracle can contradict a scoped implementation-correctness claim.

Both computations use the same samples. They may provide useful implementation checks without adding independent measurements of the underlying signal.

### 6.2 Mountain-Echo: locating a missing candidate

In [EX-002](../examples/EX-002-Mountain-Echo-Search-as-a-Secondary-Organizational-Plane.md), Chain, Group and Differential Tree are alternative organizations over the same native objects. Consider a new hypothetical fault injection: a group membership is stale after an object changes its value.

Let the exhaustive oracle return {A,B,C} and the group-based search return {A,C}. Under an identical query, snapshot, comparator and exact-coverage claim, the missing set is {B}. Candidate explanations are stale membership, incorrect interval routing, native comparator failure and snapshot mismatch.

A direct read of B under the pinned snapshot can distinguish a comparator failure from an access problem; inspection of membership revision can distinguish stale membership from an incorrect route. If the query was intentionally approximate, the omission may be permitted, but the coverage declaration must remain accurate. An absent echo is not negative matching evidence.

### 6.3 CDS: locating a conditional credit discrepancy

[EX-003](../examples/EX-003-CDS-and-Cross-Plane-Credit-Risk-Revelation.md) uses synthetic five-year rating PD of 5%, market-implied PD of 13% and a hypothetical mapping to 9% physical PD. Under that illustrative mapping, the market-minus-rating residual is +4 percentage points. Without a justified mapping the physical-PD comparison is NOT_COMPARABLE.

Competing explanations include risk premium, liquidity, recovery assumptions, different reference obligations, rating lag and genuinely changing credit conditions. A quote-quality check, contract alignment, alternative recovery scenario and independently calibrated physical-risk model address different explanations. No single spread observation settles them all.

The simplified guarantee scenario in EX-003 relays the mapped PD to a contingent-loss calculation, changing the modeled loss from 3 to 5.4 abstract monetary units. That is a conditional computational result, not an observed loss or independent confirmation of credit deterioration. This fixture is not a financial recommendation or a validated market model.

### 6.4 MET: locating a method-discovery limitation

In [EX-004](../examples/EX-004-Method-Learning-across-Organizational-Planes.md), a domain-oriented index may fail to reveal a useful method whose solution path is structurally similar to the target problem. A path plane can expose candidates missed by domain retrieval. A prerequisite gate can then withhold a candidate whose monotonicity assumption is unsupported.

The distinction matters: missing retrieval, failed applicability and failed execution are three separate residual sources. The appropriate remedies may be a new index, a better descriptor or a different method. Creating a new organizational plane is not a universal remedy.

## 7. A small executable discrimination fixture

The following standard-library fixture models a deliberately simplified exact-search investigation. It is a test of the candidate-elimination logic, not an implementation of MPOI or an empirical model of fault frequencies. Hypotheses are mutually exclusive only within this fixture; real investigations must allow combinations and unknown causes.

```python
hypotheses = {
    'stale_membership': (True, False, True),
    'bad_routing':      (True, True, False),
    'bad_comparator':   (False, True, True),
    'snapshot_mismatch': (True, True, True),
}
# Probe outcomes: native match, membership current, route reaches B.
remaining = set(hypotheses)
trace = []
for probe, observed in [(0, True), (1, False)]:
    remaining = {h for h in remaining if hypotheses[h][probe] == observed}
    trace.append(len(remaining))
assert trace == [3, 1]
assert remaining == {'stale_membership'}
# Contradictory observations invalidate this closed hypothesis model.
assert not {h for h, p in hypotheses.items() if p == (False, False, False)}
print(trace, sorted(remaining))
```

Expected output: `[3, 1] ['stale_membership']`. The last assertion illustrates model inadequacy: if all candidates are eliminated, retain an ExplicitLeftover and expand the hypothesis space rather than choosing the least inconsistent explanation. The fixture assumes reliable probe outcomes; uncertain probes require a different update policy.

## 8. Evidence governance and failure modes

Cross-plane investigation can amplify errors when the architecture confuses agreement with independent corroboration. A derived result returning through several planes still retains its original evidence ancestry. Immutable evidence records form an acyclic lineage even if computational relay revisits a plane.

| Failure mode | Required research safeguard |
|---|---|
| Shared-source consensus | Track observation keys and dependence |
| Metric mismatch | Reject comparison or declare conditional mapping |
| Multiple testing | Declare search and rejection policy; validate on held-out evidence |
| Confirmation bias | Preserve opposing evidence and competing explanations |
| Circular reinforcement | Deduplicate support and bound relay |
| Stale snapshots | Pin revisions or explicitly formulate temporal comparison |
| Over-localization | Retain multi-cause and unknown-cause alternatives |
| Unauthorized correction | Separate proposal from validated publication |

Repeated adaptive probing can overfit the observed discrepancy. Statistical claims require suitable error control or independent confirmation; deterministic claims require a valid oracle and declared tolerance. A zero residual between two faulty implementations does not prove correctness.

The investigation policy should distinguish evidence of a model's behavior from evidence about the world. A simulation can reject an internal consistency claim under its premises without demonstrating that the simulated event occurred.

## 9. Learning investigation paths and evolving organizations

The [MET extension](EXT-002-MET-and-Organizational-Plane-Discovery.md) treats discovery paths as reusable learning objects. Investigation paths can supply such records: opportunity signature, candidate explanations, probe sequence, costs, failure signatures, validated scope and leftovers.

A recurring residual may justify a new plane specialized in dependency tracing, coverage auditing or method applicability. But first compare cheaper alternatives: fix a stale index, improve a comparator, repair a mapping, or use an existing diagnostic query. The [CDE extension](EXT-004-CDE-and-the-Evolution-of-Organizational-Planes.md) will develop the structural evolution implications. SPEC-004 remains authoritative for validation, publication, retirement and restoration.

The architecture may learn to anticipate recurring discrepancies by preparing low-cost probes or maintaining useful cross-plane relations. Such preparation is a hypothesis about future benefit, not a prediction guaranteed to be correct. Maintenance, false alarms and investigation costs must be charged to the lifecycle budget.

## 10. Proposed validation experiments

All experiments below are proposed, not completed benchmark results. Use pinned fixtures, declared ground truth where available, matched resource budgets, and held-out fault types. Compare against ordinary debugging, diagnostic queries, differential testing and active diagnosis rather than only a weak single-plane baseline.

| ID | Experiment | Baseline | Failure criterion |
|---|---|---|---|
| FL-01 | Semantic mismatch injection | Raw numerical difference | Incompatible outputs accepted as comparable |
| FL-02 | Fourier fault localization | Direct oracle and manual diagnostics | Intentional loss misclassified as implementation fault |
| FL-03 | MES membership fault | Exhaustive comparison and index audit | Wrong component localized or missing coverage concealed |
| FL-04 | Conditional credit scenario | Joined-table sensitivity analysis | Uncalibrated market PD treated as observed physical PD |
| FL-05 | Active probe selection | Fixed probe order | No improvement in localization work at matched correctness |
| FL-06 | Evidence feedback | Lineage-aware deduplication baseline | Repeated derived evidence inflates independent support |
| FL-07 | Unknown and combined causes | Multi-fault diagnostic baseline | Forced single diagnosis despite contradictory observations |
| FL-08 | Investigation-path transfer | Fresh investigation per task | Transfer reduces correctness or fails to reduce total cost |

Measure localization precision and recall, time or work to first correct localization, false rejection rate, unresolved coverage, communication, probe cost and lifecycle cost. Report inconclusive outcomes separately from failures and successes. A method that abstains on every case is not automatically superior merely because its false rejection rate is low.

## 11. Open residuals and relay invitation

The following questions are intentionally left open:

1. How should residuals be ranked when their units and decision consequences differ?
2. How can distributed planes maintain adequate dependence information without excessive communication?
3. How should a probe policy represent unknown causes and interacting faults?
4. When is a new observation worth more than a more detailed transformation of existing evidence?
5. How can adaptive investigation avoid statistical overfitting and confirmation bias?
6. When does a recurring investigation justify a persistent diagnostic plane?
7. Which investigation paths transfer across domains, and which rely on domain-specific semantics?
8. Can anticipatory probe preparation yield net benefit under workload drift?

Contributions may provide counterexamples, stronger baselines, executable adapters or alternative localization policies. Preserve negative results and the exact comparison conditions. Brain-inspired selective activation may motivate distributed probing, but this extension makes no claim that biological brains implement these records or rejection rules.

## 12. Conclusion

Multi-plane intelligence becomes more useful when organizational planes can reveal each other's limitations without erasing their own semantics. Residual localization, discriminating probes and bounded computational relay provide a candidate architecture for this process. The central research challenge is to learn investigation methods that improve correctness and computational efficiency without manufacturing certainty.

> Preserve the perspectives. Align the questions. Localize before correcting. Let evidence, not repetition, govern falsification.

### Reading and implementation path

- [RP-001 core paper](../RP-001-Beyond-Mountain-Echo-Search.md)
- [SPEC-001 — Organizational Plane Kernel](../specs/SPEC-001-Organizational-Plane-Kernel.md)
- [SPEC-003 — Cross-Plane Evidence, Residual and Relay](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md)
- [SPEC-004 — Plane Discovery and Constrained Evolution](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md)
- [EXT-001 — Brain-Inspired Computing](EXT-001-Multi-Plane-Intelligence-and-Brain-Inspired-Computing.md)
- [EXT-002 — MET and Organizational Plane Discovery](EXT-002-MET-and-Organizational-Plane-Discovery.md)
- [EXT-004 — CDE and the Evolution of Organizational Planes](EXT-004-CDE-and-the-Evolution-of-Organizational-Planes.md) (planned)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) (planned)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) (planned)

This extension is non-normative. It does not change the four core specifications or certify their implementation. CEVI and DGML-IFL are conceptual research connections; interoperability remains to be demonstrated.
