# SPEC-001 — Minimal Mountain-Echo Kernel

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed specification; implementation and conformance tests pending

## 1. Purpose

The Mountain-Echo Kernel defines the smallest useful computational contract for searching accumulated knowledge through perspective-triggered activation, local response and candidate-associated evidence accumulation.

Imagine asking a landscape of knowledge a question. Instead of inspecting every stored object, the search activates relevant associations. Knowledge nodes respond with evidence, and their containing knowledge objects accumulate that evidence. The system then decides whether it has learned enough to return an answer.

This specification translates the architecture in [MES-002](../papers/MES-002-The-Mountain-Echo-Search-Skeleton.md) into implementable semantics. It does not require a particular storage engine, graph topology, biological mechanism or advanced SI plugin.

The first milestone is semantic correctness, not superior performance: **Conformance Before Runtime Optimization.**

## 2. Scope and design principles

The kernel MUST support structured knowledge, perspective addressing, bounded activation, evidence response, query-scoped accumulation and explicit decision outcomes. It MUST expose unresolved evidence and support a controlled interface for incremental knowledge insertion.

The kernel need not implement sensory perception, learned perspective discovery, differential trees, distributed consensus, early stopping, autonomous method learning or biological simulation. These are optional extensions.

In this document, MUST denotes a conformance requirement, SHOULD a recommended default, and MAY an optional capability.

### 2.1 Brain-inspired design exercise

The DBM perspective invites us to question the habitual separation between passive data and active algorithms. Could computation occur near accumulated knowledge? Could associations grow locally? Could a shared trigger activate useful structures without enumerating them at the caller?

These questions motivate the architecture. They do not establish that biological brains use IR trees, explicit IDs or the algorithms specified here. In-place means that evidence computation and state are logically associated with their owning knowledge structures; physical placement and communication costs must be measured separately.

### 2.2 Implementation neutrality

A conforming implementation MAY use a posting list, chain, bucket, tree, graph, actor, shared trigger or hybrid representation. A centralized reference implementation is acceptable. Individual, parallel and group calls are admissible. Group calling does not imply constant total work.

![Vertical IRs and horizontal links](../figures/Fig-002-Vertical-IRs-and-Horizontal-Links.png)

## 3. Minimal logical architecture

```text
Query IR -> Perspective observations -> Localization -> Call
                                                      |
                                       Horizontal associations
                                                      |
                                       Local knowledge nodes
                                                      |
                                                    Echo
                                                      |
                                      Candidate-local accumulator
                                                      |
                                       Decision + explicit residual
                                                      |
                                     Validated growth (optional)
```

The vertical IR preserves the context of a knowledge object. Horizontal associations enable discovery across objects. Neither structure alone establishes a complete recognition result.

## 4. Logical data contracts

The following fields are logical, not a mandated serialization format. IDs MUST be stable within their declared namespace. Versions MUST identify the semantics used for a query.

| Record | Required fields | Meaning |
|---|---|---|
| KnowledgeIR | ir_id, revision, nodes | Candidate object and its structured representation |
| PerspectiveNode | node_id, owner_id, perspective_id, value, provenance | Local knowledge and its owning IR |
| Perspective | perspective_id, value_schema, comparator_version | Meaning and comparison contract |
| Association | association_id, perspective_id, entrance, members_or_edges, revision | Discoverable neighborhood or shared entrance |
| Observation | observation_id, perspective_id, value, weight, reliability | Query evidence; weight and reliability default to 1 |
| Query | query_id, observations, snapshot_id, budget, policy_version | Isolated search context |
| Call | call_id, query_id, observation_id, entrance, scope, budget_ref | Bounded activation request |
| Echo | echo_id, query_id, call_id, candidate_id, observation_id, source_node_id, evidence, status, provenance | Local comparison result |
| Accumulator | query_id, candidate_id, evidence_by_observation, revision | Candidate-associated query state |
| Result | query_id, ranked_candidates, coverage, decision_status, stop_reason, residuals, resource_usage | Auditable outcome |
| Residual | residual_id, query_id, kind, affected_scope, evidence_refs | Explicit unresolved or conflicting information |

