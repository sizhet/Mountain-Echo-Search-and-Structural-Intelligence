# SPEC-003 — Variable-Granularity Localization

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed specification; implementation and conformance tests pending

## 1. Purpose

A caller looking for an animal need not determine its exact ear shape before asking which remembered animals have approximately that kind of ear. A broad call may already activate enough useful knowledge. If the resulting echoes are ambiguous, a more precise call can follow.

This specification defines the localization layer between a query observation and a Mountain-Echo call. It introduces variable-granularity addressing, per-perspective differential structures, optional learned alignment and controlled refinement. It extends [SPEC-001](SPEC-001-Minimal-Mountain-Echo-Kernel.md) and [SPEC-002](SPEC-002-Calling-Echo-and-Grouping-Interfaces.md), preserving their evidence, budget, snapshot and completion contracts.

**Local alignment need not be completed before global recognition.** Conversely, a locally excellent match does not prove global recognition.

## 2. Scope and principles

MUST denotes a conformance requirement, SHOULD a recommended default, and MAY an optional capability. The extensions in this document are optional for K0. Implementations MUST declare supported capabilities and reject unsupported guarantees explicitly.

Localization selects where to call; comparison determines what evidence a responding node supplies; accumulation and decision determine what the evidence means for the candidate. These responsibilities MAY share an implementation but MUST remain semantically distinguishable.

### 2.1 Brain-inspired design exercise

The DBM perspective invites a useful departure from conventional programming: suppose moving accumulated knowledge is expensive, global synchronization is undesirable, and recognition must often proceed before all sensory details are available. Could a locally stored association respond at a useful level of precision, with additional work requested only when necessary?

This motivates selective activation, in-place alignment, coarse-to-fine refinement and asynchronous competition. It does not establish that the biological brain uses differential trees, explicit perspective IDs or any particular distance function. Logical locality and physical locality MUST be measured separately. A centralized prototype is acceptable for conformance testing.

### 2.2 Implementation neutrality

A localization plugin MAY use a direct association, bucket, differential tree, overlapping graph, learned routing function or hybrid. A tree is a useful first extension, not a mandatory architecture. Granularity is a property of the addressed scope and its semantics, not necessarily its depth in a tree.

## 3. Three localization problems

| Problem | Example | Required distinction |
|---|---|---|
| Perspective identity | Is this observation about ear shape or head shape? | Semantic identity and schema alignment |
| Value localization | Which ear shapes are sufficiently similar to pointed ears? | Neighborhood selection under a declared comparison policy |
| Structural localization | Which ear belongs to which part of the animal? | Relation, sequence or composite context |

K0 assumes explicit perspective IDs. The optional layer in this specification MAY refine value localization without solving perspective discovery. A learned mapping between perspectives MUST expose its uncertainty and provenance; it MUST NOT silently equate incompatible schemas.

An unresolved perspective address is a Residual, not evidence against a candidate. Repeated parts and sequence alignment require an explicit consolidation policy as in SPEC-001; the initial profiles retain its one-observation/one-comparable-node-per-perspective restriction.

## 4. Logical architecture

```text
Observation + snapshot + subject/query context
                |
       Perspective resolution
                |
        Alignment proposal
                |
   Per-perspective localization structure
      /          |           \
 broad entry  narrow entry  alternative entry
      \          |           /
         Bounded call plan
                |
      Local activation and echoes
                |
       Candidate-local accumulation
                |
     Decision or decisive residual
                |
       Refine / widen / switch / stop
```

![Differential localization](../figures/Fig-003-Differential-Localization.png)

The localization structure may be associated with a shared group entrance from SPEC-002. A caller need not enumerate every member of a selected neighborhood. The implementation still accounts for internal routing and activation work.

## 5. Extended logical data contracts

All SPEC-001 and SPEC-002 required fields remain applicable. The following are logical records, not a prescribed wire format.

