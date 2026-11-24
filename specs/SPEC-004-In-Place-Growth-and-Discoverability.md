# SPEC-004 — In-Place Growth and Discoverability

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed specification; implementation and conformance tests pending

## 1. Purpose

Imagine a library in which a newly acquired book can join relevant neighborhoods without rebuilding the entire catalogue. Imagine further that a book can learn which questions it is useful for, which other books it should be discovered with, and when it should remain silent. The book does not need consciousness: its associated computational structure needs only a bounded, validated ability to respond and adapt.

This specification defines that ability for Mountain-Echo Search. It extends [SPEC-001](SPEC-001-Minimal-Mountain-Echo-Kernel.md), [SPEC-002](SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) and [SPEC-003](SPEC-003-Variable-Granularity-Localization.md). It operationalizes the ideas in [MES-004](../papers/MES-004-When-Passive-Pieces-Come-Alive.md) and [MES-005](../papers/MES-005-Growing-Search-Intelligence.md).

The objective is useful growth under constraints, not maximum connectivity, activation or structural complexity.

## 2. Scope and normative language

MUST indicates a conformance requirement for a declared capability; SHOULD indicates a recommended default; MAY indicates an optional capability. K0 remains valid without adaptive growth. An implementation MUST declare its supported growth and discovery capabilities and explicitly reject unsupported requests.

This specification separates three persistent domains:

- **Knowledge (K):** IRs, perspective nodes, values and provenance.
- **Search structure (S):** associations, entrances, groups, differential regions and discovery descriptors.
- **Search method (M):** alignment, routing, response, scoring and stopping policies.

A change in one domain MAY motivate a change in another. It MUST NOT silently change the meaning of another domain. Query-local activation and evidence are not persistent knowledge.

### 2.1 Brain-inspired design exercise

The DBM perspective encourages us to ask how knowledge could accumulate and become discoverable without repeatedly moving all remembered information to a central processor. Suppose local adaptation is cheap, long-distance communication is costly, and future tasks are uncertain. Can a knowledge neighborhood improve its own discovery interfaces while preserving the integrity of the larger network?

This motivates local updates, selective activation, bounded signaling and preparation for future computation. It does not establish that biological brains use explicit IRs, transactions or discovery descriptors. These are engineering abstractions. Logical in-place operation and physical memory locality MUST be reported separately. Centralized reference implementations are permitted.

## 3. Logical architecture

![Knowledge, search structure and method co-evolution](../figures/Fig-007-Triple-Co-Evolution.png)

``` text
Experience / query / feedback
            |
     Local IR and echoes
            |
    Residual + provenance
            |
      Growth proposer
       /     |     \
      K      S      M
       \     |     /
    Candidate delta bundle
            |
  Sandbox validation + budget check
            |
   Commit / reject / defer
            |
     New consistent snapshot
            |
       Future discovery
```

The Brain Servo BU is a logical acquisition and maintenance responsibility. Proposers, validators and committers MAY be colocated or distributed. They MUST remain distinguishable in the audit trail. A local proposal is not an authorization to publish a global change.

## 4. Computational participation capabilities

![When passive pieces come alive](../figures/Fig-006-When-Passive-Pieces-Come-Alive.png)

| Conceptual level | Capability                            | Example                                             |
|------------------|---------------------------------------|-----------------------------------------------------|
| L0 Passive       | Stored knowledge                      | An IR awaits explicit access                        |
| L1 Addressable   | Discoverable entrance                 | A perspective association points to an IR           |
| L2 Responsive    | Bounded local response                | A node compares a call and emits an echo            |
| L3 Adaptive      | Validated discovery adaptation        | A descriptor learns useful applicability conditions |
| L4 Proactive     | Authorized unsolicited proposal       | A method offers itself to a subscribed task         |
| L5 Anticipatory  | Preparation for plausible future work | A neighborhood prepares a reusable entrance         |

These are conceptual participation levels from MES-004, not the localization profiles L0–L2 in SPEC-003. They are not a biological evolutionary scale or a consciousness scale. Capabilities MAY coexist without requiring every object to progress through every level.

Proactivity means computational initiative within a declared subscription, event scope and budget. It does not mean unrestricted broadcasting or authority to execute a proposed method.

## 5. Extended logical data contracts

All required records and semantics from SPEC-001–003 remain applicable. Fields below describe logical contracts, not a prescribed serialization.