### 4.1 Perspective identity is not value identity

Ear shape is a perspective; pointed is a value. Two nodes sharing a perspective need not match. The localization layer MAY refine the address using value neighborhoods, but MUST distinguish the perspective identity from the value comparison.

The first profile uses a predefined vocabulary and one comparable node per candidate per perspective. More complex IRs with repeated parts, ordered fragments and relational constraints require an explicit consolidation or alignment policy. The kernel MUST NOT silently flatten such structures into independent evidence.

### 4.2 Evidence semantics

A comparator returns a status and, for evaluated evidence, a finite signed score in [-1, 1]. Positive scores support the candidate; negative scores oppose it; zero denotes an evaluated neutral comparison. Unknown, not visited, filtered, unavailable and conflicting evidence MUST remain distinguishable from evaluated zero and verified opposition.

Reliability and weight are finite nonnegative values; reliability is in [0, 1]. Scores are not probabilities. A failed lookup or absent echo MUST NOT be converted automatically into negative evidence.

Provenance MUST identify the source node revision and comparison policy. A query MUST use a consistent snapshot or an explicitly documented equivalent isolation mechanism.

## 5. Minimal interfaces

```text
register_perspective(definition) -> perspective_id
insert_ir(ir, expected_revision) -> commit_or_error
localize(snapshot, observation, scope) -> entrances + coverage_metadata
call(query, observation, entrance, budget) -> echo_stream + completion
compare(observation, node, comparator_version) -> evidence
merge(accumulator, echo) -> updated_state | duplicate | conflict
rank(accumulators, scoring_policy) -> ranked_candidates
finalize(query, ranking, coverage, usage) -> result
propose_growth(residual, feedback) -> candidate_delta
```

These are conceptual interfaces. Implementations MAY combine them into fewer functions. Localization MUST expose whether the returned scope is exhaustive, approximate or unknown. Completion MUST distinguish successful exhaustion from interruption, timeout and budget exhaustion.

The accumulation role described as Brain Servo BU in MES-002 is a logical responsibility for acquiring IRs and maintaining associations, not a required centralized component.

## 6. Reference profile K0

K0 is a deliberately simple deterministic baseline suitable for a small Python implementation. It uses an in-memory dictionary of IRs, explicit perspective IDs, a perspective-to-node adjacency map, synchronous calls, and candidate-associated accumulators. No neural model or advanced SI plugin is required.

For each observed perspective, K0 visits every associated node within budget. This is exact within the declared perspective scope, not necessarily efficient. The reference profile does not assume that finding the correct perspective or value neighborhood is free.

Each observation has a unique ID. K0 permits one observation per perspective and one comparable node per candidate per perspective. Multiple observations or repeated nodes MUST be rejected as unsupported in K0 rather than scored ambiguously.

### 6.1 Scoring and coverage

For candidate i, use the sum of weight times reliability times evaluated evidence across unique observations:

$$S_i = \sum_{o \in O_i} w_o r_o e_{i,o}.$$

Unknown evidence contributes no numeric term but remains explicit in coverage. Report evaluated observation count and weighted coverage separately. When total query weight times reliability is zero, weighted coverage is undefined, not perfect.

The ranking universe is the set of activated candidates with evaluated evidence. A candidate with no evaluated evidence MUST NOT silently become a zero-score competitor. The result MUST identify the scope of the ranking and MUST NOT assert a global optimum over unseen candidates.

A duplicate delivery with the same logical evidence identity MUST be idempotent. In K0 the logical key is (query_id, candidate_id, observation_id). Identical evidence through different paths counts once. A different score or incompatible provenance for the same key MUST be flagged as a conflict; K0 excludes the conflicted term and returns an unresolved decision if the conflict affects the ranking. More advanced consolidation belongs to a versioned plugin.