| Record | Fields | Meaning |
|---|---|---|
| LocalizationRequest | query_id, observation_id, snapshot_id, scope_ref, budget_ref, policy_version, requested_guarantee | Authorized localization problem |
| AlignmentProposal | proposal_id, observation_id, target_perspective_id, transformed_value, alignment_version, uncertainty, provenance | Candidate semantic or value transformation |
| LocalizationNode | localization_id, perspective_id, revision, entrance, region_descriptor, child_refs, member_refs_or_policy | Addressable neighborhood at any granularity |
| LocalizationPlan | plan_id, request_ref, entries, guarantee, coverage_metadata, policy_version | Selected entrances and scope semantics |
| PlanEntry | entrance, scope_ref, scope_revision, granularity_descriptor, priority, bound_ref (optional) | One addressable search region |
| BoundCertificate | bound_id, scope_ref, snapshot_id, comparator_version, scoring_policy_version, assumptions, bound_kind, bound_value | Auditable exclusion or stopping bound |
| RefinementRequest | plan_id, residual_refs, remaining_budget_ref, permitted_operations | Request to adjust localization |
| LocalizationTrace | plan_id, visited_entries, excluded_entries, exclusion_reasons, usage, residuals | Audit of routing and refinement |

A granularity descriptor SHOULD identify region extent, semantic resolution or estimated membership where available. Unknown membership cardinality remains unknown. A plan MUST distinguish estimated selectivity from verified coverage. Alignment uncertainty is not automatically a calibrated probability or an evidence score.

## 6. Per-perspective differential structures

A differential structure organizes values according to distinctions useful for a particular perspective. Ear shape may use geometric descriptors; melody may use relative pitch and rhythm; method retrieval may use task conditions and applicability. No universal metric is assumed.

A node MAY represent a broad region and also serve as a valid calling entrance. Children MAY represent narrower or alternative regions. Internal nodes need not contain a single representative value. A representative or centroid is not proof that all members match it.

For a tree claiming exhaustive coverage, the union of child scopes and any direct members MUST cover the parent scope. Overlap is permitted; evidence deduplication remains mandatory. A graph MUST bound traversal and detect repeated work. If a structure cannot establish coverage, its guarantee MUST be approximate or unknown.

### 6.1 Granularity operations

| Operation | Meaning |
|---|---|
| COARSE | Call a broad region without descending to leaves |
| REFINE | Select narrower regions within the authorized scope |
| WIDEN | Reopen siblings or a broader authorized region |
| BRANCH | Explore alternative alignment or routing hypotheses |
| SWITCH | Change localization strategy under a declared compatible policy |
| STOP | Return control to the decision policy with explicit residuals |

A refinement operation MUST NOT silently discard previously reachable candidates. Excluded scope MUST be recorded with its reason and guarantee. Widening MUST NOT exceed the query's authorized scope or budget. A strategy switch that changes evidence semantics requires a new compatible evaluation context or query revision, not silent mixing of scores.

## 7. Interfaces

```text
resolve_perspective(snapshot, observation, policy)
    -> alignment_proposals + residuals
align(observation, target_schema, alignment_policy)
    -> alignment_proposals + residuals
localize(snapshot, observation, scope, policy)
    -> entrances + coverage_metadata
plan_localization(request, proposals, capabilities)
    -> localization_plan
refine(plan, refinement_request, query_state)
    -> revised_plan + localization_trace
certify_bound(scope, observation, scoring_policy, snapshot)
    -> bound_certificate | unsupported
validate_plan(plan, snapshot, authorized_scope, shared_budget)
    -> accepted | explicit_error
```

The `localize` adapter preserves the SPEC-001 interface; its entrances feed `plan_calls` and `activate` in SPEC-002. Each logical call retains the original observation identity even when an alignment proposal or a narrower entrance is used. Alignment alternatives MUST NOT become multiple independent observations.

The localization plugin MUST charge work to the shared budget, including alignment, model inference, routing, membership resolution and certificate evaluation. Delegated work inherits the query snapshot and authorization.