| Record                | Required fields                                                                                                                 | Purpose                                        |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| DiscoveryDescriptor   | descriptor_id, owner_ref, revision, applicability_policy_version, trigger_refs, provenance, response_cost_estimate              | Describe how an IR may be discovered           |
| DiscoverySubscription | subscription_id, consumer_ref, context_scope, allowed_signal_kinds, budget_ref, expiry, policy_version                          | Authorize proactive signaling                  |
| DiscoverySignal       | signal_id, descriptor_ref, subscription_id, context_ref, snapshot_id, rationale, provenance, expiry                             | Offer a candidate for consideration            |
| Feedback              | feedback_id, query_id, result_ref, source, outcome_kind, confidence, provenance                                                 | Record observed or asserted outcomes           |
| GrowthDelta           | delta_id, base_snapshot_id, domain, operations, affected_refs, preconditions, residual_refs, provenance, inverse_or_restore_ref | Propose a bounded persistent change            |
| DeltaBundle           | bundle_id, delta_refs, dependency_edges, expected_revisions, budget_ref                                                         | Group dependent changes for atomic publication |
| ValidationReport      | report_id, bundle_id, evaluation_version, dataset_refs, invariant_results, metric_results, limitations, verdict                 | Record evidence for acceptance                 |
| GrowthDecision        | bundle_id, report_ref, decision, reason, authority_ref, resulting_snapshot_id (if committed)                                    | Audit publication or rejection                 |
| GrowthBudget          | budget_id, work_limit, storage_limit, communication_limit, proposal_limit, expiry                                               | Bound maintenance and adaptation               |

Owner references MUST resolve to authorized, versioned objects. A descriptor MAY refer to a group or method IR, but MUST identify its scope and owner. Cost estimates and confidence values MUST be labeled as estimates, not guarantees or calibrated probabilities unless separately validated.

Feedback MUST distinguish verified outcome, user assertion, inferred outcome and missing outcome. A successful retrieval does not by itself prove that the retrieved method is correct or that the underlying knowledge is true.

A signal is a candidate offer, not an Echo. It MUST NOT be inserted into an Accumulator as evaluated evidence. If accepted for evaluation, the consumer creates a normal authorized Query or Call and obtains evidence under the existing comparison contract.

## 6. Interfaces

``` text
observe_feedback(result, outcome, provenance) -> feedback
propose_growth(residual, feedback) -> candidate_delta
compose_bundle(deltas, base_snapshot, budget) -> bundle | error
validate_bundle(bundle, evaluation_policy) -> validation_report
commit_bundle(bundle, report, expected_revisions) -> snapshot | conflict | rejected
restore(commit_ref, current_snapshot, authority) -> snapshot | conflict
update_descriptor(owner_ref, feedback, policy) -> candidate_delta
subscribe(consumer, scope, budget, expiry) -> subscription | denied
offer(descriptor, event, subscription, snapshot) -> signal | suppressed
accept_signal(signal, consumer_context) -> authorized_query | declined
expire_or_revoke(subscription_or_descriptor) -> outcome
```

These interfaces MAY be fused. Persistent descriptor updates MUST follow the same validation and publication rules as other structural changes. The proposer MUST NOT bypass authorization, evidence evaluation or resource accounting.

## 7. In-place growth semantics

### 7.1 Operations

| Operation                | Domain | Example                                        |
|--------------------------|--------|------------------------------------------------|
| INSERT / REVISE / RETIRE | K      | Add a remembered animal or correct a value     |
| LINK / UNLINK            | S      | Add or remove a perspective association        |
| JOIN / LEAVE             | S      | Change membership in a shared trigger group    |
| SPLIT / MERGE            | S      | Refine or consolidate a value neighborhood     |
| SHORTCUT / REWIRE        | S      | Improve routing between useful regions         |
| ADAPT_DESCRIPTOR         | S      | Refine conditions for discovery                |
| ADAPT_POLICY             | M      | Change alignment, calling or response strategy |
| PREPARE / EXPIRE         | S or M | Create or retire speculative preparation       |

Each operation MUST declare affected references, preconditions and expected revisions. Implementations SHOULD update affected neighborhoods rather than rebuild unrelated structures. A full rebuild MAY be necessary for schema changes, global invariants or recovery; its cost MUST be counted.

New IRs and required associations MUST become visible together, consistent with SPEC-001. Group membership and localization coverage MUST remain valid under SPEC-002 and SPEC-003. A retired object MUST NOT remain reachable as an active member in a new snapshot. Historical snapshots MAY retain it according to retention policy.

### 7.2 Evidence and knowledge integrity

A frequently co-activated pair is a candidate association, not proof of semantic equivalence. A routing shortcut does not establish factual knowledge. A failed search is a Residual, not automatically negative evidence. A corrected factual value requires its own provenance and validation.

