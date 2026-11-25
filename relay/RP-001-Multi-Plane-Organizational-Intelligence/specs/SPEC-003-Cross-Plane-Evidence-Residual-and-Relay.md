# SPEC-003 — Cross-Plane Evidence, Residual and Relay

**Project:** MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0 (proposed)  
**Status:** Specification-first research contract; implementation and conformance pending  
**License:** Apache-2.0, inherited from MES-SI

## 1. Purpose and scope

Independent organizational planes become a compositional intelligence architecture when their outputs can be interpreted, compared and used to initiate further computation without erasing their original semantics. This specification defines that boundary for K1 and K2 of [SPEC-001](SPEC-001-Organizational-Plane-Kernel.md). It builds on the native authority and projection interfaces of [SPEC-002](SPEC-002-Native-Object-and-Plane-Interfaces.md).

The primary targets are MPOI-SD-006 (Latent Information Revelation), SD-007 (Cross-Plane Residual) and SD-008 (Cross-Plane Computational Relay), with SD-004 (algorithmic decoupling) as an invariant. A plane need not expose its internal topology or use Mountain-Echo calling to participate. A Fourier adapter, an associative search adapter and a credit-risk adapter may exchange typed results while retaining different algorithms.

MUST, SHOULD and MAY denote proposed requirements, recommendations and options. The document does not certify a runtime, financial model or biological mechanism. SPEC-004 owns structural publication and retirement; this specification only supplies evidence and proposals to that process.

## 2. Architecture and separation of responsibilities

![Cross-plane evidence, residual and relay](../figures/Fig-003-Cross-Plane-Evidence-Residual-and-Relay.png)

*Figure 3 (planned). Independently computed outputs enter an alignment gate. Comparable outputs may produce a residual; unresolved outputs produce explicit leftovers. Typed relay may initiate another computation, subject to authority, provenance and resource constraints. Feedback is bounded and does not create independent evidence by repetition.*

```mermaid
flowchart TD
 A[Plane A output] --> G[Semantic alignment gate]
 B[Plane B output] --> G
 G -->|Comparable or conditions satisfied| R[Typed residual]
 G -->|Unresolved| L[Explicit leftover]
 R --> V[Evidence and hypothesis evaluation]
 L --> Q[Alignment or observation request]
 V --> P[Bounded relay policy]
 Q --> P
 P --> C[Target plane computation]
 C --> S[Versioned output and lineage]
 S -->|New authorized step| G
```

The gate is a logical responsibility, not a mandatory central service. It may be implemented at the receiving plane, by a shared adapter or by a distributed protocol. Native objects retain authority over native state; planes retain authority over their own derived state. A relay is not an authorization to mutate either.

## 3. Evidence semantics

### 3.1 Evidence classes

| Class | Meaning | Example |
|---|---|---|
| OBSERVED | Recorded observation from a declared source | Sampled signal or quoted market spread |
| DERIVED | Output computed from existing evidence | DFT coefficient or risk estimate |
| MODEL_ASSUMPTION | Explicit premise, not an observation | Recovery rate assumption |
| SIMULATED | Synthetic or counterfactual result | Stress-test cash flow |
| ASSESSMENT | Judgment under a declared policy | Credit rating or candidate relevance |

A source may be native or external. External does not imply independent. A transformed representation may improve computational accessibility without adding observations. A new market quote may add an observation but still share information and biases with existing assessments. A simulated result is evidence about the behavior of a model under its inputs, not evidence that the simulated event occurred.

### 3.2 Records and lineage

The following records extend the language-neutral Ref, Snapshot, MetricRef and PlaneOutput contracts of SPEC-001. Field names describe semantics rather than serialization.

```text
EvidenceRecord(evidence_ref, class, source_ref, observation_key,
               observed_at, ingested_at, valid_scope, value_ref,
               parent_evidence_refs, derivation_ref, assumptions,
               uncertainty, dependence_tags, snapshot_id, status)
EvidenceBundle(bundle_id, evidence_refs, aggregation_policy_ref,
               coverage, unresolved_dependencies, snapshot_id)
DependenceAssessment(assessment_id, evidence_refs, status,
                     basis, model_ref, uncertainty)
```

