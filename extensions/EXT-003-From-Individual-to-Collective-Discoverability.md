# EXT-003 — From Individual to Collective Discoverability

## Learning to Be Found Together

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Research extension / proposed engineering relay  
**License:** Apache-2.0

## Abstract

Discoverability Intelligence allows a knowledge body to improve the conditions under which it becomes a useful candidate for computation. Collective Discoverability Intelligence extends this ability to relationships among knowledge bodies: they may acquire shared entrances, complementary response arrangements, and context-dependent group membership. Mountain-Echo Search (MES) provides a candidate computational substrate for this extension through perspective-triggered activation, local evidence accumulation, and controlled structural growth. This paper proposes a residual-driven group-learning loop, distinguishes shared addressing from collective evidence and collective decision-making, and specifies experiments that account for both search benefits and maintenance costs. The architecture is a research proposal, not a demonstrated performance advantage or a claim about biological neural organization.

## 1. From an active piece to an active relationship

In [MES-004](../papers/MES-004-When-Passive-Pieces-Come-Alive.md), a formerly passive knowledge body acquires the ability to respond and eventually to offer itself for relevant computation. A method, for example, can learn that a task description expressed in unfamiliar vocabulary is nevertheless a suitable opportunity for its application.

The next question is whether the relationships among knowledge bodies can acquire intelligence of their own.

Consider three methods: a feasibility checker, a schedule constructor, and a local improvement procedure. A task may benefit from discovering all three, although their objectives and applicable perspectives differ. A shared entrance could make them available together without requiring the caller to enumerate their identities. Their grouping may be useful in one context and wasteful in another.

The proposed Delta is therefore not simply another cluster of similar objects. It is the ability to learn **which knowledge bodies should become discoverable together, for which purpose, under which constraints, and at what cost**.

A group is a computational relationship with a revisable applicability boundary. It need not be a new autonomous subject.

## 2. Brain-inspired thinking and DBM

A partial sensory cue can bring several related memories or action possibilities to mind. An alarm can prepare several functions without a person explicitly naming every function. These observations invite a design exercise: instead of programming a caller to enumerate all potentially useful recipients, could accumulated knowledge structures acquire shared activation entrances through experience?

The DBM-inspired stance challenges occupational habits inherited from conventional programming: centralized enumeration, passive records, globally rebuilt indexes, and mandatory data movement before computation. It encourages exploration of local comparison, selective activation, shared triggering, asynchronous responses, and incremental structural maintenance.

Three distinctions are essential:

- A logical shared entrance is not evidence of a particular neural circuit.
- Logical in-place computation does not guarantee physical locality or reduced memory traffic.
- An engineered group-learning mechanism does not establish that biological brains learn groups in the same way.

Conventional indexing, caching, graph retrieval and distributed systems may already implement related capabilities. The question is whether a particular combination of these capabilities provides measurable value under growing knowledge and changing tasks.

## 3. Three levels of discoverability

| Level | Learning object | Example |
|---|---|---|
| Individual | A knowledge body's discovery descriptor | A method learns an additional task vocabulary |
| Relational | A useful relationship between bodies | A checker becomes discoverable alongside a solver |
| Collective | A context-dependent group and its shared entrance | A family of methods responds to a class of scheduling tasks |

Collective discoverability is not equivalent to collective intelligence in its broadest sense. It concerns discovery and activation. Collective reasoning, joint execution, and group decision-making require additional contracts.

A group may be useful even when its members do not communicate with each other. Conversely, cooperating agents may have no shared discovery entrance. These capabilities should be independently testable.

![Individual and group calling](../figures/Fig-004-Individual-and-Group-Calling.png)

*Figure 4. Shared addressing is a distinct design dimension from parallel scheduling and echo aggregation.*

## 4. What makes a useful group?

Different grouping purposes imply different membership criteria.

| Group purpose | Membership rationale | Principal risk |
|---|---|---|
| Similarity | Comparable values or structures | Redundant activation |
| Complementarity | Different evidence or capabilities useful together | Mistaking correlation for joint applicability |
| Competition | Alternative candidates worth discriminating | Suppressing a rare but correct alternative |
| Dependency | A prerequisite or downstream function | Executing a dependency without authorization |
| Contextual readiness | Frequently useful under a subject state | Stale or overly broad triggering |
| Resource locality | Low-cost shared access or communication | Grouping by hardware convenience alone |

These are candidate purposes, not mutually exclusive group types. A body may belong to several groups and may leave one without changing its identity or its other memberships. A group can contain another group, subject to bounded propagation and cycle handling.

