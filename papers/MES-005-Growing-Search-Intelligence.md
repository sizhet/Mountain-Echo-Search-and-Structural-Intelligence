# MES-005 — Growing Search Intelligence

## Knowledge, Search Structures, and Search Methods Growing Together

**Research program:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Open research proposal; engineering and biological claims remain subject to independent validation.

## Abstract

A search system normally grows by acquiring more searchable information. Mountain-Echo Search (MES) asks whether the ability to find that information can grow alongside it. A knowledge object may acquire new associations, improve its response to a call, participate in shared triggering, and prepare useful structures for future queries. Meanwhile, the search system may learn better ways to call, align, aggregate, and decide. This paper proposes a three-way co-evolution of knowledge, search structures, and search methods, driven by residuals and bounded by validation and resource constraints. Brain-inspired locality and incremental growth motivate the design without requiring a claim that biological brains implement the proposed algorithm. The aim is a small, extensible computational skeleton that invites independent engineering experiments and Collective Learning.

## 1. A library that learns how to be searched

Imagine a library that acquires a thousand books every year. Its collection grows. But does its intelligence grow?

If every new book merely occupies another shelf, the answer is not necessarily yes. A larger collection can even make discovery harder. A conventional library can improve its catalog, and a digital library can update its indexes and ranking methods. These are already forms of search adaptation.

Now imagine that each book also maintains information about when it is useful, which other books complement it, and which previous searches failed to discover it. A book need not literally think: a small computational component associated with it can maintain this information. The library can learn not only what it contains but also how its contents should become available to a future search.

This is the central question of growing search intelligence:

> Can the growth of knowledge also become the growth of its discoverability and of the methods used to discover it?

The mountain-echo metaphor makes this distinction intuitive. New mountains appear. Paths and shared calling entrances develop among mountains. Mountains improve their responses. The caller learns which calls to make, at what granularity, and when enough evidence has returned. All three can change.

## 2. Three kinds of growth

![Knowledge, search structure, and search method co-evolution](../figures/Fig-007-Triple-Co-Evolution.png)

*Figure 7. Proposed co-evolution loop. Residuals suggest changes; validation determines whether they should be retained.*

| Growth dimension | What changes? | Simple example |
|---|---|---|
| Knowledge | IR objects, perspectives, relationships, contextual evidence | A newly recognized animal is added to memory. |
| Search structure | Links, groups, addressing routes, local accumulators | Similar ear shapes gain a shared calling entrance. |
| Search method | Alignment, call selection, granularity, aggregation and stopping policies | A caller learns that tail shape is more discriminative in a particular scene. |

These dimensions are separable. A new knowledge object need not trigger a method update. A new calling method may operate on unchanged knowledge. A new group may improve access without changing the meaning of any member.

Co-evolution means that changes in one dimension can generate useful opportunities or residuals in another. It does not mean that every query must modify all three dimensions.

## 3. Brain-inspired thinking: growth without rebuilding everything

A familiar programming approach is to collect records, construct an index, and periodically rebuild it. This is often effective. But the DBM perspective encourages us to temporarily question the convenience of global rebuilding, centralized coordination, and unrestricted movement of information.

**Brain-inspired design constraint:** Suppose a new experience must be integrated mainly through local changes, while previously acquired knowledge remains available. What kind of search structure would we design?

One possible answer is an IR object with local perspective nodes, each able to join existing association neighborhoods or propose new ones. A new experience can contribute a small structural delta rather than require a complete reorganization.

In-place computation here means computation associated with the logical knowledge or evidence location. It does not require a particular processor, physical memory layout, or neuromorphic device. Communication and coordination still have costs. The engineering question is whether moving some computation closer to its associated state produces measurable benefits.

Biological learning involves multiple local and nonlocal mechanisms. The proposed constraint is a source of algorithmic ideas, not a comprehensive description of brain plasticity. We should not mistake a useful digital implementation for evidence of a biological mechanism.

## 4. Growing knowledge: from experience to searchable structure

Consider an animal recognition system. It already contains IR objects for a cat, a dog, and a fox. A new observation is eventually verified as a wolf.