An observation key identifies the underlying observation, not its transport message. Its namespace and granularity MUST be declared. Repeated ingestion or relay of the same observation MUST NOT count as independent support. Derived evidence MUST retain parent references and derivation revision. The provenance graph MUST be acyclic at the immutable evidence-record level, even when computational planes form a cyclic network. A new iteration creates a new record referring to earlier records, never a self-parent.

Dependence status is SAME_OBSERVATION, KNOWN_DEPENDENT, INDEPENDENCE_JUSTIFIED or UNKNOWN. Disjoint lineage alone does not justify independence. UNKNOWN MUST NOT be treated as independence. Aggregation may use a justified dependence model, conservative bounds, or retain separate evidence channels; it MUST disclose the policy. No universal additive evidence score is required.

Missing, stale, conflicting, unavailable and not-applicable evidence remain distinguishable. Coverage MUST describe the eligible population and the observed subset, or explicitly state that the denominator is unknown. Silence is not negative evidence.

## 4. Semantic alignment and comparison gate

SPEC-002 alignment statuses EXACT, CONDITIONAL and UNRESOLVED describe mappings. This specification separately evaluates whether two actual outputs are comparable for a particular question. Exact schema mapping alone is insufficient.

```text
ComparisonRequest(comparison_id, left_output_id, right_output_id,
                  question_ref, target_metric_ref, target_scope,
                  alignment_policy_ref, difference_method_ref,
                  snapshot_policy_ref, budget)
ComparisonDecision(comparison_id, status, mapping_refs,
                   normalized_scope, normalized_metric_ref,
                   conditions, condition_results, loss_declaration,
                   dependence_assessment_ref, reasons, leftovers)
```

| Status | Meaning | Permitted action |
|---|---|---|
| COMPARABLE | Required semantic checks satisfied | Compute declared residual |
| CONDITIONALLY_COMPARABLE | Valid only under explicit assumptions or restricted scope | Compute conditional residual only if conditions are satisfied |
| NOT_COMPARABLE | Required mapping or condition cannot be established | Retain leftover; no numerical residual |

The gate MUST check object identity or justified population mapping; quantity kind, unit and direction; time horizon and observation cutoff; granularity and coverage; model conditioning; uncertainty semantics; and mapping fidelity. A comparison across snapshots is permitted for a declared temporal question, but the actual revisions and time difference MUST be recorded. Accidental mixing of revisions is not permitted.

For conditional comparisons, each condition MUST have an evaluation result (satisfied, failed or unresolved). An unresolved condition may support a separately labeled hypothetical scenario, not an observed residual. Mapping loss and excluded population MUST be retained. If a mapping changes the question, the new question requires an explicit identifier rather than silently substituting it.

## 5. Residual construction and localization

For aligned outputs, let A map the left output into the declared comparison domain, and D be the difference operator:

$$R_{ij}=D_{ij}(A_{i\rightarrow j}(Y_i),Y_j).$$

D may be a signed scalar difference, vector difference, set discrepancy, structural edit description or categorical disagreement. The operator MUST specify orientation and interpretation. A nonzero residual is not automatically an error; a zero residual is not proof of truth or equivalence beyond the declared scope.

```text
ResidualRecord(residual_id, comparison_id, left_output_id,
               right_output_id, difference_method_ref, value,
               uncertainty, scope, conditions, evidence_refs,
               localization_refs, interpretation, status)
LocalizationCandidate(candidate_id, residual_id, affected_refs,
                      hypothesis_ref, supporting_refs, opposing_refs,
                      proposed_probe, estimated_cost, status)
ExplicitLeftover(leftover_id, related_refs, reason, affected_scope,
                 missing_requirements, suggested_probe, status)
```

Residual uncertainty MUST include mapping and measurement uncertainty where applicable. For scalar X and Y with a justified joint distribution, Var(X-Y) = Var(X) + Var(Y) - 2 Cov(X,Y). Independence MUST NOT be silently assumed. If only valid bounds are available, X in [a,b] and Y in [c,d] imply X-Y in [a-d,b-c], subject to the stated conditioning. Bounds are not confidence intervals unless their coverage semantics are established.

Localization proposes where to investigate: source observation, projection, identity alignment, metric definition, model assumption, native state, dependency relation or plane algorithm. Multiple competing explanations SHOULD be retained until discriminating evidence is available. A discrepancy can originate in both planes or in their alignment rather than in either plane alone.

