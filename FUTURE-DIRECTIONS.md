# Future Directions — MES-SI

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Subtitle:** From Shared Triggering to Growing Discoverability Intelligence  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Exploratory research directions and candidate Collective Learning relays

## 1. Beyond the first iteration

The first MES-SI iteration asks how a small set of observations can selectively activate relevant knowledge within a large, growing collection. Its computational skeleton combines vertical knowledge IRs, horizontal perspective associations, calling, local comparison, echo accumulation and competitive recognition.

The longer-term question is different: can knowledge, its discovery relationships and the methods used to discover it improve together?

A passive chess piece is moved by an algorithm. A responsive piece participates in the computation. An adaptive piece learns how to be found. A proactive piece can offer itself to an appropriate task. An anticipatory piece can prepare useful discovery structures before demand arrives. These are computational metaphors, not claims of agency or consciousness.

This document explores directions beyond the initial specifications. It complements [OPEN-QUESTIONS](research/OPEN-QUESTIONS.md), which localizes unresolved problems, and [VALIDATION-ROADMAP](research/VALIDATION-ROADMAP.md), which organizes experiments. It does not expand the mandatory v0.1.0 implementation scope. FD identifiers below are navigation labels, not new empirical claims. The canonical CE, TH, OQ and SC identifiers retain their existing meanings.

## 2. FD-001 — Self-organizing perspective spaces

**Starting point:** [SPEC-003](specs/SPEC-003-Variable-Granularity-Localization.md), SC-002, SC-005; OQ-001–003, OQ-007; TH-005.

The initial kernel assumes that a query can identify a perspective. A future system could learn which perspectives should exist, which distinctions are useful, and which perspectives can be aligned across different representations.

A perspective space might grow from explicit seed dimensions into overlapping value neighborhoods, relation-sensitive dimensions and task-conditioned alignment methods. Repeated residuals could motivate splitting a broad perspective, combining redundant ones or introducing a new composite perspective. An existing differential tree or adaptive index may serve as a plugin rather than being replaced.

The difficult problem is meta-localization: finding a useful perspective without already knowing its address. A learned router can move the cost rather than remove it. Its training, candidate generation, missed routes and maintenance must be included in evaluation.

**First Relay:** conceal perspective labels in a synthetic IR collection and compare explicit routing, learned routing and exhaustive perspective discovery on held-out queries. Measure recall, routing work and adaptation cost. Retain an explicit fallback for unknown perspectives.

## 3. FD-002 — From calling chains to adaptive collective triggering

**Starting point:** [MES-003](papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md), [SPEC-002](specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md), SC-004, SC-011; OQ-006, OQ-012; TH-008.

Calling a single mountain, calling several mountains concurrently and calling a group through a shared address are different operations. Future systems may learn when each is appropriate. The logical association network need not be a physical chain: buckets, trees, sparse graphs, multicast groups and hardware routing can coexist.

Groups may arise from similarity, complementary evidence, frequent co-discovery, competition, dependency or resource locality. Membership can overlap and evolve. A group can become a discovery unit without becoming an indivisible evidence unit.

A useful direction is a calling control plane that selects group scope, propagation budget, refinement and cancellation policy according to task and resource conditions. Echo policies can independently select individual, filtered or grouped responses. Lossless aggregation must preserve evidence identity; lossy aggregation must disclose its limits.

**First Relay:** replay the same workload under fixed groups, learned groups and independent calls. Count caller operations, internal events, bytes, duplicate activations and tail latency separately. A reduction in caller calls is not proof of reduced total work.

## 4. FD-003 — Knowledge that learns to be discovered

**Starting point:** [MES-004](papers/MES-004-When-Passive-Pieces-Come-Alive.md), [SPEC-004](specs/SPEC-004-In-Place-Growth-and-Discoverability.md), SC-008–010; OQ-011, OQ-013, OQ-015; TH-007.

Representation learning improves what a knowledge entity expresses. Discoverability learning improves the conditions under which a relevant entity is located. These objectives can be separated: an unchanged solver may become much more useful if its applicability is easier to discover.

Future entities might learn descriptors, applicability boundaries, alternative entrances, context-sensitive subscriptions and the cost of responding. They could propose corrections when missed, or withdraw a misleading association when repeatedly activated without useful evidence.

A proactive entity must not manufacture relevance. A discovery signal is an invitation to evaluate a candidate, not an echo that proves a match. The receiving task retains authority over admission, verification and execution. Local proposals remain subject to validation, budgets and reversible publication.

**First Relay:** hold solver behavior fixed while adapting only discovery descriptors. Use temporal or held-out task splits and compare against a frozen descriptor baseline and conventional relevance feedback. Include missed discoveries, false invitations and maintenance costs.

## 5. FD-004 — Collective Discoverability Intelligence

**Starting point:** [EXT-003](extensions/EXT-003-From-Individual-to-Collective-Discoverability.md), SC-011; OQ-012–013; TH-008.