The system may add a wolf IR with perspectives for ear shape, body shape, tail, gait, and sound. Each perspective is connected to appropriate value neighborhoods, rather than to every node with the same perspective name. Composite perspectives, such as relationships between body shape and gait, can also be represented.

This insertion has two distinct effects: the system knows about a wolf, and future calls may now activate the wolf through existing or newly created associations.

A provisional recognition must not automatically become permanent knowledge. A mistaken identification could contaminate future searches. New observations may therefore be retained as provisional objects with provenance, confidence, and a validation status. Duplicate objects, contradictory evidence, and uncertain perspective alignment remain explicit residuals.

The Brain Servo BU introduced in MES-002 is a conceptual role for maintaining and integrating these structures. It need not be a central service or a literal brain component. Its responsibilities may be distributed among knowledge objects and local maintenance processes.

## 5. Growing search structures: learning how to be found

A knowledge object may initially have only a few links. Repeated search experience can reveal that these links are too broad, too narrow, or missing important contexts.

For example, a shared call for pointed ears may activate many irrelevant animals. The system could propose a finer value neighborhood, a composite perspective, or a contextual gate. Conversely, two overly narrow groups might be merged if their distinction has little retrieval value.

Candidate structural changes include adding or weakening links, splitting or merging neighborhoods, creating overlapping groups, adding shortcuts, refining local differential trees, and retiring stale associations. These changes are optional and may coexist. A logical chain does not require a physical linear traversal; a group does not imply constant total activation cost.

A per-perspective differential tree is particularly useful when a call must select a variable-resolution neighborhood. The caller can start coarse and refine only when necessary. However, a tree is not mandatory. A bucket, graph, direct mapping, or learned routing component may be more suitable in a different scene.

**Computational opportunity:** Instead of treating the index as a separate artifact that must always be maintained externally, allow knowledge-associated components to propose and maintain some of their own discoverability structures. External indexes and local structures may coexist.

This is an architectural choice, not a claim that existing dynamic indexes cannot support incremental growth.

## 6. Growing search methods: learning how to call and listen

A search method is more than a distance function. It includes the selection and order of perspectives, addressing strategy, alignment method, granularity, response policy, evidence combination, verification, and stopping conditions.

A caller may learn that a distinctive sound is a better initial call than a common body shape. An echo component may learn to suppress redundant evidence. A decision component may learn to wait when an unresolved perspective is likely to reverse the ranking.

These are changes to methods, not merely additions to the knowledge collection.

The Method Evolution and Transfer (MET) research direction provides a candidate interface for learning such methods. A method unit may record its applicability conditions, operations, resource costs, evidence of success, failure cases, and version. A method can be retrieved, adapted, evaluated, and transferred to another scene when its applicability is supported.

For example, a method for recognizing a melody from relative intervals might inspire a method for recognizing a sequence of actions despite changes in absolute timing. The transferable component is the structural treatment of relative sequence, not an assumption that music and actions are equivalent.

MET is optional. A fixed rule-based caller is sufficient for an initial MES implementation. Learned alignment and control policies should be compared with simple baselines before their additional complexity is justified.

## 7. Residuals connect the three growth dimensions

A residual is an explicit unresolved discrepancy, missing condition, unexpected cost, or failure of the current model. It is not necessarily a numeric error.

| Observed residual | Possible knowledge delta | Possible structure or method delta |
|---|---|---|
| Correct object absent from candidates | Add verified missing perspective | Repair routing or broaden the call |
| Too many irrelevant echoes | Refine contextual descriptions | Split group or improve selectivity |
| Correct candidate loses ranking | Correct unreliable evidence | Revise alignment or scoring |
| Early decision is wrong | Record counterexample | Tighten stopping or activate a decisive perspective |
| Query succeeds but costs too much | No knowledge change needed | Add shortcut, share calls, or change call order |
| New context invalidates old associations | Record applicability boundary | Decay or gate obsolete links |

The same residual can have several explanations. A missed candidate might be caused by missing knowledge, poor localization, or an inappropriate search policy. Localization of the failure should precede permanent modification.

Residuals also provide a natural bridge to Constrained Delta Evolution (CDE). A proposed change can be represented as a bounded, reversible delta over a versioned state. Candidate changes can be evaluated independently or in combination. The initial system need not implement the full CDE framework.

