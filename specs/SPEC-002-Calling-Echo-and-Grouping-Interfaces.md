# SPEC-002 — Calling-Echo and Grouping Interfaces

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed specification; implementation and conformance tests pending

## 1. Purpose

A person calling toward a mountain may address one mountain, several mountains independently, or a whole mountain group through a shared entrance. The mountains may respond independently or combine their responses. The way a call is issued does not necessarily determine the way its echoes are returned.

This specification turns that simple observation into an extensible computational contract. It extends [SPEC-001](SPEC-001-Minimal-Mountain-Echo-Kernel.md) without replacing its evidence, snapshot, budget or decision semantics. Its purpose is to permit different activation and response structures to compete, coexist and evolve without changing the meaning of a search silently.

The central principle is **Calling and Echo Implementation Neutrality**: define the computational semantics without freezing the implementation.

## 2. Scope and normative language

MUST denotes a conformance requirement, SHOULD a recommended default, and MAY an optional capability. A plugin MUST declare which profiles and capabilities it supports; unsupported operations MUST fail explicitly rather than silently degrade their semantics.

This specification covers individual and shared calling, group membership, bounded propagation, response aggregation, completion, cancellation and resource accounting. Adaptive value localization is delegated to [SPEC-003](SPEC-003-Variable-Granularity-Localization.md); persistent structural growth and proactive discoverability are delegated to [SPEC-004](SPEC-004-In-Place-Growth-and-Discoverability.md).

A conforming K0 implementation from SPEC-001 need not implement group calling, asynchronous execution or group echo aggregation. This document defines optional extensions to that baseline.

### 2.1 Brain-inspired design exercise

From the DBM perspective, ask what a search system could do if its caller could not enumerate all relevant knowledge nodes, if moving information were expensive, and if local structures could respond without waiting for a global controller.

These constraints invite shared triggering, selective activation, local evidence computation and asynchronous response. They are engineering thought experiments, not claims that the brain uses explicit group IDs, message queues or any particular topology. A centralized implementation remains valid for semantic testing; physical locality must be measured separately.

## 3. Independent dimensions of activation and response

| Calling mode | Meaning |
|---|---|
| INDIVIDUAL | Address a single declared target or entrance. |
| PARALLEL_INDIVIDUAL | Issue multiple individual calls with overlapping execution. |
| GROUP | Address a shared entrance representing a declared group. |
| HIERARCHICAL_GROUP | Address a group that can activate subordinate groups or members. |

Parallel execution is a scheduling property; group calling is an addressing property. Sending a batch of individually addressed requests is not, by itself, shared addressing. A group call MAY be executed serially internally, and a caller need not know the complete membership of its target group.

| Echo mode | Meaning |
|---|---|
| INDIVIDUAL | Return evidence from individual source nodes. |
| FILTERED | Return selected evidence under a declared filtering policy. |
| GROUPED | Transport or consolidate responses through a group interface. |
| HYBRID | Combine individual responses and group summaries. |

Any compatible calling mode MAY be combined with any echo mode. A group call can produce individual echoes; individual calls can be aggregated locally before delivery. A grouped response MUST NOT be interpreted as independent evidence merely because it has a new envelope ID.

![Individual and group calling](../figures/Fig-004-Individual-and-Group-Calling.png)

## 4. Logical architecture

```text
Observation + query context
          |
    Localization policy
          |
      Call planner
          |
  individual / shared entrance
          |
  bounded activation network
          |
  local comparison and response
          |
  individual / grouped echo transport
          |
  candidate-associated accumulators
          |
  coverage + completion + decision
```

These are logical responsibilities, not required processes or servers. For example, a knowledge node MAY perform comparison and update its owning candidate accumulator in the same operation. A shared trigger MAY be a graph entrance, a posting-list address, an event subscription or a hardware signal. No specific representation is mandatory.

## 5. Extended data contracts

The following records extend the logical contracts in SPEC-001. Existing required fields remain required. Field names describe semantics rather than a mandated wire format.

| Record | Additional or new fields | Purpose |
|---|---|---|
| Group | group_id, revision, entrance, member_refs, membership_policy_version | Shared address and membership semantics |
| MemberRef | target_kind, target_id, target_revision | Node or subgroup reference |
| Call extension | mode, parent_call_id (optional), activation_policy_version, echo_policy_version | Activation strategy and lineage |
| Activation | activation_id, call_id, target_ref, observation_id, outcome | Auditable activation attempt |
| EchoEnvelope | envelope_id, query_id, call_id, payload_kind, payload, provenance | Transport of one or more evidence records or a declared summary |
| Completion | call_id, terminal_status, coverage, usage, residuals | Terminal report for the call and its delegated work |
| Coverage | scope_ref, scope_revision, scope_kind, evaluated, filtered, unvisited, unavailable, unknown | Distinguish evidence availability and traversal completeness |