The next step is not merely to improve each entity's individual discoverability. Knowledge entities may learn how to be found together. A method, its prerequisite, a counterexample and a verification routine may form a useful discovery neighborhood even though their contents are dissimilar.

This suggests relation-level learning: evaluate whether a relationship improves the discovery of a useful combination, not just whether two entities are similar. A group may expose a reusable composite capability, while its members retain independent provenance and evidence identities.

The danger is self-reinforcing popularity. Frequently discovered entities may acquire more links and suppress rare but decisive alternatives. Exploration budgets, negative feedback, diversity controls and explicit retirement policies are therefore important research variables.

**First Relay:** construct a small method library with complementary and competing methods. Compare independent retrieval, static co-occurrence grouping and residual-driven grouping on unseen tasks. Evaluate successful combinations, missed alternatives and redundant work.

## 6. FD-005 — Anticipatory Structural Intelligence

**Starting point:** [EXT-004](extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md), SC-012; OQ-014–015; TH-009.

A computation can solve its current problem and leave behind a structure that makes a future computation easier. Potential preparations include new entrances, shortcuts, group descriptors, alignment methods, reusable partial computations and method applicability records.

Adaptive indexing, caching, prefetching and materialization already exploit related ideas. MES-SI should learn from these mechanisms and test whether preparation at the level of knowledge entities, relations and search methods adds value beyond them.

For a declared evaluation horizon, a candidate utility can be expressed as:

`Net benefit = realized future savings - construction - validation - maintenance - opportunity cost`

All terms must use comparable units or an explicitly declared multi-objective policy. Prediction confidence is not realized benefit. Unused preparations, invalidated dependencies and harmful shortcuts count against the proposal. Expiration, rollback and bounded preparation budgets are essential.

**First Relay:** compare no preparation, conventional adaptive indexing or prefetching, and MES-style preparation on a changing workload. Include cold starts, distribution shifts and unused structures. No future query or label may leak into the preparation decision.

## 7. FD-006 — Method learning and the discovery of paths

**Starting point:** [EXT-002](extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md), SC-013; OQ-016–017; TH-010.

A method library should contain more than named algorithms. It may contain reusable transitions, diagnostic probes, failed approaches, decision boundaries, action sequences and validated partial solution paths.

The MET Relay suggests three separable capabilities:

- Solution Intelligence: executing or constructing a useful method.
- Discoverability Intelligence: improving how the method or path is found.
- Discovery Method Intelligence: learning how to search for appropriate methods.

A path descriptor could include starting state, objective, constraints, transition sequence, intermediate residuals, verification obligations, cost and failure boundary. Similarity of path descriptors does not establish transferability; the target context must validate the relevant preconditions.

A future Method Retrieval Kernel could call method perspectives, activate candidate paths and return evidence for applicability. CDE could then explore, adapt or compose the retrieved paths. MES localizes candidates; it does not replace execution, planning or proof.

**First Relay:** retrieve reusable path fragments for synthetic scheduling or state-transition tasks. Compare node-only retrieval, path retrieval and conventional case-based retrieval with the same solver and evaluation budget. Measure downstream task success and total cost, not retrieval scores alone.

## 8. FD-007 — Triple co-evolution and recursive search-method learning

**Starting point:** [MES-005](papers/MES-005-Growing-Search-Intelligence.md), SC-013; OQ-016; TH-010.

Let K denote the knowledge state, S the search structure and M the search method. A candidate research abstraction is:

`(K', S', M') = ValidateAndCommit(K, S, M, proposed_deltas, evidence, budget)`

K may gain or revise knowledge. S may change its entrances, links and groups. M may change routing, alignment, comparison, refinement and stopping policies. These changes can affect one another, but need not occur simultaneously or be accepted as a bundle.

The central challenge is credit assignment. When retrieval improves, was the gain caused by better knowledge, a better association or a better search method? A system that changes everything at once may become impossible to diagnose.

Use frozen-K, frozen-S and frozen-M controls, single-component updates and joint-update experiments. Preserve versioned snapshots, dependency records and counterexamples. Recursive method learning must operate under a stable external evaluation contract; it cannot improve its measured performance merely by redefining success.

**First Relay:** run a factorial ablation of K/S/M updates under a common workload, budget and oracle. Begin with manually proposed deltas before introducing autonomous proposal generation.

## 9. FD-008 — From survival triggers to generalized intelligence

**Starting point:** [MES-006](papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md), [EXT-001](extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md), SC-014, SC-016; OQ-018, OQ-020–023; TH-011, TH-013–016.

An animal may need to prepare a response before identifying a stimulus precisely. This motivates an engineering distinction between action readiness and object recognition. Several cues can converge on a shared trigger; one trigger can diverge into several candidate memories or action preparations.

A possible functional Relay is direct triggering, shared triggering, contextual triggering, associative activation and generalized search. This is not an established evolutionary sequence. Danger detection, feeding, navigation and social interaction may have contributed differently; shared ancestry, independent evolution and functional analogy remain competing explanations.