## 6. Falsification and weak evidence

A falsification request MUST identify a claim, its scope, expected observable behavior, assumptions and rejection criterion. A residual is a trigger for investigation, not by itself a falsification. An incompatible metric, uncalibrated model or shared source bias may explain apparent disagreement.

Suggested workflow: localize discrepancy; formulate competing explanations; choose a low-cost discriminating probe; evaluate supporting and opposing evidence; revise the claim or preserve the unresolved residual. This is a candidate interface to DGML-IFL and SP-READTI, not a claim of implemented interoperability.

```text
FalsificationAssessment(claim_ref, residual_refs, probe_refs,
                        rejection_rule_ref, conditions,
                        outcome, evidence_refs, leftovers)
```

Outcome is SUPPORTED_WITHIN_SCOPE, CONTRADICTED_WITHIN_SCOPE, INCONCLUSIVE or INVALID_COMPARISON. Support is not universal proof. A decision to reject a model requires the declared criterion and valid comparison conditions. Weak evidence may prioritize a probe without authorizing a state change.

## 7. Typed computational relay

A relay transfers a typed computational artifact and a requested operation, not an implicit instruction to accept its interpretation.

| Payload kind | Intended use |
|---|---|
| OUTPUT | Input to another declared computation |
| EVIDENCE | Observation or derivation reference |
| RESIDUAL | Discrepancy requiring interpretation or localization |
| TRIGGER | Request to activate a supported operation |
| CONSTRAINT | Proposed restriction, subject to target acceptance |
| METHOD | Candidate algorithm or method reference |
| DELTA | Proposed state or organization change |

```text
RelayEnvelope(relay_id, root_execution_id, parent_relay_id,
              source_plane_ref, target_plane_ref, operation_id,
              payload_kind, payload_ref, schema_ref, snapshot_id,
              alignment_refs, evidence_refs, authority_context,
              effect_class, idempotency_key, remaining_budget,
              hop_count, policy_version)
RelayReceipt(relay_id, status, target_execution_id, output_refs,
             proposed_delta_refs, resource_usage, stop_reason,
             leftovers)
```

The receiving plane MUST validate capability, schema, identity, snapshot compatibility, authority and available budget. It MAY reject or defer an otherwise valid request. READ_ONLY and PROPOSE_DELTA follow SPEC-002 effect semantics. AUTHORIZED_WRITE requires a separate explicit authority and commit mechanism; relay alone cannot grant it. Structural deltas remain proposals until SPEC-004 validation and publication.

A computational dependency is not automatically a real-world causal dependency. For example, passing a credit-risk estimate to an asset valuation model establishes a computational dependency. A claim that credit spreads cause a particular real-world financing outcome requires additional causal assumptions and evidence.

## 8. Bounded feedback and execution semantics

K1 minimum profile uses synchronous execution and a finite relay budget. A distributed or asynchronous implementation MAY be added without changing the evidence semantics. Every root execution MUST have finite limits on relay steps and resource consumption. Fan-out MUST reserve or partition a shared budget; copying the full remaining budget to every branch is invalid. A hop limit alone is insufficient to bound wide fan-out.

Retries with the same idempotency key MUST NOT repeat a committed effect or inflate evidence. Implementations MUST declare the key scope and persistence window. A conflicting payload under the same key MUST be rejected. In an asynchronous extension, cancellation MUST fence later effects; late observations may be archived but MUST NOT silently mutate a finalized result.

Feedback may revisit a plane if it represents a new authorized computation with a distinct input or iteration. A repeated state fingerprint SHOULD trigger a cycle check. Convergence, when claimed, requires a declared criterion; otherwise termination by budget is a partial result, not convergence. Completion states distinguish COMPLETED, PARTIAL, BUDGET_EXHAUSTED, CANCELLED, FAILED and REJECTED. A completed relay does not imply that its hypothesis is true or that all relevant evidence was examined.

## 9. Logical interfaces and reference procedure