### 6.2 Decision semantics

K0 completes all configured calls before ranking unless interrupted by a resource limit. It returns a ranked candidate set, not a calibrated recognition probability. Ties remain ties; stable IDs MAY determine display order only.

Decision statuses are COMPLETE_RANKING, PARTIAL_RANKING, AMBIGUOUS, NO_EVIDENCE and UNRESOLVED. COMPLETE_RANKING means the declared scope was fully evaluated and has no unresolved conflicts; it does not establish real-world correctness. A tied top score produces AMBIGUOUS. A resource interruption with evaluated evidence produces PARTIAL_RANKING unless unresolved conflicts require UNRESOLVED. With no evaluated evidence return NO_EVIDENCE and preserve the stop reason. An empty query returns NO_EVIDENCE with EMPTY_QUERY.

Early recognition MAY be added later using justified bounds or empirically calibrated stopping policies. A high score alone is insufficient.

## 7. Reference execution

```text
search(query, snapshot):
    validate(query, snapshot, K0)
    state = new_query_state(query.id)
    budget = new_shared_budget(query.budget)
    for obs in query.observations:
        entrances = localize(snapshot, obs, query.scope)
        for node in bounded_unique_traversal(entrances):
            if not budget.try_consume_visit():
                state.mark_interrupted(obs)
                return finalize_partial(state, budget)
            echo = compare_and_emit(query, obs, node)
            state.accumulator(echo.candidate_id).merge(echo)
        state.record_completion(obs, entrances.coverage)
    return finalize(state, budget)
```

This pseudocode omits storage and transport details. A traversal MUST terminate, including on cyclic graphs. The reference implementation SHOULD use a visited set scoped to the call or observation. All calls within a query share a budget; parallel implementations MUST reserve budget atomically or enforce an equivalent bound.

Query state MUST NOT leak across queries. Late echoes after finalization MUST NOT silently mutate a published result; they MAY initiate a versioned continuation under a declared policy.

## 8. Worked example

Consider three fictional animal IRs. All observations have weight and reliability 1. The values below are illustrative comparator outputs, not measured biological data.

| Candidate | Ear shape | Tail shape | Body shape | Score |
|---|---:|---:|---:|---:|
| Fox | 1.0 | 1.0 | 0.8 | 2.8 |
| Cat | 1.0 | 0.2 | 0.5 | 1.7 |
| Dog | 0.5 | 0.4 | 0.3 | 1.2 |

An ear call alone leaves fox and cat tied. The tail and body calls add discrimination. Replaying the fox tail echo MUST leave its score at 2.8, not 3.8. If the body call is interrupted, the system MUST mark coverage incomplete even if the fox currently leads.

If a new candidate is inserted during a search, it is visible only according to the query's snapshot policy. It cannot retroactively alter a completed result.