A Group entrance MUST resolve under the query snapshot. A group may be explicitly stored or generated by a deterministic, versioned membership policy. For generated groups, the implementation MUST preserve enough information to reproduce or audit the membership decision; it need not materialize every member at the caller.

A Call retains query_id, observation_id, entrance, scope and budget_ref from SPEC-001. The extension initially supports one observation per call. A multi-observation batch MAY carry multiple logical calls but MUST preserve their distinct evidence identities.

An Echo retains all SPEC-001 fields, including source_node_id, candidate_id, evidence, status and provenance. The envelope is a transport mechanism, not a new evidence identity.

## 6. Interface contracts

```text
resolve_entrance(snapshot, observation, scope, policy)
    -> entrances + coverage_metadata
plan_calls(query, observation, entrances, capabilities)
    -> call_plan
activate(call, snapshot, shared_budget)
    -> activation_stream + completion
respond(activation, observation, comparator_version)
    -> echo | explicit_nonresponse
package_echoes(echo_stream, echo_policy)
    -> envelope_stream
consume(envelope, query_state)
    -> merge_outcomes
complete(call, delegated_work, coverage, usage)
    -> completion
cancel(call_id, reason)
    -> cancellation_request_outcome
```

Implementations MAY fuse these interfaces. The planner MUST NOT expand the authorized scope or allocate more budget than the query permits. Delegated calls inherit query identity, observation identity, snapshot and applicable policy versions. A child MAY narrow scope or budget, but MUST NOT widen either without explicit authorization from the query controller.

## 7. Grouping semantics

### 7.1 Identity, value and membership

A perspective identifies what is compared; a value identifies what is observed. A group may represent a perspective, a value neighborhood, a composite relation or another declared activation condition. Membership is a routing decision, not proof of a match.

For example, a pointed-ear group may contain fox and cat nodes. A fox may also belong to a long-tail group. These memberships help locate candidates but do not independently establish that the query describes a fox.

Groups MAY overlap, nest or change across revisions. A group MUST declare its membership criterion and supported observation semantics. The initial reference profile uses explicit node membership and a single perspective per group. Cross-perspective or composite groups require a declared alignment policy; their responses must retain the original observation identities.

### 7.2 Bounded propagation

Hierarchical activation MAY use trees or graphs. Cycles are permitted only with a termination mechanism. An implementation MUST bound activation work and track visited targets or an equivalent progress invariant. A traversal limit or visited-set optimization MUST NOT silently imply exhaustive coverage.

For the reference profile, traverse each group at most once per logical call and each source node at most once per observation per query. A skipped duplicate MUST be attributable to an already scheduled or evaluated target; if the earlier attempt failed, the target remains unresolved or is retried under a bounded policy.

Group expansion, edge inspection and duplicate detection consume resources even when no new comparison occurs.

### 7.3 Dynamic membership and isolation

A query MUST observe a consistent membership revision or an explicitly documented equivalent isolation mechanism. New members MUST NOT appear silently in an ongoing snapshot. Adaptive regrouping produces a proposed structural delta for future queries, subject to SPEC-004 validation and commit rules.

Grouping can be learned. Knowledge objects may discover which other objects are useful to be activated with. This is a candidate mechanism for Collective Discoverability Intelligence, not a requirement of the reference profile.

## 8. Echo and evidence semantics

### 8.1 Local response

A responding node evaluates compatibility with the observation under the declared comparator version. It MAY compute near its stored knowledge and update its owner-associated accumulator directly. Physical placement is an implementation choice; local ownership is a logical contract.

A response may support, oppose or remain neutral toward a candidate. Unknown, unavailable, filtered, conflicting and unvisited states remain distinct. Silence MUST NOT be interpreted as negative evidence. A policy that filters responses MUST expose its effect on coverage and on the decision guarantees.

### 8.2 Duplicate and conflict handling

For K0-compatible evidence the logical key is (query_id, candidate_id, observation_id), as defined in SPEC-001. Identical evidence reached through overlapping groups or retried delivery counts once. Different scores or incompatible provenance for the same key are conflicts, not additional votes. Repeated parts and multiple observations per perspective require an explicit consolidation plugin outside K0.