Changing a comparator, alignment or scoring policy MUST invalidate incompatible bound certificates and cached evidence. Scores from incompatible policy versions MUST NOT be silently combined. Existing queries retain their pinned semantics or are explicitly restarted under a new evaluation context.

### 7.3 Snapshot isolation and conflicts

A bundle MUST publish atomically across its dependent K, S and M changes, or provide an equivalent consistent visibility guarantee. The implementation MUST check expected revisions at publication, not merely during proposal creation. A stale proposal MUST be rejected or rebased and revalidated.

An in-flight query MUST NOT silently observe new membership, descriptor or policy revisions. A simple implementation can use immutable snapshots and a single transactional writer. Distributed implementations MAY use other consistency mechanisms if they document equivalent guarantees.

### 7.4 Reversibility and retirement

Every committed adaptive delta MUST have a tested inverse, a recoverable prior version or a documented compensating operation. Restoration creates a new auditable revision; it MUST NOT overwrite unrelated intervening changes. If dependencies prevent safe restoration, the system MUST report a conflict and preserve the recovery evidence.

Retirement and forgetting policies SHOULD distinguish temporary inactivity, removal from routing and deletion of underlying knowledge. Repeated non-use alone is not proof that rare knowledge has no value. Retention, privacy and deletion requirements take precedence over optional historical recovery.

## 8. Bidirectional discovery

Conventional calling starts with a query and finds candidate knowledge. The reverse direction begins with an authorized event or subscription and lets a knowledge-associated descriptor propose itself as relevant.

``` text
Caller -> localization -> knowledge -> evaluated echo
Consumer subscription <- bounded offer <- knowledge descriptor
```

Both directions MAY share routing structures. They MUST preserve the distinction between candidate generation and evidence evaluation.

A proactive offer MUST match an active subscription, respect its scope, expiry and budget, and include a reason for relevance. Consumers MUST be able to decline, suppress or revoke offers. Duplicate offers SHOULD be consolidated using a stable descriptor/context identity. Rate limits, cooldowns and priority policies SHOULD prevent a frequently used object from monopolizing attention.

An offer MUST NOT recursively trigger unlimited offers. Any delegated activation inherits an authorized budget and termination rule. A signal arriving after cancellation or expiry MUST NOT reopen a finalized query.

A descriptor learns when to be found, not merely how to maximize its exposure. Evaluation SHOULD include useful discovery, missed opportunities, false offers, diversity and total attention cost. Silence is a valid outcome and MUST NOT be interpreted automatically as opposition.

## 9. Collective discoverability

Objects MAY propose shared entrances when joint activation repeatedly provides useful coverage or complementary evidence. Groups can be overlapping, dynamic and hierarchical as specified in SPEC-002.

A group proposal SHOULD identify the expected benefit, membership rule, maintenance cost and risks of correlated or redundant responses. Membership is a routing decision, not proof of a match. Shared triggers MUST NOT multiply evidence weight merely because an object belongs to several groups.

Group adaptation MUST preserve authorized reachability or explicitly downgrade coverage guarantees. A group optimized for frequent queries SHOULD be evaluated on rare and shifted query distributions as well. A useful group can be retired when its maintenance and activation costs exceed its demonstrated value, subject to retention and coverage constraints.

## 10. Anticipatory structural growth

Preparation for future computation MAY include a new entrance, cached alignment plan, candidate group, reusable method descriptor or precomputed local summary. Each speculative preparation MUST declare a motivating observation, expected use, resource ceiling, expiry or review condition, and invalidation dependencies.

Preparation MUST NOT be treated as verified future knowledge. A prepared method MUST still satisfy the actual task's applicability and validation requirements. Cached summaries MUST be invalidated when their source revisions or semantic policies change.

A preparation policy SHOULD compare expected future savings with construction, storage, maintenance and opportunity costs. A bounded trial with expiry is preferable to indefinite accumulation of speculative structures. The future is an evaluation target, not a source of evidence that has already occurred.

## 11. Residual-driven growth loop

``` python
# Illustrative pseudocode; not an executable reference implementation.
def growth_cycle(residual, feedback, snapshot, budget):
    proposals = propose(residual, feedback, snapshot, budget)
    for bundle in bounded_candidates(proposals, budget):
        if not budget.can_reserve(bundle):
            return defer(residual, reason="budget")
        reservation = budget.reserve(bundle)
        try:
            trial = apply_in_sandbox(snapshot, bundle, reservation)
            report = validate(trial, snapshot, bundle, reservation)
            if not report.invariants_pass or not report.acceptance_pass:
                record_rejection(bundle, report)
                continue
            outcome = commit_bundle(bundle, report, bundle.expected_revisions)
            if outcome.committed:
                return outcome
            record_conflict(bundle, outcome)
        finally:
            budget.settle(reservation)  # charge actual work, including failures
    return defer(residual, reason="no_validated_delta")
```

