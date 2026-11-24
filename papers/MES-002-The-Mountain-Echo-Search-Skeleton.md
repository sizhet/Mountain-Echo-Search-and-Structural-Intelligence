# MES-002 — The Mountain-Echo Search Skeleton

**Mountain-Echo Search and Structural Intelligence (MES-SI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Proposed computational architecture; not experimentally validated

> What if searching knowledge meant calling into a landscape of accumulated knowledge, and allowing relevant knowledge to respond where it already resides?

## 1. From recognition to a computational skeleton

Imagine hearing a few notes of a familiar song or seeing an animal through partially obstructed foliage. Recognition may occur before every detail has been identified. The computational question is how a small, incomplete input can locate relevant candidates among a large accumulation of knowledge.

[MES-001](MES-001-Why-Can-We-Recognize-So-Quickly.md) introduced this question. Here we propose a minimal organization for addressing it: Mountain-Echo Search (MES).

The metaphor is simple. A call is directed toward a mountain or a group of mountains. Relevant structures respond with echoes. Several echoes may support the same candidate, while others may challenge it. The caller need not individually inspect every mountain before receiving useful information.

![The Mountain-Echo metaphor](../figures/Fig-001-The-Mountain-Echo-Metaphor.png)

*Figure 1. Calling and echoing are computational abstractions, not a requirement to simulate acoustic propagation.*

MES is a proposal for organizing candidate localization, evidence computation and incremental knowledge growth. It is neither a claim that the brain implements this exact algorithm nor a claim that existing search algorithms cannot perform these operations.

## 2. A brain-inspired change of viewpoint

Conventional software often begins with a separation: data resides somewhere, and an algorithm retrieves it for computation. This is a useful engineering arrangement, not a universal computational law.

Consider an alternative design exercise inspired by brain functions and the DBM research perspective:

- What if accumulated knowledge could participate directly in computation?
- What if connections formed as knowledge accumulated, rather than through a mandatory global rebuilding operation?
- What if a shared trigger could activate many relevant structures without the caller enumerating them?
- What if useful partial evidence could arrive before all processing finished?

These questions motivate locality, selective activation, asynchronous response and incremental growth. They are design constraints for exploring alternatives, not established biological facts. In-place computation here means computation logically associated with the knowledge or its local execution context; it does not require a particular physical memory technology.

## 3. Two intersecting structures

### 3.1 Vertical: the knowledge IR

A sensory or other input processor converts observations into an intermediate representation (IR). For a first implementation, an IR can be a tree describing an object through parts, properties and relationships.

```text
Animal IR: fox (illustrative)
├── Ear
│   ├── Shape: pointed
│   └── Orientation: upright
├── Tail
│   ├── Shape: bushy
│   └── Relative length: long
└── Body
    └── Shape: slender
```

A song IR might instead contain relative pitch intervals, rhythm patterns and ordered fragments. A method IR might contain problem conditions, constraints, actions and expected outcomes. Trees are a convenient starting point; graphs, sequences and other representations remain admissible.

A Perspective is a way of examining knowledge, such as ear shape or relative pitch interval. A Perspective value is what a particular observation says under that view. Sharing a Perspective does not imply sharing its value.

### 3.2 Horizontal: cross-IR associations

As knowledge accumulates, nodes from different IRs can acquire links based on compatible Perspectives and values. The initial proposal uses Same-Perspective Nodes Cross-Trees Chains. A chain is one possible logical association structure, not a mandatory physical topology.

```text
       Fox IR           Dog IR           Cat IR
          |                |                |
       Ear node         Ear node         Ear node
          +----------------+----------------+
             Shared ear-shape Perspective
          |                |                |
       Tail node        Tail node        Tail node
          +----------------+----------------+
             Shared tail-shape Perspective
```

![Vertical IRs and horizontal links](../figures/Fig-002-Vertical-IRs-and-Horizontal-Links.png)

*Figure 2. Vertical structures preserve knowledge context; horizontal associations support selective discovery.*

Horizontal networks may contain value neighborhoods, buckets, branches or overlapping groups. Vertical links allow a local match to contribute evidence to its containing IR. The combination makes knowledge both a search target and a potential participant in search computation.

## 4. The accumulation role: Brain Servo BU

The original brain-inspired proposal assigns an accumulation role to a Brain Servo Brain Unit (BU). In engineering terms, this is a logical responsibility, not a claim about a particular brain region or a requirement for a centralized service.

Its minimal responsibilities are to accept new IRs, identify their Perspectives, establish or update local associations, preserve provenance and make the resulting structures available for future calls. These responsibilities may be distributed across multiple units.

For example, when a new animal IR is acquired, its ear-shape node can join a compatible neighborhood without rebuilding all existing animal IRs. This requires an initial Perspective vocabulary or a mechanism for discovering and aligning Perspectives. The latter remains an open problem; the first MVP should use explicit Perspective identifiers rather than assume that discovery is free.

## 5. The minimal search cycle

### Step 1 — Form a query IR

Convert the available input into observations, each carrying a Perspective, value and optional reliability estimate. Missing observations remain unknown.

### Step 2 — Localize a calling entrance

Use the Perspective identity and available value information to locate a relevant association structure. A direct lookup is sufficient for the initial implementation. Optional differential trees can refine the entrance or select a broader neighborhood.

### Step 3 — Call

Issue a query-scoped activation to the selected structure. The call may target a single node, multiple independent nodes or a shared group entrance. The logical operation does not prescribe the physical delivery mechanism.

### Step 4 — Echo

Activated nodes evaluate local compatibility and emit evidence. They may respond independently, filter locally or participate in group aggregation. The containing IR receives or is associated with the evidence.

### Step 5 — Accumulate and compete

Each candidate accumulates evidence from different Perspectives. A decision controller compares candidates, considers missing evidence and may request further calls. A centralized controller is acceptable in the first MVP; decentralized competition is an optional research direction.

### Step 6 — Validate and grow

Return a candidate, a ranked set or an explicit unresolved result. If subsequent feedback identifies an error or a new object, record the residual and consider a validated update to knowledge, associations or methods. A search result alone is not sufficient evidence to create a new factual association.

## 6. A minimal computational contract

| Element | Minimal responsibility |
|---|---|
| IR | Stable candidate identity and structured knowledge |
| Perspective node | Local value, owning IR and Perspective identity |
| Association | Reachable related nodes or group entrances |
| Call | Query ID, observation, scope and resource budget |
| Echo | Query ID, candidate ID, observation ID, evidence and provenance |
| Accumulator | Query-local evidence state associated with a candidate |
| Decision | Candidate selection, uncertainty and stopping reason |
| Residual | Unresolved mismatch, missing information or validated failure |

An echo can carry supporting, opposing or uncertain evidence. Silence is not automatically opposition: the relevant node may not have been activated, may lack the observation or may have exhausted its budget.

A simple initial score is

$$S_i = \\sum_{p \\in P_q} w_p e_{i,p}.$$

Here $P_q$ is the set of observed Perspectives, $w_p$ is a configured weight and $e_{i,p}$ is the candidate's consolidated evidence under that Perspective. Unknown evidence contributes no numerical support in this toy rule but must remain distinguishable from a verified neutral observation. Scores are not calibrated probabilities.

Multiple paths to the same observation must not inflate its contribution. The initial implementation can deduplicate by query, candidate and observation ID and consolidate multiple observations under a Perspective using a declared rule. More sophisticated scoring must address correlated evidence and structural relationships.

![Echo accumulation and early recognition](../figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

*Figure 5. Partial evidence may arrive at different times. Early recognition requires a justified stopping rule, not merely a high score.*

## 7. A small worked example

Suppose an input contains pointed upright ears, a bushy tail and a slender body. The following fictional knowledge records and scores illustrate the mechanism; they are not a zoological classifier or experimental data.

| Candidate | Ear evidence | Tail evidence | Body evidence | Total |
|---|---:|---:|---:|---:|
| Fox | 1.0 | 1.0 | 0.8 | 2.8 |
| Cat | 1.0 | 0.2 | 0.5 | 1.7 |
| Dog | 0.5 | 0.4 | 0.3 | 1.2 |

The ear call activates several candidates. It does not identify the animal by itself. The tail call adds stronger discrimination, and the body call adds further support. Evidence arrives at candidate-associated accumulators rather than requiring a fresh complete comparison of every stored IR.

If only the ear observation is available, the system should preserve ambiguity. If a previously unvisited candidate could still win, it should not claim a guaranteed global winner. In the initial MVP, finish all configured calls before ranking; early stopping is a later experiment with explicit bounds or measured error rates.

## 8. Reference pseudocode

The following is implementation-oriented pseudocode, not tested executable software. It deliberately uses a simple synchronous loop to establish semantics before experimenting with parallel or group execution.

```text
search(query_ir, network, budget):
    qid = new_query_id()
    accumulators = empty_query_state(qid)
    coverage = empty_coverage_record()

    for obs in query_ir.observations:
        entrances = localize(obs.perspective, obs.value, network)
        for node in bounded_reachable_nodes(entrances, budget):
            if budget.exhausted():
                break
            budget.consume_node_visit()
            evidence = local_compare(obs, node.value)
            echo = make_echo(qid, node.owner_id, obs.id,
                             evidence, node.provenance)
            accumulators[echo.candidate_id].merge_once(echo)
        coverage.record(obs.id, traversal_status())
        if budget.exhausted():
            break

    ranked = rank(accumulators, declared_scoring_rule)
    result = decide(ranked, coverage, budget)
    return result, coverage, unresolved_residuals(result)

learn(ir, validated_feedback, network):
    if not validated_feedback.authorizes_update():
        return record_residual(validated_feedback)
    for node in ir.nodes:
        entrance = locate_or_create_neighborhood(node)
        attach_with_provenance(node, entrance)
    return record_versioned_update(ir, network)
```

Traversal must bound cycles, count duplicate deliveries and report incomplete coverage. A group call can replace the explicit node loop without changing the evidence contract, provided its implementation preserves the declared semantics. Updates should be versioned and reversible where practical; concurrent searches should use a consistent snapshot or an explicit version policy.

## 9. Implementation neutrality and optional intelligence

The skeleton does not require a chain, a differential tree or a particular similarity function. A small Perspective network may use direct links. A large one may justify a differential tree, overlapping neighborhoods or another localization plugin. A middle tree node can be a valid calling entrance when fine-grained alignment is unnecessary.

Calling and echoing are independent design choices. A group call can produce individual echoes, and individual calls can lead to group aggregation. One logical group call does not eliminate internal signal propagation or computation.

Method Evolution and Transfer (MET) may later improve alignment, similarity measures, grouping, calling and echo methods. Constrained Delta Evolution (CDE) may govern structural changes. Scoring Trees may support richer evidence aggregation. These are optional interfaces, not prerequisites for the minimal kernel.

See [MES-003](MES-003-Calling-Echoing-Grouping-and-Granularity.md) for these freedoms and [SPEC-001](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) for the proposed minimal contract.

## 10. How this differs from an inverted index — and how it may not

A conventional inverted index maps features to postings identifying matching records. A search engine can merge postings and score candidates efficiently. MES can be implemented using precisely such an index as its initial association network.

The proposed distinction is organizational: candidate-associated evidence computation, shared triggering, local growth and potentially adaptive knowledge-side discoverability are treated as first-class responsibilities. Modern search engines and distributed systems already support many related mechanisms. The proposal must therefore be evaluated against strong implementations rather than a deliberately weak centralized baseline.

For $N$ records and $P$ observed Perspectives, exhaustive comparison can require work proportional to $NP$ under a simple fixed-cost comparison model. MES instead incurs entrance localization, reachable-node traversal, local comparison, communication and aggregation costs. Sparse activation may reduce work, but broad or poorly selective calls may approach exhaustive processing. Parallelism may reduce elapsed time without reducing total work.

No asymptotic or practical superiority over optimized inverted indexing is established here. Building and maintaining the association structures also has a cost.

## 11. Growth is part of the skeleton

A knowledge system should not have to remain frozen after its initial construction. New IRs can attach to existing neighborhoods; new neighborhoods can be created when necessary. Associations can be strengthened, weakened, split or retired based on validated feedback and resource constraints.

The deeper opportunity is that knowledge may learn how to be found. A method record may discover that it is useful under a constraint combination not represented in its original trigger conditions. It can propose a new association, validate it and make itself more discoverable for future tasks.

This extends the passive record into a responsive computational participant without implying consciousness or autonomous intent. Proactive signals require bounded subscriptions, admission control and evidence of usefulness. See [MES-004](MES-004-When-Passive-Pieces-Come-Alive.md) and [MES-005](MES-005-Growing-Search-Intelligence.md).

## 12. A first engineering experiment

Start with synthetic IR trees and a fixed Perspective vocabulary. Generate a reproducible collection with controlled overlap, missing observations and noisy values. Compare exhaustive scoring, an optimized inverted index with equivalent matching semantics, a suitable nearest-neighbor baseline and the minimal MES implementation.

Measure top-k recall against exhaustive scoring, ranking agreement, latency distributions, node visits, message volume, memory, build cost and incremental insertion cost. Hold scoring semantics and quality targets constant. Separately vary calling granularity, group size, network selectivity and growth rate. Report failures and cases where MES offers no benefit.

The first experiment need not simulate neurons or implement method learning. Its purpose is to establish whether the proposed organization is useful and where its residuals lie. See [EX-001](../examples/EX-001-Recognizing-an-Animal.md) and [VALIDATION-ROADMAP](../research/VALIDATION-ROADMAP.md).

## 13. Biological questions remain open

Shared triggering, local activation and associative memory provide useful inspiration. The possibility that survival-oriented danger triggering contributed to more general recognition structures is a separate evolutionary hypothesis, discussed in [MES-006](MES-006-From-Danger-Triggering-to-Generalized-Search.md).

An engineering implementation that works would not establish that brains use discrete IR trees, explicit Perspective identifiers, candidate accumulators or the proposed evolutionary pathway. Conversely, a biological mechanism different from MES would not automatically invalidate its engineering usefulness. Each line of inquiry needs its own evidence.

## 14. Relay invitation

A contributor need not implement the whole framework. One useful relay might test a group entrance, compare local aggregation with optimized postings merge, design a better Perspective alignment method or identify a counterexample to the proposed growth mechanism.

The intended contribution is an open computational skeleton that makes these questions independently approachable. See [RELAY-INVITATION](../RELAY-INVITATION.md).

**Let relevant knowledge respond where it resides. Let its connections grow. Leave the methods of calling and echoing open to evolution.**

---

Previous: [MES-001 — Why Can We Recognize So Quickly?](MES-001-Why-Can-We-Recognize-So-Quickly.md)  
Next: [MES-003 — Calling, Echoing, Grouping, and Granularity](MES-003-Calling-Echoing-Grouping-and-Granularity.md)