An envelope ID, activation ID or call ID MUST NOT substitute for the logical evidence key. The accumulator MUST preserve idempotence across different delivery paths. An asynchronous implementation MUST serialize conflicting updates or provide an equivalent atomic merge.

### 8.3 Grouped echoes and loss of information

Two response profiles are proposed:

- **E0 — Lossless packaging:** carry original Echo records in a common envelope. Unpacking and merging MUST produce the same evidence state as individual delivery.
- **E1 — Semantic aggregation:** consolidate evidence locally under a versioned policy. The policy MUST define sufficient statistics, logical evidence identities, overlap handling, provenance, coverage, conflict behavior and the decision guarantees preserved.

E1 is optional and is not automatically K0-equivalent. A group-level total without candidate attribution cannot replace candidate-associated scores. A sum without overlap information cannot safely merge overlapping groups. If exact equivalence cannot be established, the result MUST declare the approximation and its limitations.

## 9. Completion, cancellation and early recognition

A call is complete only when its declared work and delegated work have reached terminal states. Returning the first echo does not complete a group call. A parent MUST account for outstanding child calls, including work cancelled before execution.

| Terminal status | Meaning |
|---|---|
| EXHAUSTED | Declared traversal finished without interruption; scope may still be approximate. |
| BUDGET_EXHAUSTED | A resource limit prevented further work. |
| CANCELLED | Work stopped under an explicit cancellation policy. |
| TIMEOUT | A declared deadline prevented completion. |
| FAILED | An execution or integrity failure prevented completion. |

Coverage MUST distinguish the declared target scope from the global knowledge universe. Unknown scope cardinality MUST remain unknown. Counts of group members or delivered envelopes MUST NOT be reported as counts of unique evaluated observations.

Cancellation is a request until acknowledged or otherwise fenced. A final result MUST be immutable with respect to late echoes; a continuation requires a new result revision under the policy of SPEC-001. Implementations SHOULD account for work already in flight when cancellation occurs.

Early recognition is optional. A high current score is insufficient if unseen competitors or decisive missing evidence can change the outcome. A stopping policy MUST declare whether its guarantee is exact, bounded or empirically calibrated. Otherwise an early stop yields a partial result under SPEC-001, not a complete ranking. Active Waiting and decisive residual selection may be supplied by an SP-READTI plugin.