```text
emit_evidence(output, provenance) -> EvidenceRef | Error  # SPEC-001
assess_dependence(evidence_refs, policy_ref) -> DependenceAssessment
compare_plane_outputs(request) -> ComparisonDecision
construct_residual(decision, difference_method_ref) -> ResidualRecord | Error
localize_residual(residual_ref, probe_policy, budget) -> LocalizationCandidates
relay_delta(envelope) -> RelayReceipt
```

`relay_delta` retains the reserved interface name from SPEC-001; its envelope supports all typed payload kinds in section 7, not only DELTA. A runtime MAY expose a more general alias, provided semantics are identical. The following pseudocode is illustrative, not executable implementation.

```text
compare_and_relay(left, right, request, policy, budget):
    reserve comparison cost from budget
    decision = compare_plane_outputs(request)
    if decision.status == NOT_COMPARABLE:
        return explicit_leftover(decision)
    if any required condition is not satisfied:
        return explicit_leftover(decision)
    residual = construct_residual(decision, request.difference_method_ref)
    candidates = localize_residual(residual, policy.probe_policy, budget)
    for candidate in policy.select(candidates):
        if not budget.can_reserve(candidate.cost): break
        envelope = policy.build_read_only_or_proposal_relay(candidate)
        reserve bounded target allocation
        receipt = relay_delta(envelope)
        reconcile actual usage and retain lineage
    return residual, receipts, remaining_leftovers
```

## 10. Bottom-up reference fixtures

### 10.1 Fourier: accessibility without independent evidence

For x = [1,0,-1,0], the unnormalized four-point DFT is X = [0,2,0,2]. The inverse with factor 1/4 reconstructs x. A transform adapter may relay coefficients to a frequency filter and return a reconstructed signal to the native signal analysis plane. Under the exact fixture, reconstruction residual is zero. The coefficients are derived from the same four samples and MUST NOT count as four additional independent observations. A lossy filter requires a loss declaration and may produce a nonzero reconstruction residual without indicating an implementation fault.

### 10.2 MES-SI: repeated echo versus new observation

Two horizontal routes deliver the same ear-shape observation for object A. A third route delivers a distinct tail-shape observation. The collector retains two observation keys, not three. If the two features are correlated, the dependence policy must account for that relationship or keep separate channels. A missing tail response remains unknown. A residual between candidate predictions and a new native observation may trigger another localization call without changing the native comparator.

### 10.3 CDS: external evidence and conditional comparison

All values below are synthetic and are not estimates for any real company. Suppose a rating model supplies a five-year default probability of 5%, and a market adapter supplies a five-year model-implied default probability of 13%. The latter may be risk-neutral rather than physical. Without a justified mapping, the comparison is NOT_COMPARABLE for a physical-default-probability question. Under an explicitly declared illustrative calibration that maps the market estimate to 9% physical probability, the conditional residual (market minus rating) is +4 percentage points. If mapped market bounds are [7%,11%] and rating bounds [4%,6%], conservative residual bounds are [1,7] percentage points, assuming both bounds apply under the same scenario. These numbers do not establish actual calibration quality.