The brain is an important source of alternative computational constraints: selective activation, local plasticity, limited communication, asynchronous processing and timely action under incomplete evidence. DBM-inspired thinking can use these constraints to challenge the habits of centralized software design without assuming that the brain implements our IR trees or explicit messages.

**First Relay:** separate two investigations. In engineering, test whether a trigger structure learned in one task reduces the cost of learning another. In biology, conduct an independent comparative literature review and formulate discriminating predictions with domain specialists. Engineering transfer cannot establish biological ancestry.

## 10. FD-009 — From logical to physical in-place computing

**Starting point:** SC-003, SC-008; OQ-024; TH-002, TH-004; [BASELINES-AND-RELATED-WORK](research/BASELINES-AND-RELATED-WORK.md).

Logical in-place computing assigns evidence computation to the relevant knowledge entity. Physical in-place computing additionally seeks to reduce data movement by locating computation near its data. The former does not imply the latter.

Potential implementation environments include sharded memory, actor runtimes, event-driven systems, near-memory accelerators and neuromorphic platforms. Each has different costs for routing, synchronization, memory, fan-out, precision and updates. A central coordinator may remain appropriate for some workloads.

**First Relay:** implement the same semantics in a conventional index, a sharded local-aggregation runtime and an MES-style runtime. Measure bytes moved, CPU time, peak memory, latency and update amplification. Only report energy improvements if energy is actually measured with a documented method.

## 11. FD-010 — Cross-domain discovery and transferable interfaces

**Starting point:** SC-015; OQ-019; TH-012.

Animal recognition, musical fragments, method retrieval and action-graph localization share a broad discovery pattern but not necessarily a common matching function. A transferable kernel should preserve identity, provenance, evidence semantics, resource accounting and stopping boundaries while allowing domain-specific representation and comparison.

Candidate adapters include temporal sequences, spatial relations, object-state transitions, method applicability and research residuals. Each must state its assumptions and what information is lost in translation. A common interface is not evidence of zero-shot transfer or general intelligence.

**First Relay:** independently implement two adapters using the same kernel. Record unchanged contracts, necessary extensions, adapter effort and quality against domain-specialized baselines. A useful negative result is a precise boundary where the shared abstraction fails.

## 12. Cross-DOI Relay map

These are candidate research interfaces, not verified APIs or release dependencies.

| Direction | Candidate Relay | Intended exchange |
|---|---|---|
| FD-001–002 | SIF / Scoring Tree / SBDI | Localization, scoring and replaceable plugins |
| FD-003–005 | WE-SIO / OCSRE / CDE | Object-native computation and constrained structural deltas |
| FD-006–007 | MET / DGML-IFL | Method paths, counterexamples and method evolution |
| FD-002, FD-007 | SP-READTI / CEVI | Competitive stopping, weak evidence and validation boundaries |
| FD-008 | Trigger CCC / FTN / SCI-CON | Shared triggering, functional activation and subject-state boundaries |
| FD-009–010 | UIERU / SIF | Portable interfaces and capability relay |

A Relay should specify the source version, target version, transferable unit, required assumptions, validation obligations and explicit leftovers. Similar terminology is not sufficient to establish compatibility.

## 13. Research portfolio and stopping discipline

For a small research team, the immediate priority remains the minimal K0 kernel and strong retrieval baselines. FD-001–002 should advance only as needed to localize observed bottlenecks. FD-003–005 are the distinctive growth-oriented research opportunities; small controlled experiments can begin after basic semantics are stable. FD-006–007 are longer-term method-learning directions. FD-008 biological work and FD-009 physical implementation can be pursued independently by specialists. FD-010 should follow evidence of useful domain adapters rather than precede it.

Do not implement every direction merely because it appears in this document. Stop or redirect a direction when an existing method satisfies its objective at lower cost, when its semantic contract cannot be maintained, or when repeated controlled experiments fail to support its proposed benefit. Record the boundary rather than erase the negative result.

A future-direction Relay record should contain the FD ID, linked SC/TH/OQ IDs, baseline, proposed delta, budget, acceptance and rejection criteria, observed evidence, remaining residual and next owner or research entry. See [RELAY-INVITATION](RELAY-INVITATION.md) for the contribution workflow.

## 14. Closing perspective

The mountain-echo metaphor is an entry into a larger design space, not a commitment to a particular topology or a biological mechanism. The most interesting future outcome may be a search system whose knowledge becomes easier to discover, whose relationships become more useful, and whose methods improve through the evidence generated by their own operation.

All ten directions are proposals. No new benchmark, biological experiment or cross-repository conformance check is reported here. The existing synthetic examples establish only their documented fixture-level results. Future claims must return to the evidence ledger and validation roadmap.

> Let knowledge learn how to be found. Let related knowledge learn how to be found together. Let computation prepare useful structures for future computation. Let evidence and residuals govern what grows next.