![Echo accumulation and early recognition](../figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

## 10. Reference profiles and worked example

**G0** extends K0 with explicit groups, synchronous bounded traversal and E0 echoes. It is the recommended first group implementation. **G1** adds hierarchical and overlapping groups. **G2** adds asynchronous execution and cancellation. E1 aggregation can be introduced independently after its semantic contract is validated. These profile labels are proposed for this specification, not existing implementation releases.

Consider a fictional ear-shape observation with weight and reliability equal to one. Group A contains fox and cat; Group B contains cat and dog. The groups overlap at the same cat node. Assume the following illustrative comparator scores:

| Source | Group A | Group B | Correct accumulated score |
|---|---:|---:|---:|
| Fox | 1.0 | — | 1.0 |
| Cat | 1.0 | 1.0 | 1.0 |
| Dog | — | 0.5 | 0.5 |

The cat score is 1.0, not 2.0. Fox and cat remain tied. A subsequent tail observation may discriminate between them. If Group B is not visited, dog remains outside the evaluated ranking scope; it is not a verified nonmatch.

```text
execute_group_call(call, snapshot, state, budget):
    pending = queue(call.entrance)
    seen_groups = set()
    while pending is not empty:
        if not budget.try_consume_activation():
            return interrupted_completion(pending, state)
        target = pending.pop()
        if target is group:
            if target in seen_groups: continue
            seen_groups.add(target)
            for member in bounded_members(target, snapshot, budget):
                pending.push(member)
            if expansion_interrupted():
                return interrupted_completion(pending, state)
        else:
            if state.already_evaluated(call.observation_id, target):
                continue
            if not budget.try_consume_visit():
                return interrupted_completion(pending + target, state)
            echo = compare_and_emit(call, target)
            state.accumulator(echo.candidate_id).merge(echo)
            state.record_evaluation(target, echo)
    return completion_with_coverage(state, call)
```

This is conceptual synchronous pseudocode. A production implementation must define queue bounds, error handling, atomic reservations and the representation of interrupted membership expansion. In G2, an in-flight reservation is not equivalent to a completed evaluation; failed reservations must be released or reported as unresolved.

## 11. Resource accounting and fair comparison

Let A be entrance localization work, G group expansions, L inspected membership links, V unique node visits, E processed evidence records and M transmitted envelopes. Total work includes all these quantities, comparison cost, merging, queue management and final ranking. Memory includes membership structures, deduplication state and query accumulators.

A shared entrance may reduce caller-side address operations without reducing total physical activations. Group packaging may reduce message count without reducing bytes or evidence processing. Parallel execution may reduce critical-path latency while increasing total work. These are separate hypotheses.

Measure caller address operations, group expansions, link inspections, unique and duplicate visits, comparisons, evidence records, envelopes, bytes, peak queue size, peak query state, elapsed time, coverage and ranking quality. For evolving groups also measure maintenance time, storage and update amplification.

Compare individual, parallel individual, group and hierarchical calls with equivalent query semantics, data, scope, resource limits and hardware. Include an optimized inverted index with batching and local accumulation. Report both equal-quality cost comparisons and equal-budget quality comparisons. No performance advantage is assumed.

## 12. Conformance checklist

All tests below are proposed, not executed. Profiles must pass the applicable SPEC-001 tests in addition to these extension tests.

| ID | Test | Required outcome |
|---|---|---|
| CE01 | Individual vs. group, same complete scope | Identical evidence and ranking under E0 |
| CE02 | Parallel individual delivery | Same final state as synchronous delivery under complete, identical scope |
| CE03 | Overlapping groups | Cat score remains 1.0 in the worked example |
| CE04 | Conflicting duplicate | Explicit conflict under SPEC-001 |
| CE05 | Cyclic subgroup references | Bounded termination; accurate coverage |
| CE06 | Missing or filtered echo | No fabricated negative evidence |
| CE07 | Membership revision changes | Snapshot isolation preserved |
| CE08 | Delegated scope expansion | Unauthorized expansion rejected |
| CE09 | Shared budget exhaustion | Bound respected; incomplete work reported |
| CE10 | Parent with unfinished child | No premature EXHAUSTED status |
| CE11 | Cancellation and late delivery | Published result unchanged; in-flight work accounted for |
| CE12 | Unknown group size | No fabricated exhaustive coverage percentage |
| CE13 | E0 envelope replay | Idempotent merge |
| CE14 | E1 overlapping summaries | Exact deduplication or explicit approximation/rejection |
| CE15 | Unseen decisive competitor | No unjustified complete early recognition |
| CE16 | Concurrent independent queries | No evidence or budget contamination |
| CE17 | Failed in-flight evaluation | Explicit unresolved state or bounded retry |
| CE18 | Unsupported composite group | Explicit rejection rather than ambiguous scoring |

A conformance report SHOULD identify profile, policy versions, fixture, expected and actual outcomes, coverage and resource usage. Passing tests establishes semantic conformance, not biological plausibility or performance superiority.

## 13. Evolution interfaces and explicit leftovers

Calling and echo policies MAY evolve independently. A future MET plugin may learn when to use a group, which alignment method to apply, or when to refine a call. A CDE plugin may propose reversible group splits, merges and shortcuts. A Scoring Tree plugin may consolidate structured evidence under a declared contract. None is a mandatory dependency.

Open questions include how to discover useful groups without circular search, how to address a previously unknown perspective, how to prevent overactivation, how to learn group membership from sparse experience, how to preserve correlated evidence, and how to implement shared triggering efficiently in hardware. Biological shared triggering and its possible evolutionary origin remain separate research hypotheses.

The brain-inspired constraint is productive even if the first implementation is a familiar index: can the caller know less about individual targets while local structures learn to respond more usefully? Can the mountains, the mountain groups and the calling method improve together?

## 14. Related project documents

- [MES-003 — Calling, Echoing, Grouping, and Granularity](../papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md)
- [MES-004 — When Passive Pieces Come Alive](../papers/MES-004-When-Passive-Pieces-Come-Alive.md)
- [SPEC-001 — Minimal Mountain-Echo Kernel](SPEC-001-Minimal-Mountain-Echo-Kernel.md)
- [SPEC-003 — Variable-Granularity Localization](SPEC-003-Variable-Granularity-Localization.md)
- [SPEC-004 — In-Place Growth and Discoverability](SPEC-004-In-Place-Growth-and-Discoverability.md)
- [EX-003 — Individual versus Group Calling](../examples/EX-003-Individual-versus-Group-Calling.md)
- [EXT-003 — From Individual to Collective Discoverability](../extensions/EXT-003-From-Individual-to-Collective-Discoverability.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)

Future-document and figure links follow the proposed repository layout and will resolve when those assets are added.

---

**Let calling structures grow. Let echoing structures grow. Let their relationship grow with knowledge.**