A group entrance can be learned from repeated useful co-discovery, but co-activation alone is weak evidence. Two bodies may frequently be activated together simply because the current search policy already groups them. Independent outcomes and counterfactual comparisons are needed to avoid self-reinforcing associations.

## 5. Calling, echoing and collective decisions are separate

[SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) defines individual, parallel individual, group and hierarchical group calling. Its implementation neutrality remains intact.

A caller can address a group and receive independent echoes. It can also address individuals and receive an aggregated response. A group can forward a discovery offer without issuing any match evidence. None of these operations authorizes execution of a method.

A useful decomposition is:

1. **Collective addressing:** identify a shared entrance.
2. **Collective activation:** distribute a bounded call to relevant members.
3. **Collective response:** optionally coordinate or compress echoes.
4. **Collective interpretation:** evaluate relationships among independently grounded evidence.
5. **Collective action:** separately authorize a joint computation or execution.

Only the first two are required for a minimal collective discoverability experiment. The later stages are optional extensions.

Membership is a routing decision, not proof of a match. A Discovery Signal remains a candidate offer, not an Echo. A group score must not silently replace member-level evidence.

## 6. A worked example: a growing method library

Suppose a library contains the following method IRs:

| ID | Method | Relevant context |
|---|---|---|
| F | Feasibility checker | Hard constraints |
| Q | Queue scheduler | Jobs and service capacity |
| R | Route constructor | Stops and travel costs |
| L | Local improvement | An existing feasible solution |
| D | Diagnostic probe | Missing or inconsistent constraints |

Initially each method has an individual entrance. Repeated validated scheduling tasks suggest that F and Q are often useful together. Routing tasks suggest F and R. L may be useful after either constructor succeeds, but only when its prerequisite is satisfied. D is useful when the task description is incomplete.

Candidate groups are:

- `G_queue = {F, Q}` under a queue-scheduling context.
- `G_route = {F, R}` under a routing context.
- `G_improve = {L}` with an existing-solution prerequisite; later it may acquire alternative improvement methods.

F is a member of two groups. A mixed task may call both entrances. F must not contribute twice to the same observation simply because it is reached by two paths. L must not be treated as applicable merely because a constructor has been discovered. D should remain reachable even if incomplete tasks are uncommon.

The group proposals can be tested against individual addressing, an optimized multi-key index, and a fixed expert-designed grouping. The example is illustrative; no real method performance is inferred.

## 7. In-place group growth

Group intelligence can be represented as an evolving association rather than as a copy of every member's knowledge. The member retains its identity, evidence provenance, local comparison semantics and revision history.

A local group proposal may originate from a member, a caller, an accumulator, a monitor, or an optional MET plugin. It should contain a purpose, context, supporting residuals, estimated cost and an affected scope. The proposal is not itself permission to publish a structural change.

Candidate operations include:

| Operation | Intended improvement |
|---|---|
| CREATE / JOIN | Establish a useful shared entrance or add a member |
| LEAVE / RETIRE | Remove an obsolete or costly association |
| SPLIT | Separate contexts with different response needs |
| MERGE | Combine redundant entrances when semantics permit |
| REWEIGHT | Adjust routing priority, not underlying evidence truth |
| REFINE | Narrow an entrance or add a conditional sub-group |

Publication follows [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md): versioned Growth Deltas, validation, atomic publication where dependencies require it, and restoration or rollback. Queries retain their declared snapshots. Retired memberships cannot remain active in a new snapshot. Coverage guarantees and localization certificates must be maintained or explicitly revised.

## 8. Candidate relay data contracts

The following records are optional extension metadata over the existing Group, Discovery Descriptor and Growth Delta contracts. They do not replace normative fields in SPEC-001 through SPEC-004.

| Record | Candidate fields |
|---|---|
| GroupPurpose | group_ref, context_schema, purpose, applicability_predicate, policy_version |
| JointDiscoveryObservation | query_ref, snapshot_id, member_refs, activation_paths, outcome_refs, resource_usage |
| GroupResidual | residual_ref, group_ref, kind, affected_context, evidence_refs |
| GroupProposal | proposal_id, base_snapshot_id, purpose_ref, proposed_operations, residual_refs, budget_ref |
| GroupEvaluation | proposal_ref, baseline_ref, dataset_ref, quality_metrics, cost_metrics, coverage_status, decision |

A GroupProposal is translated into a SPEC-004 GrowthDelta or DeltaBundle only after checking dependencies and expected revisions. A GroupEvaluation can be linked to a Validation Report. The exact schema and serialization remain open for conformance review.