## 8. A small growth loop

The following pseudocode illustrates one possible implementation. It is deliberately independent of any particular graph store, runtime, or learning model.

```text
state = {knowledge, search_structure, search_methods, version}

on_query(query):
    snapshot = read_consistent_version(state)
    result, trace = mountain_echo_search(query, snapshot)
    outcome = verify_when_evidence_is_available(result, query)
    residuals = localize_residuals(trace, outcome)
    record(trace, outcome, residuals)
    return result

on_growth_cycle(resource_budget):
    base = read_consistent_version(state)
    proposals = propose_bounded_deltas(base, recorded_residuals)
    for delta in select_within_budget(proposals, resource_budget):
        candidate = apply_to_isolated_snapshot(base, delta)
        report = validate(candidate, base, held_out_and_regression_cases)
        if report.satisfies_acceptance_contract:
            commit_if_version_matches(base.version, candidate)
            base = read_consistent_version(state)
        else:
            retain_failure_evidence(delta, report)
```

A stale commit must be rejected or re-evaluated against the new state. Query-specific accumulators must be isolated and expired; duplicate echoes must not inflate evidence. Missing responses remain unknown unless a verified coverage contract makes absence informative.

Growth should be bounded by maintenance time, storage, communication, activation, and validation budgets. A failed delta is still useful evidence for future method learning. Rollback must be possible when a previously accepted change later proves harmful.

This pseudocode is a proposed contract, not executed software.

## 9. An illustrative co-evolution episode

Suppose a query contains pointed ears and a long tail. The correct object is a fox, but the system initially returns a dog. Investigation reveals that a coarse ear neighborhood activated both objects, while a distinctive tail perspective was not called.

Three different improvements might be proposed:

1. Knowledge: add a verified description of the fox's tail and its contextual variability.
2. Structure: create a more selective tail neighborhood with appropriate links to fox-like objects.
3. Method: call the tail perspective when the first two candidates remain close in score.

The system should test each change separately, then test combinations. Perhaps the method change alone is sufficient. Perhaps a new group improves recall but increases memory costs. Perhaps the combined change is effective only for a particular class of observations.

The objective is not maximum structural growth. It is useful growth under constraints. A smaller, better organized structure may be more intelligent for a given task than a larger one.

## 10. Preparing for future computation

MES-004 introduced the idea of passive pieces coming alive. Growing search intelligence extends that idea across time.

A knowledge object may discover that it is frequently needed together with another object. It may propose a shared trigger before the next query arrives. A method unit may record the situations in which it is useful and improve its discovery descriptor. A caller may cache a verified routing strategy for recurring situations.

This is anticipatory structural intelligence in a limited computational sense: present experience is used to prepare potentially useful future computation. It does not imply foresight, consciousness, or guaranteed knowledge of future queries.

Preparation can be wrong. Workloads change, groups become stale, and speculative structures consume resources. Anticipatory changes should therefore have a cost budget, an expiration or review policy, and evidence of expected usefulness. Compare preparation cost with realized future benefit, including cases where prepared structures are never used.

## 11. Optional SI relay interfaces

| Research direction | Candidate role in MES | Boundary |
|---|---|---|
| MET | Learn and transfer calling, alignment, and echo methods | Not required for fixed-policy search |
| CDE | Generate, evaluate, and reverse structural deltas | Not required for simple incremental insertion |
| Scoring Tree | Organize evidence and competitive scoring | Not the only valid aggregation method |
| SP-READTI | Early recognition, active waiting, decisive residuals | Confidence alone is not a stopping guarantee |
| WE-SIO / OCSRE | Object-associated computation and local state | Logical locality does not guarantee physical locality |
| SIF | Perspective-triggered associative localization as a candidate component | Integration requires explicit interface validation |

The intended architecture is a small kernel with optional capabilities. Each plugin should declare its input/output semantics, resource assumptions, failure behavior, and validation requirements. A plugin should be replaceable without redefining the entire MES concept.

## 12. Engineering validation: does growth pay for itself?

A useful first experiment uses synthetic IR objects with known perspective values and controlled ambiguity. Introduce objects incrementally, replay a query stream, and periodically change its distribution. Use identical recognition semantics and comparable resource budgets across systems.