The candidate generator and validator MUST terminate within declared limits. Repeated failed proposals MUST NOT be retried indefinitely without new evidence or an explicitly bounded retry policy. Rejection, deferral and conflict remain visible Residuals.

A CDE plugin MAY explore reversible structural alternatives. A MET plugin MAY learn better alignment, routing or discovery policies. Neither is required. A Scoring Tree MAY support multi-criteria validation, but hard integrity constraints MUST NOT be traded away for a higher aggregate score.

## 12. Validation and acceptance

Validation MUST check referential integrity, authorization, snapshot consistency, evidence semantics, coverage claims and budget compliance before performance-based acceptance. A structural improvement SHOULD be evaluated against the unchanged baseline using matched query semantics and comparable resources.

For adaptive policies, use separate development and evaluation workloads where feasible. Prevent feedback leakage, repeated tuning on the final evaluation set and unreported distribution shifts. Small or biased samples MUST be identified as limitations. A proposal without sufficient evidence MAY be deferred or run in an explicitly isolated trial, not silently promoted as validated.

A candidate acceptance policy can require recall above a declared floor, no invariant failures, bounded false offers, and a positive measured net benefit. For a fixed evaluation horizon H and a declared cost unit:

``` text
NetBenefit(H) = baseline_total_cost(H) - adapted_total_cost(H)
```

Both totals include search, update, validation, communication and maintenance work over H. Storage and latency SHOULD be reported separately unless a justified conversion is declared. Accuracy and safety remain separate constraints. Estimated future benefit MUST be labeled as estimated; observed benefit requires actual evaluation.

Monitor deployed changes for regressions. A failed monitoring condition SHOULD trigger suppression, rollback review or a new Residual, not automatic unbounded adaptation.

## 13. Reference growth profiles

| Profile | Minimum capability                                                                                      |
|---------|---------------------------------------------------------------------------------------------------------|
| GR0     | Transactional incremental IR insertion and association maintenance; explicit provenance and recovery    |
| GR1     | GR0 plus residual-driven descriptor and group adaptation, sandbox validation and reversible publication |
| GR2     | GR1 plus bounded proactive subscriptions and anticipatory preparation with expiry and monitoring        |

These proposed engineering profiles are independent of the conceptual L0–L5 participation levels and the G0–G2 calling profiles. GR1 and GR2 require the relevant group or localization capabilities only when those features are used. A simple K0 system can implement GR0 without learned policies or distributed execution.

## 14. Worked example: a method that learns to be found

A method library contains a route-insertion heuristic. Its descriptor initially responds to a broad scheduling perspective. A query asks for a low-cost adjustment to a route with a newly arriving task. The method is retrieved and evaluated, but repeated feedback shows that it is useful only when the existing route has sufficient slack.

The system records a discovery Residual: the current entrance is too broad. A proposer creates an ADAPT_DESCRIPTOR delta to add a slack-related applicability condition, and optionally a JOIN delta to connect the method to a dynamic-route-adjustment group. No factual claim about optimality is added to the method IR.

A sandbox compares the old and proposed structures on feasible, infeasible and uncertain tasks. For illustration only, suppose both preserve the required recall floor and the proposal reduces irrelevant activations. The validator also checks that missing slack information remains unknown rather than becoming a false exclusion. If the declared acceptance conditions pass, the bundle can be committed. Otherwise it is rejected or deferred.

Later, a task planner with an authorized subscription receives a bounded offer from the descriptor when a route-change event occurs. The planner evaluates applicability through a normal call before deciding whether to use the method. The method has learned to be found, not acquired authority to execute itself.

This example is a proposed experiment, not a reported result. See [EX-004](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md).

## 15. Resource accounting and baseline comparison

Measure query work, critical-path latency, update work, validation work, storage, communication, offer volume and recovery cost. Include rejected proposals and expired preparation. Report both logical locality (affected records) and physical locality (bytes moved, remote accesses or equivalent measurements). A local logical update can still incur expensive distributed coordination.