Group-level summaries must retain sufficient provenance to audit member contributions. Lossy aggregation must declare its semantics; it cannot be advertised as exact member-level evidence.

## 9. Residual-driven collective learning

A group can improve because of failures as well as successes.

| Residual | Possible structural response |
|---|---|
| Useful member omitted | Add an entrance or widen coverage |
| Excess irrelevant activation | Refine context or split group |
| Repeated duplicate traversal | Deduplicate paths or restructure entrances |
| Missing complementary capability | Propose a new relational association |
| Rare candidate suppressed | Restore fallback reachability |
| Group maintenance dominates savings | Simplify, retire or revert |
| Context drift | Revalidate membership and routing policy |

The following pseudocode describes a bounded learning loop, not an implemented API:

```python
for window in bounded_observation_windows:
    observations = collect_validated_discovery_outcomes(window)
    residuals = localize_group_residuals(observations)
    proposals = propose_group_changes(residuals, budget=learning_budget)
    for proposal in proposals:
        shadow = stage_delta(proposal, base_snapshot=current_snapshot())
        report = evaluate_against_baselines(shadow, held_out_tasks)
        if report.passes_quality_cost_coverage_and_policy_gates():
            commit_if_revision_matches(shadow)
        else:
            discard(shadow)
    monitor_committed_changes_and_restore_if_required()
```

Learning and serving budgets are separate. A failed proposal is archived as evidence rather than repeatedly retried without new information. Stale proposals must be rebased and revalidated or rejected. A group must not gain priority merely because its own policy generated more activation logs.

## 10. Measuring collective value

Group calling can reduce caller-side addressing while increasing internal propagation. [EX-003](../examples/EX-003-Individual-versus-Group-Calling.md) illustrates this distinction. An evaluation must count both sides.

For a workload W and a candidate group change g, one possible decision metric is:

`J(g; W) = delta_U - lambda * delta_C - mu * delta_M`

Here each delta is candidate minus baseline: U is validated task utility, C is serving cost, and M is amortized maintenance cost. The weights convert these quantities to comparable decision units and must be declared before evaluation. This scalar is optional; a Pareto comparison may be more informative.

Quality, coverage, authorization and maximum resource usage remain hard gates when required. A positive J cannot compensate for a prohibited loss of recall or an unauthorized action.

Record logical calls, unique member activations, duplicate attempts, propagation edges, comparisons, bytes moved, wall-clock latency, memory footprint, update cost, and learning cost. Report P50/P95/P99 latency where the sample supports it. Distinguish measured physical cost from simulated event counts.

For illustration, two independent entrances may cost two caller operations per task; a shared entrance may cost one. Across 100 tasks that saves 100 caller operations, but if each group call adds two propagation operations, the system incurs 200 additional propagation operations. The net benefit depends on actual operation costs and scheduling. No speedup follows from the caller count alone.

## 11. Collective discoverability and MET

MET can learn grouping methods rather than only group memberships. Examples include selecting a clustering criterion, learning a context predicate, choosing a hierarchy depth, selecting an echo policy, or deciding when individual calling is preferable.

This yields two nested but bounded learning loops:

- Object-level learning improves a particular group's entrance and membership.
- Method-level learning improves the procedure that proposes and evaluates groups.

The second loop should be tested on unseen groups and tasks, not merely on the same workload used to select the grouping procedure. Recursion must have explicit budgets and termination conditions. A simpler fixed policy remains a valid fallback.

This extends [EXT-002](EXT-002-Mountain-Echo-Search-for-Method-Learning.md): methods can be discovered as complementary sets or competing alternatives, and the methods of discovering those sets can themselves become searchable Method IRs.

![Triple co-evolution](../figures/Fig-007-Triple-Co-Evolution.png)

*Figure 7. Knowledge, search structures and search methods can evolve together while retaining independently testable responsibilities.*

## 12. Collective readiness without speculative evidence

A group may prepare an entrance for a predicted future workload, cache a bounded routing plan, or propose a complementary method association before the next task arrives. This is anticipatory structural preparation, not a successful future match.

Such preparation should carry an expiry, a resource budget, a predicted context and a validation plan. Unused preparation incurs cost. A prediction that fails should generate a residual, not be rewritten as a success. The next extension, [EXT-004](EXT-004-Search-Structures-That-Prepare-for-the-Future.md), explores this boundary further.

## 13. Failure modes and safeguards

Group growth introduces a new control plane. Popular groups may monopolize budgets; overlapping groups may create activation storms; a learned entrance may conceal rare alternatives; correlated echoes may inflate confidence. A malicious or faulty member may attempt to increase its visibility without increasing usefulness.

