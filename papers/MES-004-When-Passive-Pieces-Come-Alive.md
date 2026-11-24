# MES-004 — When Passive Pieces Come Alive

**Mountain-Echo Search and Structural Intelligence (MES-SI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Open computational proposal; experimental validation pending

## Abstract

In conventional descriptions of computation, an algorithm acts upon data. The data waits to be found, read, and processed. Mountain-Echo Search (MES) invites us to reverse part of this relationship: what if knowledge structures could participate in their own discovery? They could respond to relevant calls, accumulate evidence locally, improve their triggering conditions, form groups with other knowledge structures, and prepare useful connections for future computation. We call this family of capabilities **Discoverability Intelligence**. This paper introduces a progression from passive to anticipatory knowledge, explains bidirectional and collective discovery, and proposes a resource-bounded learning loop. Brain functions and DBM-inspired constraints motivate alternative computational arrangements without establishing biological equivalence. The proposal is intended to stimulate independent engineering experiments and Collective Learning.

## 1. Imagine a chessboard whose pieces can help

Imagine a chess player examining a complicated position. The pieces wait while the player searches for useful moves. Now imagine that a piece could signal that it participates in a promising tactical pattern, or that several pieces could jointly signal a possible combination.

The player still decides whether the combination works. A signal is not a proof. But the organization of discovery has changed: some of the work of finding a candidate has moved toward the candidate itself.

This is a computational metaphor, not a proposal to attribute consciousness to chess pieces. A piece might be a knowledge object, a method, a stored experience, a graph fragment, or a software component. Its apparent initiative can be implemented through subscriptions, local rules, event handlers, learned applicability models, or other mechanisms.

The important question is not whether an object is literally alive. It is whether the object can contribute to the process that discovers and uses it.

**Let the passive pieces come alive. Let them wave to the algorithm. Let them prepare the ground for future computation.**

## 2. From being found to helping oneself be found

[MES-002](MES-002-The-Mountain-Echo-Search-Skeleton.md) describes a minimal search skeleton in which vertically organized knowledge IRs are connected by horizontal perspective associations. A call activates relevant nodes; their echoes contribute evidence to candidate knowledge structures.

For example, an animal IR might contain perspectives for shape, sound, movement, and relationships among body parts. A sound observation can activate a shared association structure and cause several candidate IRs to accumulate evidence locally. The candidates need not be explicitly enumerated by the caller.

Now consider what happens after many such searches. A candidate may repeatedly be missed because its trigger is too narrow. Another may be activated too frequently because its trigger is too broad. A third may be useful only when a particular combination of perspectives is present.

If these experiences can modify the relevant structures, the system is learning more than the content of its knowledge. It is learning how that knowledge should become available to future computation.

We propose the following working definition:

**Discoverability Intelligence is the capability of a knowledge structure, together with its supporting computational environment, to improve the conditions under which it can be appropriately discovered, activated, and considered for use.**

Appropriately matters. Maximizing the number of times an object is found is not the objective. Finding it when useful, while avoiding unnecessary activation and misleading evidence, is the objective.

## 3. Six levels of computational participation

![Fig-006 — When Passive Pieces Come Alive](../figures/Fig-006-When-Passive-Pieces-Come-Alive.png)

The following levels are a conceptual vocabulary, not a mandatory maturity ladder or a claim about stages of biological evolution.

| Level | Capability | Illustrative behavior |
|---|---|---|
| L0 — Passive | Store knowledge | Wait for an explicit read |
| L1 — Addressable | Expose a discoverable entrance | Maintain a feature key or association |
| L2 — Responsive | Participate in an active query | Receive a call and return local evidence |
| L3 — Adaptive | Improve future discovery from experience | Refine an overly broad trigger |
| L4 — Proactive | Initiate a bounded relevance signal | Notify an eligible task when applicability conditions arise |
| L5 — Anticipatory | Prepare for possible future computation | Build a validated shortcut or composite trigger before it is needed again |

A conventional indexed object may already exhibit L1. An event-driven object may exhibit L2 or L4. Adaptive indexing and caching may implement aspects of L3 and L5. MES does not claim that these individual mechanisms are new. The research question is whether they can be organized into a coherent, growing discovery architecture.

The levels are not strictly ordered in implementation. A simple subscription may be proactive without learning, while an adaptive index may never initiate a notification. Different objects may use different capabilities depending on their utility and cost.

## 4. Brain-inspired thinking: move computation toward knowledge

When a familiar melody is recognized, it is tempting for a programmer to imagine a central procedure retrieving stored melodies and comparing them. That is one possible computational explanation, but it need not be the only one.

**Brain-Inspired Design Constraint.** Temporarily assume that moving all stored representations to a central processor is expensive, global synchronization is undesirable, and knowledge must remain usable while new experiences are accumulated. How might we organize recognition under these conditions?

One possibility is to let local knowledge structures receive activation, evaluate relevant evidence, and update their own query-specific state. A coordinator can then consider compact candidate summaries instead of collecting every raw observation centrally.

This is the sense in which MES explores in-place computing. It concerns logical ownership and locality of computation; it does not require that all computation occur on a particular memory chip, neuron, or physical machine. Communication, scheduling, and global verification may still be necessary.

The DBM perspective helps us suspend familiar programming assumptions and ask different questions. We should not infer from this exercise that biological brains contain explicit IR trees, object-owned accumulators, or software-like messages. Those remain independent biological questions.

## 5. Bidirectional Discovery Intelligence

Ordinary retrieval is often described from the perspective of a caller: given a task, find useful knowledge. MES adds the complementary perspective: given knowledge and a relevant event, identify conditions under which that knowledge should offer itself for consideration.

| Direction | Question | Example |
|---|---|---|
| Task-to-knowledge | What can help solve this task? | A scheduler searches for a suitable optimization method |
| Knowledge-to-task | Under what conditions could I help? | A method signals applicability when a scheduling residual appears |

Together these form **Bidirectional Discovery Intelligence**. The two directions can share triggers, alignment rules, and evidence interfaces without sharing the same execution mechanism.

Consider a method for repairing a schedule after a small local disruption. A task may call for repair methods using a residual descriptor. Alternatively, a registered method may observe an authorized event indicating that a local disruption has occurred and offer a candidate repair. Neither route establishes that the method is correct or preferable. The task must still check feasibility, cost, and applicability.

Proactive discovery need not mean continuous scanning of every task by every method. Shared subscriptions, local event routing, and hierarchical group entrances can provide bounded alternatives. The implementation choices described in [MES-003](MES-003-Calling-Echoing-Grouping-and-Granularity.md) remain open.

## 6. Collective Discoverability: mountains can organize themselves

A mountain may be easier to find through a mountain range than through an individual address. Similarly, knowledge objects can participate in groups that share a meaningful trigger or represent a useful combination.

For instance, several scheduling methods may share a trigger for capacity violations. Another group may contain methods useful when the objective changes but feasibility remains intact. A method may belong to both groups. A composite group may signal that a sequence of methods is worth considering, even when no individual member provides a complete solution.

**Collective Discoverability Intelligence** is the capability of a group and its members to improve the conditions under which they can be discovered together.

Grouping may be created by a coordinator, negotiated locally, learned from co-activation, or explicitly specified by an engineer. No single approach is required. Co-activation alone is insufficient evidence of useful group membership: frequently used objects can become correlated without contributing complementary capabilities.

A group response must retain enough provenance to distinguish independent evidence from repeated copies of the same evidence. A shared trigger may reduce caller-side addressing effort, but it does not eliminate routing, membership maintenance, or member-side computation.

## 7. A method that learns to be found

Imagine a small method library containing three scheduling strategies:

- Full recomputation: rebuild a schedule when many constraints change.
- Local repair: modify a limited region when a small disruption occurs.
- Route exchange: exchange assignments between routes when capacity and travel constraints permit it.

Initially, local repair subscribes to a broad event called `schedule_changed`. It responds to nearly every modification. Many responses are irrelevant, while some useful cases are missed because they arrive under a different event type.

After observing verified outcomes, the method's discovery structure might evolve toward a more useful combination of conditions: limited affected region, sufficient local slack, and a repair objective. It might also learn to respond to an event indicating an isolated capacity violation.

This change need not modify the repair algorithm itself. It modifies the conditions under which the algorithm is discovered and considered. The method has acquired a better discovery interface.

A second iteration might form a shared entrance with route exchange for cases where local repair alone is insufficient. A third might prepare a small reusable feasibility summary when repeated tasks justify its maintenance cost.

This is a proposed example, not a reported experiment. [EX-004](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md) is intended to turn it into a controlled lab.

## 8. A minimal discovery contract

The initial implementation can be modest. Each knowledge object or its supporting service maintains a discovery descriptor:

```text
DiscoveryDescriptor:
    object_id
    version
    trigger_conditions
    group_memberships
    applicability_model
    evidence_provenance
    response_budget
    validation_history
    pending_deltas
```

A call or authorized event carries a query identifier, relevant perspectives, context, and resource budget. A response carries candidate identity, supporting and conflicting evidence, uncertainty, provenance, and estimated response cost. An absent response is not automatically negative evidence.

The descriptor is logically associated with the knowledge object; it may be stored centrally, locally, or in a hybrid architecture. This distinction allows a minimal digital implementation without prematurely fixing physical placement.

A simple learning loop is:

```text
on relevant_event(event):
    if not authorized(event) or not within_budget(event):
        return
    if trigger_matches(event):
        evidence = evaluate_local_applicability(event)
        offer_candidate(event.query_id, evidence)

on verified_outcome(outcome):
    residual = compare_expected_and_observed(outcome)
    delta = propose_discovery_change(residual)
    if passes_constraints(delta) and improves_validation(delta):
        commit_versioned(delta)
    else:
        retain_as_unresolved_residual(delta)
```

This is conceptual pseudocode. A real implementation must define event authorization, deduplication, timeouts, concurrency, validation datasets, and rollback semantics. Feedback must distinguish a rejected but potentially useful candidate from a genuinely inapplicable one; otherwise the system may learn to suppress alternatives simply because they were not selected.

## 9. Preparing the ground for future computation

Anticipatory structural intelligence extends the discovery loop beyond the immediate query. A successful or failed computation may reveal a reusable association, a useful composite perspective, a recurring residual, or an opportunity for a shortcut.

The system can preserve that opportunity as a proposed structural Delta. Examples include a new group entrance, a refined trigger, a cached partial evaluation, or a link between complementary methods. The proposal is validated and retained only when its expected utility justifies its construction and maintenance costs.

A conceptual decision rule is:

```text
expected_net_value = expected_future_discovery_benefit
                   - construction_cost
                   - maintenance_cost
                   - expected_error_and_interference_cost
```

All terms must be estimated over a declared horizon and expressed in compatible utility units. Uncertain benefits should not be treated as guaranteed savings. A simple MVP may use fixed budgets and measured reuse rather than a learned utility model.

Anticipation here does not require predicting the future accurately. It means preparing a reversible structural opportunity on the basis of available evidence. Unused or harmful preparations should be weakened, removed, or rolled back.

## 10. Active knowledge must remain governed

An object that waves at every algorithm becomes a source of noise. A group that grows without limits can consume more resources than it saves. A method that learns from its own popularity can crowd out better alternatives.

A discovery architecture therefore needs explicit safeguards:

| Risk | Initial control |
|---|---|
| Activation storms and cyclic triggering | Query-scoped deduplication, hop limits, expiry, and budgets |
| Self-promotion and popularity bias | Independent outcome validation and exploration of alternatives |
| Correlated or duplicated echoes | Evidence provenance and dependency-aware aggregation |
| Overly narrow triggers | Missed-candidate audits and fallback retrieval |
| Stale links and group membership | Versioning, decay, revalidation, and pruning |
| Unauthorized cross-task signals | Access boundaries and scoped subscriptions |
| Unbounded anticipatory growth | Storage budgets, measured reuse, and reversible updates |

The authority to offer a candidate must be separated from the authority to accept it or execute an action. Proactive knowledge contributes evidence; it does not override the subject's objectives, constraints, or validation policy.

In SI terminology, local CCC and multi-center CCC may help organize coordination, but they are optional extensions rather than prerequisites for the minimal discovery contract.

## 11. How could we test the idea?

Start with a synthetic method library and a stream of tasks with known applicability labels or independently verified outcomes. Keep the method implementations, task stream, and correctness criteria fixed while changing the discovery organization.

| Variant | Discovery mechanism |
|---|---|
| B0 | Exhaustive applicability evaluation |
| B1 | Optimized static inverted index or subscription router |
| B2 | Adaptive centralized index with equivalent feedback |
| M1 | MES-style local response with fixed triggers |
| M2 | M1 plus learned discovery descriptors |
| M3 | M2 plus shared groups and bounded anticipatory preparation |

Use separate training and held-out task streams, including distribution shifts. Match resource budgets or report quality-cost tradeoffs explicitly. Measure candidate recall, false activation rate, task success, time to a verified solution, tail latency, total computation, communication, memory, and update costs. Include the cost of learning and group maintenance, not merely query execution.

Three falsifiable questions follow:

1. Can adaptive discovery improve useful candidate recall or reduce irrelevant activation compared with fixed discovery at comparable cost?
2. Can shared discovery groups reduce caller-side work without increasing total work or reducing solution quality beyond an agreed tolerance?
3. Can anticipatory preparation repay its construction and maintenance costs on held-out future tasks?

A negative result is valuable. If an optimized centralized adaptive index achieves the same quality with lower cost, the proposed distributed organization has not demonstrated an advantage in that setting. The next Relay should identify the responsible residual rather than redefine success after the experiment.

## 12. What is new, and what is not yet known?

Active objects, actor systems, publish-subscribe mechanisms, adaptive indexes, associative memories, prefetching, and agent-based systems already provide related capabilities. MES should be evaluated against these traditions, not presented as their replacement by definition.

The proposed research contribution is the integration of knowledge-owned evidence response, bidirectional discovery, collective discoverability, and reversible structural preparation into a growing search architecture. Its novelty and practical advantage require related-work analysis and controlled comparison.

Important unresolved questions include how new objects obtain useful initial triggers, how perspective alignment itself is discovered, how local learning affects global recall, and when distributed discovery is worth its coordination overhead. These are Explicit Leftovers, not details to hide behind an assumed intelligent component.

The biological interpretation is also open. Local neural plasticity, associative activation, and resource-constrained processing provide inspiration, but do not establish that the brain implements these proposed contracts or levels.

## 13. Collective Learning invitation

A database engineer can test whether adaptive indexing already captures the proposed benefits. An event-driven systems engineer can investigate shared triggers and response budgets. A method-learning researcher can design better applicability feedback. A neuroscientist can challenge the biological analogies. A hardware researcher can measure the costs of moving evidence versus moving representations.

Each contribution can stand independently. It is unnecessary to accept the entire MES-SI framework to test one useful hypothesis.

Related planned documents:

- [MES-005 — Growing Search Intelligence](MES-005-Growing-Search-Intelligence.md)
- [SPEC-004 — In-Place Growth and Discoverability](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md)
- [EXT-002 — Mountain-Echo Search for Method Learning](../extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md)
- [EXT-003 — From Individual to Collective Discoverability](../extensions/EXT-003-From-Individual-to-Collective-Discoverability.md)
- [EXT-004 — Search Structures That Prepare for the Future](../extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [Baselines and related work](../research/BASELINES-AND-RELATED-WORK.md)
- [Relay invitation](../RELAY-INVITATION.md)

## Conclusion

The passive-piece metaphor exposes an alternative way to organize computation. Knowledge can remain a target of search while becoming a participant in discovery. It can respond, improve its discoverability, cooperate with other knowledge structures, and prepare bounded opportunities for future use.

Brain-inspired constraints help open this design space; they do not establish biological truth. Engineering validation determines when the resulting structures are useful. Collective Learning can then improve, reject, or transfer individual mechanisms without requiring the entire architecture to succeed at once.

**Make knowledge easier to find. Let knowledge learn how to be found. Let search intelligence grow with knowledge.**

---

*Research status: conceptual proposal. The illustrative example and pseudocode have not been executed. Formal related-work verification, engineering benchmarks, and biological validation remain pending. Figure and companion-document links are intended for the completed repository.*