![Echo accumulation and early recognition](../figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

## 9. Incremental insertion and growth boundary

Insertion MUST preserve IR ownership, perspective validity, association integrity and version consistency. A new IR and its required K0 associations MUST become visible together, or neither becomes visible. A simple transactional update is sufficient.

The K0 implementation SHOULD update only affected perspective entries rather than rebuild the entire knowledge base. This is a design target, not a guarantee of sublinear cost under every topology.

Search-time evidence MUST NOT automatically become a persistent factual association. Growth proposals require provenance, validation and a commit policy. Failed proposals remain residuals or are rejected; they do not silently modify knowledge. Adaptive grouping, proactive discovery, pruning and reversible deltas are addressed in SPEC-004.

## 10. Resource and complexity accounting

For a query, let A be localization work, V visited nodes, E processed echoes and C evaluated candidates. A simple implementation has work approximately O(A + V + E + C log C) for full sorting, assuming bounded local comparison cost. Graph edges inspected, comparison complexity and communication must be added where relevant.

Measure total work separately from critical-path latency. A shared call may reduce caller-side addressing while still causing many physical activations. Local accumulation may reduce data movement but can introduce state and coordination costs.

At minimum report node visits, comparisons, echo deliveries, duplicates, elapsed time, coverage and stop reason. For distributed experiments also report bytes transferred, fan-out, queue delay and peak query state. Insertion experiments should measure affected entries, update time and memory growth.

Compare with exhaustive search and an optimized inverted index under equivalent IRs, comparators, ranking semantics and resource conditions. The reference profile itself can be mathematically equivalent to a posting-list search. No speedup is asserted.

## 11. Conformance checklist

The following are proposed test cases, not executed results.

| ID | Test | Required outcome |
|---|---|---|
| K01 | Valid insertion | Nodes and associations visible in the same committed revision |
| K02 | Invalid perspective or owner | Reject without partial publication |
| K03 | Same perspective, different values | Evaluate compatibility; do not assume equality |
| K04 | Worked example | Scores 2.8, 1.7, 1.2 within numeric tolerance |
| K05 | Duplicate echo | Score unchanged |
| K06 | Conflicting echo | Explicit conflict; no double counting |
| K07 | Missing or unvisited node | Unknown or unvisited, not negative evidence |
| K08 | Exhausted budget | Terminate and report partial coverage and stop reason |
| K09 | Cyclic association graph | Bounded traversal terminates |
| K10 | Two simultaneous queries | No cross-query evidence contamination |
| K11 | Concurrent insertion | Consistent snapshot semantics |
| K12 | Tied candidates | Ambiguity preserved |
| K13 | Empty query | NO_EVIDENCE with EMPTY_QUERY |
| K14 | Late echo | Published result unchanged |
| K15 | Unvalidated growth proposal | No persistent factual mutation |
| K16 | Unsupported repeated perspective | Explicit rejection in K0 |

A conformance report SHOULD identify implementation revision, fixture, expected and actual outcomes, resource policy and remaining failures. Passing these tests establishes only the stated kernel semantics, not search superiority or biological validity.

## 12. Optional plugins and explicit leftovers

| Extension | Responsibility |
|---|---|
| Calling/Echo plugin | Individual, parallel, group and hierarchical activation; local aggregation |
| Differential localization | Value neighborhoods and adaptive granularity |
| MET | Learn alignment, calling and discovery methods |
| Scoring Tree | Structured and correlated evidence aggregation |
| CDE | Constrained structural deltas and evolution |
| SP-READTI | Early competition, active waiting and decisive residuals |

The kernel deliberately leaves perspective discovery, bootstrap alignment, relational matching, distributed inhibition, calibrated confidence, proactive discovery, physical locality and biological plausibility open. These are research residuals, not implicit capabilities.

## 13. Collective Learning invitation

A contributor need not implement the full SI framework. Implement K0, publish the conformance results, and then change one dimension at a time: topology, calling granularity, evidence placement or growth policy. Record the benefit and its cost, including negative results.

The brain-inspired question remains productive even if the engineering implementation resembles a familiar index: what changes when knowledge is allowed to participate in its own discovery, and when the structures supporting that discovery can grow with experience?

## 14. Related project documents

- [MES-002 — The Mountain-Echo Search Skeleton](../papers/MES-002-The-Mountain-Echo-Search-Skeleton.md)
- [MES-003 — Calling, Echoing, Grouping, and Granularity](../papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md)
- [MES-005 — Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
- [SPEC-002 — Calling-Echo and Grouping Interfaces](SPEC-002-Calling-Echo-and-Grouping-Interfaces.md)
- [SPEC-003 — Variable-Granularity Localization](SPEC-003-Variable-Granularity-Localization.md)
- [SPEC-004 — In-Place Growth and Discoverability](SPEC-004-In-Place-Growth-and-Discoverability.md)
- [EX-001 — Recognizing an Animal](../examples/EX-001-Recognizing-an-Animal.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Future-document and figure links follow the proposed repository layout and will resolve when those assets are added.

---

**Define the smallest useful semantics. Validate them. Let the implementation grow.**