The residual can trigger a review of guarantee exposure, then a scenario valuation. For a synthetic contingent exposure of 100 units and fixed loss fraction 0.6, changing the scenario probability from 0.05 to 0.09 changes the simplified expected loss from 3 to 5.4 units. This is a model output, not an observed loss, and must not be fed back as independent market evidence. Actual CDS pricing requires term structure, recovery, liquidity and risk-premium considerations. The motivating Groundbrkr article, [Mark to Swap: How the Market is Mispricing the AI Boom](https://www.groundbrkr.com/p/mark-to-swap-how-the-market-is-mispricing), is an inspiration, not a validated dataset for this fixture.

### 10.4 Feedback counterexample

Plane A emits one observation; B derives a score; C converts it to a trigger that returns to A. If each pass adds one unit of support, confidence grows without new observations. A conforming implementation preserves lineage, prevents duplicate independent support and stops within the root budget. A new genuinely observed measurement may change evidence, but only with its own provenance and dependence assessment.

## 11. Brain-inspired constraints and implementation neutrality

Multiple functional associations in a brain motivate selective activation, local processing, limited movement and asynchronous response. They do not establish that brains implement explicit evidence records, numerical residuals or these organizational planes. DBM is used here as a design prompt: ask whether evidence can be compared near its source, whether only a compact result needs to travel, and whether independent computations can proceed without a central merge. Measure communication, latency, memory and accuracy against centralized and sharded baselines. Logical locality does not guarantee physical locality or speedup.

## 12. Proposed conformance checks

All checks are proposed acceptance criteria, not executed test results. Fixtures should retain inputs, expected outputs, revisions, actual resource usage and failure traces.

| ID | Check | Acceptance condition |
|---|---|---|
| CR01 | Evidence identity | Duplicate observation routes do not increase independent support |
| CR02 | Derived lineage | Transform output retains original sample references |
| CR03 | External evidence | External source is not automatically marked independent |
| CR04 | Unknown dependence | No silent independent aggregation |
| CR05 | Provenance cycle | Self-parent or cyclic immutable lineage rejected |
| CR06 | Missing evidence | Missing and negative evidence distinguished |
| CR07 | Coverage | Unknown denominator not reported as complete |
| CR08 | Identity alignment | Unmapped entities block comparison |
| CR09 | Unit conversion | Valid conversion preserves quantity semantics |
| CR10 | Horizon mismatch | Incompatible horizons block comparison |
| CR11 | Snapshot policy | Accidental revision mixing rejected |
| CR12 | Conditional mapping | Unsatisfied condition blocks observed residual |
| CR13 | Loss declaration | Lossy mapping retains exclusions and fidelity |
| CR14 | Metric mismatch | Physical and risk-neutral probabilities not silently equated |
| CR15 | Residual orientation | Signed difference follows declared direction |
| CR16 | Uncertainty | Bounds propagated without unjustified independence |
| CR17 | Structured difference | Categorical or set residual needs no scalar coercion |
| CR18 | Zero residual | No universal equivalence assertion |
| CR19 | Falsification | Rejection requires valid criterion and scope |
| CR20 | Localization | Multiple plausible explanations remain available |
| CR21 | Capability | Unsupported relay rejected explicitly |
| CR22 | Authority | Relay cannot authorize native write |
| CR23 | Proposal separation | Structural proposal does not publish a plane |
| CR24 | Idempotency | Retry cannot repeat effect or evidence support |
| CR25 | Fan-out budget | Shared resource budget cannot be duplicated |
| CR26 | Feedback | Cyclic relay terminates within root budget |
| CR27 | Partial completion | Budget exhaustion not reported as convergence |
| CR28 | Causal boundary | Computational relay not labeled causal proof |
| CR29 | Heterogeneous adapters | Fourier and MES adapters exchange typed artifacts without common internal algorithm |
| CR30 | Replay | Recorded revisions and policies permit fixture reconstruction within declared tolerance |

## 13. Open residuals and relay interfaces

Open engineering questions include learned alignment calibration, scalable lineage compression without loss of dependence information, credit assignment in feedback networks, distributed budget accounting, robust comparison of partially overlapping populations, and whether cross-plane localization improves detection at equal false-positive rates. Compare against ordinary typed data pipelines, materialized views, event-driven workflows and existing provenance systems. The proposed architecture must earn its additional complexity through measured task utility and lifecycle cost.

- [SPEC-001 — Organizational Plane Kernel](SPEC-001-Organizational-Plane-Kernel.md): records, capabilities and K0–K2 profiles.
- [SPEC-002 — Native Object and Plane Interfaces](SPEC-002-Native-Object-and-Plane-Interfaces.md): identity, alignment, authority and response collection.
- [SPEC-004 — Plane Discovery and Constrained Evolution](SPEC-004-Plane-Discovery-and-Constrained-Evolution.md): consumes residuals and proposals; owns validation and publication.
- [EX-003 — CDS and Cross-Plane Credit Risk Revelation](../examples/EX-003-CDS-and-Cross-Plane-Credit-Risk-Revelation.md): planned synthetic case.
- [EXT-003 — Cross-Plane Falsification and Residual Localization](../extensions/EXT-003-Cross-Plane-Falsification-and-Residual-Localization.md): planned research relay.
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md): planned comparative experiments.

Companion documents and Figure 3 not yet generated are forward references. No runtime, empirical financial validation, biological validation or systematic novelty review is claimed.

**Preserve the evidence. Align before comparing. Relay computation without manufacturing certainty.**