Safeguards include bounded fan-out and hop counts, per-query deduplication, independent evidence validation, context-specific admission, explicit fallback entrances, versioned membership, cancellation fencing, and held-out evaluation. Group proposals and proactive signals must respect access and subscription policy. Silence, non-activation and budget exhaustion must not be interpreted as negative evidence.

An exhaustive completion claim is valid only within its declared traversal scope and localization guarantees. Exact global ranking requires accounting for unseen candidates, as discussed in SPEC-003.

## 14. Falsifiable hypotheses

| ID | Hypothesis | Evidence against it |
|---|---|---|
| CD-H1 | Learned shared entrances reduce caller coordination at matched coverage | No reduction after accounting for routing setup |
| CD-H2 | Contextual groups reduce irrelevant activation compared with fixed groups | Equal or greater irrelevant activation on held-out tasks |
| CD-H3 | Complementary grouping improves discovery of useful method sets | No improvement in validated set utility at equal budget |
| CD-H4 | Local group updates reduce maintenance cost under incremental growth | Rebuild or conventional update is equally cheap or cheaper |
| CD-H5 | Residual-driven split/merge improves net utility under drift | Gains vanish after maintenance and learning costs |
| CD-H6 | Learned grouping methods transfer across task families | No benefit over fixed or independently tuned policies |

These hypotheses are proposals. None is established by the worked example.

## 15. Validation roadmap

Start with synthetic IRs and explicit group entrances. Reuse the same comparator, observations, snapshots, evidence semantics and quality targets for all variants.

Compare exhaustive matching, optimized inverted-index retrieval with batched calls, individual MES, fixed-group MES, and adaptive-group MES. Add a graph or nearest-neighbor baseline when its representation and quality target are appropriate. Tune baselines fairly and account for index construction and maintenance.

Suggested stages:

1. Verify equivalence of complete evidence across addressing modes, including overlapping groups and cycles.
2. Sweep group size, overlap, selectivity, update rate and workload skew; measure serving and maintenance costs.
3. Learn context-dependent memberships from training outcomes; freeze the policy and evaluate held-out tasks, including rare contexts.
4. Introduce drift and compare adaptation with fixed groups and periodic rebuilding; measure recovery time and rollback cost.
5. Test complementary method discovery using validated downstream outcomes; ablate group learning, individual descriptor learning and method-level learning separately.

Use reproducible seeds, published workload generators, repeated trials and uncertainty intervals where appropriate. Report negative results and unresolved residuals. No biological inference follows from these engineering experiments alone.

## 16. Explicit leftovers and Collective Learning invitation

Open questions include how to discover useful co-memberships without expensive global search; how to distinguish complementary value from accidental co-occurrence; how to maintain coverage during concurrent group updates; how to allocate budgets across competing groups; and how to transfer grouping methods without overfitting to a particular workload.

The biological question remains separate: do shared sensory or associative triggers support a functional analogue of learned collective discoverability, and under what conditions? Comparative neuroscience and animal behavior evidence would be required. This extension does not supply a literature review or an evolutionary demonstration.

Researchers in database indexing, graph systems, distributed computing, associative memory, neuromorphic engineering and method learning are invited to test one bounded Delta rather than adopt the whole framework. A conventional implementation that achieves the same semantics at lower cost is a valuable relay result.

## 17. Closing principle

> Let knowledge learn how to be found. Let relationships learn when knowledge should be found together. Let evidence and resource constraints decide which relationships deserve to grow.

Collective Discoverability Intelligence makes the discovery relationship itself a candidate learning object. The goal is not to activate more mountains, but to learn which mountains should respond together and which should remain silent.

## Related documents

- [MES-003 — Calling, Echoing, Grouping and Granularity](../papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md)
- [MES-004 — When Passive Pieces Come Alive](../papers/MES-004-When-Passive-Pieces-Come-Alive.md)
- [MES-005 — Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
- [SPEC-002 — Calling-Echo and Grouping Interfaces](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md)
- [SPEC-003 — Variable Granularity Localization](../specs/SPEC-003-Variable-Granularity-Localization.md)
- [SPEC-004 — In-Place Growth and Discoverability](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md)
- [EX-003 — Individual versus Group Calling](../examples/EX-003-Individual-versus-Group-Calling.md)
- [EX-004 — A Method That Learns to Be Found](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md)
- [EXT-002 — Mountain-Echo Search for Method Learning](EXT-002-Mountain-Echo-Search-for-Method-Learning.md)