## 8. Coverage, pruning and decision semantics

Three distinct guarantees apply to a localization plan:

- **EXHAUSTIVE:** all members of the declared scope are reachable under the plan, subject to successful completion.
- **APPROXIMATE:** the plan intentionally selects a subset or uses heuristic exclusion; missed candidates are possible.
- **UNKNOWN:** coverage cannot be established.

These are plan guarantees, not terminal statuses. An exhaustive plan interrupted by budget exhaustion is not an exhaustive evaluation. An approximate plan can terminate EXHAUSTED under SPEC-002 while still omitting candidates.

### 8.1 Safe pruning versus heuristic pruning

A distance threshold or learned routing score may prioritize a region. It MUST NOT be used as an exact exclusion certificate unless the declared matching and scoring semantics justify that inference. Triangle-inequality pruning requires a metric and valid region bounds; arbitrary learned similarities need not satisfy these assumptions.

Under K0 additive scoring, let a candidate have evaluated score S and unresolved observations U. With evidence in [-1,1] and nonnegative weights and reliabilities, a conservative upper bound is:

$$UB = S + \sum_{o \in U} w_o r_o.$$

The corresponding lower bound subtracts the same sum. These bounds apply only to a fixed observation set and unchanged K0 scoring policy. They do not establish coverage of unseen candidates. For a wholly unseen candidate, the sum of all weighted reliabilities is a conservative upper bound, unless stronger valid information exists.

Exact top-k stopping requires an eligible kth candidate whose lower bound exceeds the upper bounds of every excluded competitor, including unseen candidates, with ties handled by the declared ranking policy. Exact ordering or exact final scores require additional guarantees. A region certificate MUST account for all relevant candidates, including those reachable through other perspectives. A poor ear-shape match alone does not eliminate a candidate that may score highly on other observations.

A heuristic policy MAY stop early under a declared empirical risk tolerance, but MUST label the result approximate or partial as appropriate. Calibration must be evaluated on held-out data; an uncalibrated routing score is not a confidence guarantee.

### 8.2 Evidence integrity during refinement

Broad and narrow calls can reach the same source node. Their echoes MUST be merged according to SPEC-001 and SPEC-002 evidence identity rules. Repeated delivery is not additional support. Conflicting evaluations under different alignment alternatives MUST be retained as conflicts or resolved by an explicit consolidation policy, not added together.

No echo, an unvisited branch, a filtered node and a verified negative comparison are distinct states. Coverage reports MUST preserve these distinctions.

## 9. Reference profiles

| Profile | Capabilities | Initial guarantee |
|---|---|---|
| L0 | Explicit perspective ID, direct association, K0-compatible traversal | Exhaustive within declared scope if completed |
| L1 | Fixed differential tree or bucket hierarchy, broad and narrow entrances, explicit widening | Exhaustive if all scopes covered; otherwise approximate |
| L2 | Adaptive multi-branch planning, optional learned alignment and dynamic granularity | Declared per plan; exact only with valid certificates |

L0 is an adapter to the existing K0 baseline, not a new dependency. L1 can be implemented using G0 group entrances and E0 lossless echo envelopes. L2 MAY use G1/G2 and E1, but neither asynchronous execution nor semantic aggregation is mandatory. Profiles describe capabilities, not performance rankings.

### 9.1 Worked example: ear shape

Use a synthetic scalar ear descriptor in [0,1], with query value 0.80. The following values are illustrative, not zoological measurements.

| Candidate | Stored value | Region |
|---|---:|---|
| A | 0.15 | [0,0.5) |
| B | 0.72 | [0.5,0.85) |
| C | 0.82 | [0.5,0.85) |
| D | 0.95 | [0.85,1] |