Compare exhaustive search, an appropriate dynamic tree or nearest-neighbor baseline, an optimized incremental inverted index, and MES with fixed or growing components. Include an inverted-index baseline with adaptive ranking where applicable. Compare fixed MES against knowledge-only, structure-only, method-only, and combined growth. This ablation helps isolate the contribution of each dimension.

Measure recall@k, top-1 accuracy, false early decisions, latency percentiles, total work, messages, memory, update cost, and maintenance cost. Record recovery after distribution shifts and performance on older queries. Separate query latency from background maintenance, but include both in total cost.

A candidate cost accounting model is:

```text
TotalCost = QueryCost + UpdateCost + MaintenanceCost
          + ValidationCost + CommunicationCost
```

Each term must be measured in compatible units or reported separately; latency, bytes, energy, and operations should not be added as if interchangeable. The equation is a reminder to account for hidden work, not a performance theorem.

Pre-register acceptable quality degradation and resource limits before evaluating growth policies. Use held-out queries and multiple random seeds. A growth policy fails its claim if it improves training queries while degrading held-out retrieval, or if its maintenance costs erase its search benefits under the intended workload.

No benchmark results are asserted in this paper.

## 13. Open residuals and biological questions

Several problems remain open: how perspective identities are initially established; how association neighborhoods bootstrap without circular dependence on search; how local maintenance avoids global inconsistency; how overlapping groups avoid activation storms; how correlated evidence is deduplicated; how forgetting preserves rare but important knowledge; and how methods are transferred without importing inappropriate assumptions.

The biological question is independent. Could local associative plasticity, shared triggering, selective activation, and recurrent evidence integration support a functional analogue of the proposed growth loop? What observations would distinguish this from alternative accounts of recognition and memory? Comparative and experimental neuroscience evidence is needed. An engineering simulation cannot establish evolutionary origin or neural implementation.

The next paper, [MES-006](MES-006-From-Danger-Triggering-to-Generalized-Search.md), explores the possible relationship between survival-driven triggering and generalized associative search.

## 14. Collective Learning invitation

A contributor does not need to implement all three growth dimensions. A database engineer could test incremental neighborhood maintenance against a mature index. A method-learning researcher could test adaptive call ordering. A hardware researcher could measure the communication costs of local evidence aggregation. A neuroscientist could identify observations that constrain or contradict the proposed functional analogy.

Negative results are valuable. If an optimized conventional index achieves the same semantics and costs, that clarifies the architectural distinction. If a growth policy fails under changing workloads, its failure boundary becomes a reusable research contribution.

Suggested relay artifacts include a reproducible workload, baseline configuration, measured resource costs, a counterexample, a bounded structural delta, or an independently tested method unit. Report the assumptions and residuals as well as the successful results.

## 15. Conclusion

Mountain-Echo Search begins with a simple question: can related knowledge respond to a call rather than always wait to be visited? Growing Search Intelligence asks the next question: can the knowledge, the structures through which it responds, and the methods that organize the interaction improve together?

The proposed answer is a testable architectural direction, not a demonstrated advantage. Local growth, shared triggering, method learning, and anticipatory preparation are optional capabilities whose value depends on the scene, workload, and resource constraints.

> Let knowledge grow. Let its discoverability grow. Let the methods of discovery grow with it.

## Companion documents

- [MES-002 — The Mountain-Echo Search Skeleton](MES-002-The-Mountain-Echo-Search-Skeleton.md)
- [MES-003 — Calling, Echoing, Grouping, and Granularity](MES-003-Calling-Echoing-Grouping-and-Granularity.md)
- [MES-004 — When Passive Pieces Come Alive](MES-004-When-Passive-Pieces-Come-Alive.md)
- [SPEC-004 — In-Place Growth and Discoverability](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md)
- [EX-004 — A Method That Learns to Be Found](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md)
- [EXT-002 — Mountain-Echo Search for Method Learning](../extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md)
- [EXT-004 — Search Structures That Prepare for the Future](../extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)
- [Relay Invitation](../RELAY-INVITATION.md)

*Companion links and figure references follow the planned v0.1.0 repository layout and may remain unresolved until the corresponding assets are added.*