Compare against an optimized incremental inverted index, a static MES implementation and, where applicable, an adaptive indexing baseline. Hold IRs, evidence semantics, quality targets and workloads constant. Report insertion throughput, update amplification, recall/top-k quality, false-offer rate, P50/P95/P99 latency and maintenance overhead. Ablate descriptor adaptation, grouping, method adaptation and anticipation separately before evaluating their combination.

No speedup, biological equivalence or superiority is implied by this specification.

## 16. Conformance checklist

The following proposed tests are required for the applicable declared capability. Unsupported optional capabilities MUST be marked not applicable with justification, not passed. Tests have not yet been executed.

| ID   | Test                                | Expected outcome                                           |
|------|-------------------------------------|------------------------------------------------------------|
| GD01 | Insert IR with required links       | Atomic visibility                                          |
| GD02 | Insert with invalid perspective     | Reject without partial publication                         |
| GD03 | Revise while query is active        | Query retains pinned semantics                             |
| GD04 | Commit stale proposal               | Conflict or revalidated rebase                             |
| GD05 | Fail one dependent bundle operation | No partial bundle visible                                  |
| GD06 | Retire member                       | No active dangling reference in new snapshot               |
| GD07 | Propose link from co-activation     | No automatic factual assertion                             |
| GD08 | Receive missing feedback            | Preserve unknown outcome                                   |
| GD09 | Change comparator version           | Incompatible bounds and caches invalidated                 |
| GD10 | Reject validation                   | Persistent state unchanged                                 |
| GD11 | Restore accepted delta              | Auditable new revision                                     |
| GD12 | Restore across conflicting edit     | Conflict, no unrelated overwrite                           |
| GD13 | Offer outside subscription scope    | Suppressed or denied                                       |
| GD14 | Offer after expiry or revocation    | Not accepted                                               |
| GD15 | Duplicate offer                     | Bounded consolidated attention cost                        |
| GD16 | Accept proactive signal             | Normal query authorization and comparison; no direct score |
| GD17 | Overlapping adaptive groups         | No duplicated evidence weight                              |
| GD18 | Exhaust growth budget               | Termination and explicit Residual                          |
| GD19 | Expire speculative preparation      | Retire or review; account for sunk cost                    |
| GD20 | Change preparation dependency       | Invalidate incompatible prepared artifact                  |
| GD21 | Fail integrity but improve speed    | Reject                                                     |
| GD22 | Repeated failed growth proposals    | Bounded retries and visible deferral                       |
| GD23 | Regress on rare evaluation cases    | Apply declared quality gate or defer                       |
| GD24 | Measure locality and cost           | Report logical and physical measures separately            |

Conformance precedes runtime optimization. Passing these tests would establish only the specified engineering behavior, not the broader research hypotheses.

## 17. Optional SI relay interfaces and explicit leftovers

MET can learn discovery and alignment methods; CDE can explore structural deltas; SP-READTI can inform bounded attention and active waiting; WE-SIO and OCSRE can provide object-native execution; SIF can host the localization capability. These are optional research interfaces rather than required dependencies.

Open Residuals include perspective discovery without predefined IDs, distributed conflict resolution at scale, robust causal attribution of growth benefits, feedback bias, rare-knowledge retention, collective grouping under shifting workloads, learned applicability calibration and the long-term economics of speculative preparation. Biological mechanisms for local plasticity, shared triggering and memory reactivation require independent evidence. The engineering model does not settle those questions.

## 18. Collective Learning invitation

A contributor need not implement the entire system. A small experiment comparing transactional local insertion with a conventional incremental index, a test of false offers under adaptive descriptors, or a counterexample to an unsafe group update is a useful Relay. Publish the workload, policy versions, resource limits, outcomes and unresolved Residuals, including negative results.

**Let knowledge learn when to be found, when to respond, and when to remain silent. Let validated local improvements prepare the system for future computation.**

## 19. Related project documents

- [MES-004 — When Passive Pieces Come Alive](../papers/MES-004-When-Passive-Pieces-Come-Alive.md)
- [MES-005 — Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
- [SPEC-001 — Minimal Mountain-Echo Kernel](SPEC-001-Minimal-Mountain-Echo-Kernel.md)
- [SPEC-002 — Calling-Echo and Grouping Interfaces](SPEC-002-Calling-Echo-and-Grouping-Interfaces.md)
- [SPEC-003 — Variable-Granularity Localization](SPEC-003-Variable-Granularity-Localization.md)
- [EXT-003 — From Individual to Collective Discoverability](../extensions/EXT-003-From-Individual-to-Collective-Discoverability.md)
- [EXT-004 — Search Structures That Prepare for the Future](../extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)
- [Relay Invitation](../RELAY-INVITATION.md)