Let the local comparator be e = 1 - 2*abs(query - stored). A coarse call to [0.5,1] reaches B, C and D, yielding 0.84, 0.96 and 0.70 respectively. A remains unvisited, not negative. Refining to [0.5,0.85) revisits B and C only if necessary; their evidence must not be counted twice.

If a second perspective supplies decisive evidence for B, there may be no need to refine the ear region further. If the decision remains ambiguous, widening to A or querying another perspective may be more valuable than further ear alignment. Without a valid bound on A's total score, the system cannot claim global exactness merely because C has the best observed ear score.

## 10. Reference control loop

The following pseudocode illustrates an L1/L2 controller. It is not a required scheduling algorithm.

```python
plan = plan_localization(request, proposals, capabilities)
while shared_budget.has_capacity():
    validate_plan_or_fail(plan, snapshot, authorized_scope, shared_budget)
    calls = plan_calls_for_new_work(plan, query_state)
    for call in calls:
        # Reserve shared budget before dispatch; charge routing and activation.
        echoes, completion = activate_and_respond(call, snapshot, shared_budget)
        merge_unique_evidence(query_state, echoes)
        record_completion(query_state, completion)
    decision = evaluate_decision(query_state, plan.guarantee)
    if decision.has_valid_stop_guarantee:
        break
    residual = select_decisive_residual(query_state)
    next_plan = refine_or_widen_or_switch(plan, residual, shared_budget)
    if not next_plan or not makes_bounded_progress(plan, next_plan):
        break
    plan = next_plan
return finalize_with_coverage_and_residuals(query_state)
```

Every iteration MUST consume bounded work or terminate. A repeated plan with no new reachable work MUST NOT create an infinite refinement loop. Asynchronous implementations MUST fence late echoes and account for delegated work before finalization as specified in SPEC-002.

