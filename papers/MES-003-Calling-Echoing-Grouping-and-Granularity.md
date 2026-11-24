# MES-003 — Calling, Echoing, Grouping, and Granularity

**Mountain-Echo Search and Structural Intelligence (MES-SI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Open computational proposal; experimental validation pending

## Abstract

Imagine calling toward a mountain range. Must we call each mountain separately? Could several mountains share an entrance through which one call reaches them all? Must every mountain answer individually, or could a group organize its own response? These questions expose independent degrees of freedom in Mountain-Echo Search (MES). This paper separates calling, echoing, grouping, alignment, and granularity from their physical implementations. It introduces optional per-perspective differential trees, adaptive alignment through Method Evolution and Transfer (MET), and resource-bounded evidence accumulation. Brain functions and brain-inspired constraints serve as generators of alternative computational designs, not as proof that the biological brain implements MES. The goal is a small, extensible search skeleton whose calling and echoing structures can evolve together.

## 1. One call, many mountains

Suppose we see an unfamiliar animal with pointed ears, a long tail, and reddish fur. Each observation is a perspective on the animal. A conventional search system might retrieve a posting list for each feature and merge the lists. MES asks whether associated knowledge nodes could instead receive a call and contribute evidence at their owning knowledge structures.

The question is not merely how to accelerate a lookup. It is how to organize the participants in the lookup. A call may address one node, several nodes, or a shared entrance to a group. A response may be produced by one node or by a group. Neither choice should be fixed prematurely.

The basic skeleton is introduced in [MES-002](MES-002-The-Mountain-Echo-Search-Skeleton.md). Here we open its implementation degrees of freedom.

## 2. Calling and Echo Implementation Neutrality Principle

**Define the meaning of a call and its evidence-bearing response without prescribing a single topology, dispatch mechanism, grouping policy, or execution schedule.**

A logical call expresses a request for relevant evidence under a perspective and a matching policy. It does not imply a physical broadcast, a sequential traversal, or a particular neural mechanism.

Four calling modes are useful starting points:

| Mode | Logical organization | Possible implementation |
|---|---|---|
| Individual | One explicitly addressed target at a time | Direct lookup or message |
| Parallel individual | Several explicitly addressed targets | Concurrent requests or vectorized dispatch |
| Group | One shared logical address for multiple targets | Subscription, bucket, multicast, shared trigger |
| Hierarchical group | A shared entrance with subordinate groups | Tree, routing graph, nested buckets |

Parallel individual calling and group calling are not equivalent. The former may require the caller to enumerate recipients; the latter can delegate membership and routing to the receiving structure. Either can execute serially or concurrently at the physical level.

![Individual and group calling](../figures/Fig-004-Individual-and-Group-Calling.png)

*Figure 4. Individual addressing and shared triggering are alternative logical organizations, not claims about physical complexity.*

A shared entrance may compress the caller's addressing work. It does not eliminate recipient processing, communication, or contention. A group of one million members is not automatically an O(1) search.

### Brain-inspired question

Could a learned sensory cue activate a collection of associated memory structures without a central controller enumerating them? Shared neural pathways and distributed activation motivate this question, but the existence and organization of MES-like groups in biological brains remain open.

## 3. Echoing is an independent design dimension

An echo is evidence relevant to a particular query. It need not be a raw copy of the responding knowledge object.

| Calling | Individual echo | Group echo |
|---|---|---|
| Individual | Direct node response | A contacted node delegates to a group |
| Group | Members respond independently | Group filters or summarizes member evidence |

A group may forward all responses, select a bounded subset, or return a summary with a route for refinement. A summary must state what it represents: for example, the best observed member, an upper bound on possible member scores, or a distribution of evidence. These meanings are not interchangeable.

A minimal echo includes query identity, source node, owning IR, perspective, evidence identity, polarity, match strength, reliability, and provenance. Group echoes additionally identify their coverage and aggregation policy. Unknown coverage must be explicit.

No echo is not automatically negative evidence. A node may not have been reached, may be suppressed by a budget, or may lack the relevant observation. Negative evidence requires a defined contradiction under the applicable matching policy.

## 4. Grouping as a learnable structure

Groups can be based on perspective identity, value neighborhoods, recurring combinations, shared applicability conditions, or observed co-activation. They need not partition the knowledge base into disjoint classes.

A knowledge node may belong to several overlapping groups. A group may contain other groups. Membership may change as knowledge grows. A newly learned animal can join existing neighborhoods without requiring every existing animal to be reprocessed, provided the chosen index and update policy support local insertion.

Consider a pointed-ear group. It may contain cats, foxes, and other animals. A narrower group may represent a particular ear shape. Another group may combine ear shape with tail shape. These groups support different calls and should not be confused with final object identities.

Grouping is itself a computational investment. It consumes memory, update work, and routing resources. Useful grouping should be judged by its contribution to recognition quality and lifecycle cost, not simply by how many links it creates.

This opens **Collective Discoverability Intelligence**: knowledge structures can improve how they are discovered together. It is a proposed computational capability, not a claim of subjective awareness.

## 5. Perspective identity is not value alignment

Two nodes may describe the same perspective while having very different values. An elephant's ear and a fox's ear both concern ears. Calling every ear-related node may produce excessive activation.

Separate three operations:

1. Identify the relevant perspective or compatible perspective family.
2. Localize a neighborhood of plausible values within that perspective.
3. Activate associated knowledge nodes and collect evidence.

The first operation is a meta-localization problem. How does a new sensory representation find the appropriate perspective network? An explicit perspective identifier is a practical MVP assumption, not a complete solution to learned perspective discovery. Ambiguous or incompatible representations may require multiple candidate mappings and validation.

The second operation can use exact keys, buckets, metric indexes, differential trees, or learned alignment. The third uses the selected calling and echoing interfaces.

## 6. Optional per-perspective differential trees

If resources permit, a perspective may maintain a differential tree that progressively distinguishes values. For ear shape, a coarse split might separate rounded from pointed shapes; finer branches could distinguish proportions or contours. The split criteria are illustrative and need not be universal.

![Differential localization](../figures/Fig-003-Differential-Localization.png)

*Figure 3. A differential localization structure may expose both coarse groups and fine-grained neighborhoods as callable targets.*

A differential tree is not mandatory, nor must it be a strict binary tree. Overlapping buckets, sparse graphs, multiple roots, or alternative localizers may better serve particular perspectives. A logical association chain also need not be traversed as a physical linked list: a long serial chain can impose unacceptable latency.

The tree can serve as a variable-granularity control plane. Calling an internal node may activate a broad neighborhood; calling a leaf may activate a narrower one. Boundary uncertainty can justify multiple branches. A missed candidate can trigger backtracking or expansion.

**Local alignment need not be completed before global recognition.** A coarse ear-shape match may be sufficient when tail, motion, and sound evidence jointly distinguish the animal. Conversely, a close competition may justify finer ear-shape localization.

Coarse evidence must be labeled as coarse. Refinement should replace or update the corresponding evidence contribution rather than count the same observation twice.

## 7. Granularity is a decision, not a constant

Imagine hearing the opening notes of a familiar song. Relative pitch may initially activate many songs. A few more notes or a rhythm pattern may make further refinement unnecessary. If several songs remain plausible, a more detailed sequence comparison becomes valuable.

A granularity controller may consider:

- Current candidate competition and unresolved contradictions.
- Discriminative value of the next observation or refinement.
- Estimated fan-out, latency, energy, and communication cost.
- Risk of losing the correct candidate through premature narrowing.
- Subject goals and the cost of an incorrect or delayed decision.

The controller can broaden, narrow, switch perspectives, wait for additional input, or request structural verification. It should preserve an explicit account of unvisited or unresolved alternatives when coverage matters.

An illustrative policy chooses the next action by estimated reduction in decision risk per unit cost. This is a heuristic, not a proven optimal policy. Its estimates must be calibrated against observed outcomes.

## 8. MET and other optional structural intelligence plugins

Method Evolution and Transfer (MET) offers a research direction for learning alignment and localization methods rather than relying exclusively on a fixed distance function.

For example, a musical perspective may learn that relative intervals are useful under transposition, while another task requires absolute pitch. A visual perspective may learn when contour, scale normalization, or relational geometry is appropriate. The method itself has applicability conditions, evidence, costs, and failure cases.

| Optional component | Role in MES |
|---|---|
| Differential tree | Local value localization and refinement |
| MET | Learn and select alignment, grouping, and calling methods |
| Scoring Tree | Organize multi-perspective evidence and competition |
| SP-READTI | Early response, active waiting, and residual-directed inquiry |
| CDE | Explore and validate changes to search structures and policies |

These are interfaces for Relay, not mandatory dependencies. A minimal MES implementation can use explicit perspective IDs, simple buckets, and deterministic scoring. Learned methods should be evaluated on held-out queries, including failures and distribution shifts; a learned alignment is not automatically a correct alignment.

## 9. In-place evidence accumulation

A brain-inspired design exercise is to temporarily prohibit a central engine from collecting every raw posting and merging every list. Can the knowledge structures perform some of that work themselves?

An owning IR can maintain a query-scoped accumulator. For independent, deduplicated perspective contributions, an illustrative score is:

```
score(IR, q) = sum(weight[p] * evidence[IR, q, p] for p in observed_perspectives)
```

This is a simple scoring example, not a universal evidence calculus. Correlated observations, composite perspectives, and contradictory evidence may require richer aggregation. Scores are not probabilities unless calibrated as such.

The merge operation has not disappeared mathematically. Its placement and coordination have changed. Local accumulation may reduce raw-data movement, but it introduces query-state management, message delivery, deduplication, and candidate selection costs.

![Echo accumulation and early recognition](../figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

*Figure 5. Evidence may accumulate asynchronously; a threshold crossing alone is not sufficient to establish a reliable winner.*

In-place computing is relative to the chosen storage and execution architecture. An object-local software accumulator does not necessarily imply physical near-memory computing. Both are legitimate experimental variants.

## 10. A small executable-design sketch

The following pseudocode illustrates interfaces rather than a prescribed runtime. It has not been executed.

```text
search(query, budget, snapshot):
    q = new_query_context(query, snapshot, budget)
    frontier = propose_perspective_calls(query)
    while budget_remaining(q) and not deadline_reached(q):
        if frontier is not empty:
            action = choose_call_or_refinement(frontier, q)
            dispatch(action, q)  # individual or shared address
        for echo in receive_available_echoes(q):
            if valid_for_query_and_snapshot(echo, q):
                update_owner_accumulator(echo)  # idempotent update
        candidates = read_candidate_summaries(q)
        decision = assess(candidates, coverage(q), unresolved(q))
        if decision.is_validated:
            return finalize(q, decision)
        frontier = update_frontier(frontier, decision.residuals)
        if no_pending_work(q, frontier):
            break
    return finalize(q, best_supported_or_abstain(q))
```

Dispatch and receive operations must respect deadlines and budgets. Implementations need query isolation, bounded propagation, cycle handling, cancellation, and cleanup of temporary accumulators. Group membership and alignment policy should be versioned or governed by a documented consistency model so that concurrent growth does not silently alter query semantics.

Early recognition requires more than a high score: structural consistency, missing evidence, and plausible unactivated competitors must be considered. Where safe bounds are unavailable, early stopping is an empirical risk-controlled heuristic rather than a guaranteed exact result.

## 11. Calling and echoing can co-evolve

The first implementation is not the final mountain range. Calling Intelligence concerns which perspectives, groups, and granularities to activate. Echo Intelligence concerns what to return, how to filter or combine evidence, and how to help future discovery.

A recurring high-fan-out call may motivate a finer neighborhood. Frequent missed matches may motivate overlapping groups or broader alignment. Repeated useful co-activation may motivate a shared entrance. Excessive redundant echoes may motivate local summarization. Each change should be proposed, evaluated, and retained or reverted according to evidence and resource cost.

This is a three-way interaction between knowledge, search structure, and search method. See [MES-005](MES-005-Growing-Search-Intelligence.md). The active role of knowledge is developed further in [MES-004](MES-004-When-Passive-Pieces-Come-Alive.md).

## 12. Engineering validation and fair comparison

Start with a synthetic IR collection where relevant candidates and matching semantics are known. Compare exhaustive scoring, an optimized inverted index, a suitable differential or nearest-neighbor index, and MES variants. Hold representation, evidence rules, and target quality constant where possible.

| Experiment | Main question |
|---|---|
| Individual vs parallel individual vs group | Does shared addressing reduce dispatch work or latency? |
| Flat vs hierarchical groups | When does hierarchy reduce work, and when does it add overhead? |
| Fixed vs adaptive granularity | Can refinement preserve recall while reducing work? |
| Central vs owner-local aggregation | How do communication, state, and coordination costs change? |
| Fixed vs learned alignment | Does learning improve held-out recognition under comparable budgets? |
| Static vs growing groups | Does incremental adaptation pay for its maintenance cost? |

Measure recall@k, decision error and abstention, P50/P95/P99 latency, total node visits, messages and bytes, peak memory, insertion cost, and maintenance cost. Distinguish total work from critical-path latency. Include skewed groups, overlapping memberships, noisy input, missing perspectives, concurrent queries, and adversarially ambiguous cases. Report hardware and concurrency settings, seeds, and uncertainty across repeated runs.

An optimized inverted index may already implement many of these mechanisms or outperform MES. A null or negative result is useful evidence for localization of the actual research Delta. No speedup is claimed here.

## 13. Open biological and computational questions

Brain-inspired constraints can expand the design space: limited energy, local processing, incomplete observations, asynchronous activity, and incremental learning encourage alternatives to familiar centralized programming patterns. They are design prompts, not universal descriptions of the brain. DBM provides a motivating research perspective; it is not a prerequisite for implementing or evaluating MES.

Could shared danger triggers provide an evolutionary starting point for more general associative activation? Could memory structures acquire shared entrances through experience? How might a biological system discover perspective compatibility without explicit identifiers? These remain open questions. [MES-006](MES-006-From-Danger-Triggering-to-Generalized-Search.md) develops competing evolutionary explanations.

A digital implementation can demonstrate computational feasibility without establishing biological plausibility. Biological evidence must be gathered and evaluated independently.

## 14. Collective Learning invitation

A contributor need not implement the entire framework. A single controlled comparison of shared versus individual calling, a better group-update rule, a counterexample to early stopping, or a more effective alignment method can constitute a useful Relay. Preserve the experimental conditions, failures, resource costs, and remaining residuals so that others can build on the result.

Related planned specifications and labs:

- [SPEC-001 — Minimal Mountain-Echo Kernel](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md)
- [SPEC-002 — Calling-Echo and Grouping Interfaces](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md)
- [SPEC-003 — Variable-Granularity Localization](../specs/SPEC-003-Variable-Granularity-Localization.md)
- [EX-003 — Individual versus Group Calling](../examples/EX-003-Individual-versus-Group-Calling.md)
- [Baselines and related work](../research/BASELINES-AND-RELATED-WORK.md)
- [Relay invitation](../RELAY-INVITATION.md)

## Conclusion

The mountain metaphor is useful precisely because it does not dictate how mountains must be called or how they must answer. Individual addressing, shared triggering, local alignment, group response, and variable granularity are independent opportunities for design and learning. Brain-inspired constraints help expose those opportunities; engineering experiments determine their value.

**Let calling structures grow. Let echoing structures grow. Let their relationship grow with knowledge.**

---

*Research status: proposed architecture and hypotheses. Figures and companion documents are repository-relative references intended for the completed release. Formal related-work verification and runtime validation remain pending.*