![Echo accumulation and early recognition](../figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

## 11. Optional MET alignment and method-learning interface

MET (Method Evolution and Transfer) may improve how perspectives are aligned, how neighborhoods are constructed, which granularity is selected and which residual should trigger a new call. It is not required to compute a K0 evidence score.

```text
propose_alignment_method(context, residuals, method_library)
    -> method_candidate + applicability + cost_estimate
propose_localization_delta(trace, feedback, constraints)
    -> versioned_delta + expected_effect + validation_plan
validate_delta(delta, reference_cases, held_out_cases, budget)
    -> accepted | rejected | inconclusive
```

A plugin MUST declare input/output schemas, applicable scope, method version, expected resource cost and fallback behavior. It SHOULD expose why a mapping or routing strategy was selected. Low-confidence alignment SHOULD permit abstention or alternative branches. A learned method MUST NOT manufacture an exact bound from an empirical score.

Learning targets include perspective identity, value comparison, grouping, branch priority, refinement timing and calling granularity. These are distinct targets and MAY evolve independently. A method that changes the comparator requires revalidation of evidence semantics and bounds. A method that changes routing alone can preserve the comparator while changing coverage and cost.

## 12. In-place growth and optional SI integration

New IR nodes may join existing neighborhoods or motivate a split, merge, shortcut or alternative grouping. Local updates SHOULD be preferred where they preserve correctness and reduce measured cost. Global rebuild remains an admissible baseline and fallback; local growth is a hypothesis to test, not a universal requirement.

A persistent update MUST preserve snapshot isolation, provenance, membership integrity and the validity of any published bound. Invalidated certificates MUST be retired or recomputed. A proposed update is not a committed update. SPEC-004 governs persistent growth and discoverability.

CDE MAY propose reversible structural deltas; MET MAY learn alignment and routing methods; Scoring Tree MAY aggregate evidence under a declared scoring policy; SP-READTI MAY prioritize decisive residuals and active waiting. None is a mandatory dependency. If a plugin changes scoring semantics, K0 bounds cannot be reused without a new derivation.

## 13. Resource accounting and validation

Compare L0, L1 and L2 against exhaustive comparison, an optimized inverted index and an appropriate dynamic nearest-neighbor baseline using the same IRs, observations, comparator and target quality. Separate exact and approximate operating points. Include index construction, update and maintenance costs, not just query latency.

Measure localization work, comparisons, unique activations, duplicate work, messages and bytes, total CPU/accelerator work, critical-path latency (P50/P95/P99), memory, update cost, recall@k and decision error. Report alignment inference cost and calibration error where applicable. Test broad versus narrow calls, adaptive versus fixed granularity, overlapping versus disjoint neighborhoods, and learned versus fixed alignment. Use held-out queries, changing knowledge populations, ambiguous perspectives and adversarially skewed groups.

A single logical group call is not constant physical work. Coarse calls may reduce routing overhead but increase activation cost; narrow calls may improve selectivity but miss relevant candidates or consume excessive alignment work. The desired result is a measured quality–cost tradeoff, not maximum refinement.

## 14. Conformance checklist

These are proposed tests, not reported results. Run the applicable tests for each declared profile and capability before optimization.

| ID | Test | Expected outcome |
|---|---|---|
| VL01 | Explicit perspective resolution | Correct schema and snapshot selected |
| VL02 | Same perspective, different values | Membership does not imply matching |
| VL03 | Unknown perspective | Explicit residual, no negative evidence |
| VL04 | Internal-node call | Valid broad entrance without mandatory leaf alignment |
| VL05 | Exhaustive hierarchy | All parent members reachable through children or direct members |
| VL06 | Overlapping scopes | Duplicate evidence counted once |
| VL07 | Refine then widen | Omitted authorized branches recoverable |
| VL08 | Unauthorized widening | Rejected without scope expansion |
| VL09 | Heuristic exclusion | Approximate guarantee and residual recorded |
| VL10 | Invalid metric assumption | Exact pruning certificate rejected |
| VL11 | Unseen competitor | Exact early stop denied without valid bound |
| VL12 | Budget exhaustion | Partial coverage and correct terminal status |
| VL13 | Repeated plan or graph cycle | Bounded termination |
| VL14 | Alignment alternatives | Original observation identity preserved |
| VL15 | Incompatible schema | Explicit rejection or unresolved alignment |
| VL16 | Comparator version change | Old evidence and certificates not silently reused |
| VL17 | Concurrent structural update | Query snapshot remains consistent |
| VL18 | Learned plugin unavailable | Declared fallback or explicit failure |
| VL19 | Group call accounting | Internal routing and activation costs included |
| VL20 | Cancellation and late echo | Final result fenced; outstanding work accounted for |

## 15. Explicit leftovers and Collective Learning

Open questions include how perspective identities emerge from raw experience, how value neighborhoods grow without circular dependence on search, how to learn useful granularity under changing resource budgets, how to certify bounds for nonmetric similarities and relational IRs, and whether distributed or neuromorphic implementations improve physical locality. Biological shared triggering and local alignment remain separate empirical questions.

A contributor need not adopt the whole SI framework. A small reproducible experiment showing when broad calls outperform narrow calls, when a differential tree fails, or when a learned alignment method improves a quality–cost frontier is a valuable Relay Piece. Negative results and explicit residuals are equally welcome.

**Search at the granularity that serves the current decision. Let localization structures and methods learn how to do so better.**

## 16. Related project documents

- [MES-003 — Calling, Echoing, Grouping, and Granularity](../papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md)
- [MES-005 — Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
- [SPEC-001 — Minimal Mountain-Echo Kernel](SPEC-001-Minimal-Mountain-Echo-Kernel.md)
- [SPEC-002 — Calling-Echo and Grouping Interfaces](SPEC-002-Calling-Echo-and-Grouping-Interfaces.md)
- [SPEC-004 — In-Place Growth and Discoverability](SPEC-004-In-Place-Growth-and-Discoverability.md) (planned)
- [EX-003 — Individual versus Group Calling](../examples/EX-003-Individual-versus-Group-Calling.md) (planned)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md) (planned)
