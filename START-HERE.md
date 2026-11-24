# Start Here — MES-SI

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Subtitle:** From Shared Triggering to Growing Discoverability Intelligence  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Guided entry to a specification-first research Relay Piece

[README](README.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md) · [Relay Invitation](RELAY-INVITATION.md)

> Make knowledge easier to find. Let knowledge learn how to be found. Let search intelligence grow with knowledge.

## 1. Start with an experience, not a framework

You hear a few notes and recognize a song. You glimpse an animal and suspect that it is a fox. A familiar problem reminds you of a method that worked years ago. Sometimes recognition is immediate; sometimes another observation changes your mind.

How does a small amount of incoming information locate relevant knowledge in a large, growing collection? This is a one-to-many localization problem, not merely a comparison between two already specified objects.

Imagine calling toward mountains and receiving echoes from relevant locations. In MES, the mountains stand for addressable associative structures, and the echoes stand for structured evidence. A knowledge entity can respond locally rather than remaining merely a passive record to be fetched. Several perspectives may contribute evidence to the same candidate.

The metaphor is a starting point, not a mandatory physical topology. Calls may be individual, parallel, grouped or hierarchical. Echoes may be individual or aggregated. A logical chain may be implemented using a graph, bucket, tree or another suitable structure.

Begin with [MES-001](papers/MES-001-Why-Can-We-Recognize-So-Quickly.md), then try [EX-001](examples/EX-001-Recognizing-an-Animal.md). No prior knowledge of Structural Intelligence (SI) is required.

## 2. The five-minute computational model

MES separates the vertical representation of an entity from horizontal associations among comparable perspectives across entities. An information representation (IR) preserves the context of a knowledge entity; a perspective identifies a dimension along which observations and stored values may be compared.

```mermaid
flowchart LR
    Q[Query observations] --> L[Perspective localization]
    L --> A[Selective calls]
    A --> K[Local comparison at knowledge nodes]
    K --> E[Structured echoes]
    E --> C[Candidate-owned accumulators]
    C --> R[Rank and decide]
    R --> D[Residual and feedback]
    D --> G[Propose and validate growth]
    G -. next snapshot .-> L
```

A call is not a match. An association is not proof. An echo carries evidence and provenance. A candidate accumulator combines evidence without counting the same observation repeatedly. Missing, unvisited or unavailable evidence must not automatically become negative evidence. Recognition may be provisional, ambiguous or incomplete.

The diagram describes logical responsibilities, not a required centralized or distributed deployment. In-place computing refers initially to computation at the logical owner of information; physical locality and reduced data movement require separate measurement.

Read [MES-002](papers/MES-002-The-Mountain-Echo-Search-Skeleton.md) for the full skeleton and [SPEC-001](specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) for the normative minimal contract.

## 3. Three ideas worth carrying through the repository

1. **Associative localization:** organize knowledge so relevant perspectives can activate candidate regions rather than requiring every entity to be examined.
2. **Growing discoverability intelligence:** let knowledge entities and their relations learn how to become appropriately discoverable, individually and collectively. Proactive discovery signals are offers, not verified evidence or permission to execute an action.
3. **Triple co-evolution:** allow knowledge, search structure and search method to change together through bounded, validated feedback. A growth proposal can fail, be rejected or be retired.

The first idea overlaps substantially with established retrieval and associative-memory techniques. The second and third motivate research into the combined organization and lifecycle of search intelligence. Their incremental value remains an experimental question.

## 4. Choose your reading path

These are suggested paths, not prerequisites for participation. Each link is relative to the repository root.

| Reader or objective | First reading | Next step |
|---|---|---|
| General reader | [MES-001](papers/MES-001-Why-Can-We-Recognize-So-Quickly.md) | [EX-001](examples/EX-001-Recognizing-an-Animal.md), [MES-004](papers/MES-004-When-Passive-Pieces-Come-Alive.md) |
| Search and database engineer | [MES-002](papers/MES-002-The-Mountain-Echo-Search-Skeleton.md) | [Baselines](research/BASELINES-AND-RELATED-WORK.md), [SPEC-001](specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) |
| Distributed systems engineer | [MES-003](papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md) | [SPEC-002](specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md), [EX-003](examples/EX-003-Individual-versus-Group-Calling.md) |
| Adaptive indexing and localization researcher | [SPEC-003](specs/SPEC-003-Variable-Granularity-Localization.md) | [Hypotheses](research/TESTABLE-HYPOTHESES.md), TH-005 and TH-006 |
| Music and sequence researcher | [EX-002](examples/EX-002-Recognizing-a-Song-from-a-Fragment.md) | [MES-003](papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md) |
| Method-learning researcher | [EX-004](examples/EX-004-A-Method-That-Learns-to-Be-Found.md) | [EXT-002](extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md), [MES-005](papers/MES-005-Growing-Search-Intelligence.md) |
| Knowledge-network researcher | [MES-004](papers/MES-004-When-Passive-Pieces-Come-Alive.md) | [EXT-003](extensions/EXT-003-From-Individual-to-Collective-Discoverability.md), [SPEC-004](specs/SPEC-004-In-Place-Growth-and-Discoverability.md) |
| Future-readiness researcher | [EXT-004](extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md) | [SPEC-004](specs/SPEC-004-In-Place-Growth-and-Discoverability.md), TH-009 |
| Neuroscience or evolutionary researcher | [MES-006](papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md) | [EX-005](examples/EX-005-From-Danger-Trigger-to-Search.md), TH-013–016 |
| Reviewer or independent replicator | [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) | [Hypotheses](research/TESTABLE-HYPOTHESES.md), [Validation Roadmap](research/VALIDATION-ROADMAP.md) |
| Collective Learning contributor | [Open Questions](research/OPEN-QUESTIONS.md) | [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Relay Invitation](RELAY-INVITATION.md) |

## 5. Learn by doing: five small examples

The examples are deliberately synthetic teaching fixtures, not production benchmarks. Read the status and assumptions at the top of each file before interpreting its results. Where executable snippets are supplied, reproduce them locally and preserve their inputs and outputs.

| Example | What to observe | A useful next experiment |
|---|---|---|
| [EX-001 — Animal](examples/EX-001-Recognizing-an-Animal.md) | Multiple observations contribute to candidate-owned scores; insertion can change ambiguity | Add a missing or contradictory observation; compare with exhaustive matching |
| [EX-002 — Song fragment](examples/EX-002-Recognizing-a-Song-from-a-Fragment.md) | Relative intervals and ordered fragments support recognition | Add noise, tempo variation or a near-duplicate melody; report false matches |
| [EX-003 — Calling modes](examples/EX-003-Individual-versus-Group-Calling.md) | Logical caller requests and internal propagation work are different costs | Compare equal-quality modes under overlapping groups and bounded fan-out |
| [EX-004 — Method discovery](examples/EX-004-A-Method-That-Learns-to-Be-Found.md) | Changing a method's discovery descriptors can change retrieval without changing its solver | Freeze the solver; test descriptor changes on new tasks, including failures |
| [EX-005 — Danger trigger](examples/EX-005-From-Danger-Trigger-to-Search.md) | A trigger kernel can be reused across different functional tasks | Compare transferred structure against independent construction at equal budget |

A hand calculation or smoke-tested snippet can establish a narrow computational point. It does not establish scalability, autonomous learning, biological plausibility or full SPEC conformance.

## 6. For implementers: start with K0

Do not implement all the proposed intelligence layers at once. The minimal reference profile in SPEC-001 is intentionally restricted: explicit perspective identity, a consistent query snapshot, bounded association traversal, comparable values, unique observation contributions and explicit completion status.

Suggested order:

1. Read [SPEC-001](specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) and reproduce EX-001.
2. Build an exhaustive correctness oracle with identical matching and scoring semantics. Test duplicates, missing evidence, budget exhaustion and insertion.
3. Add [SPEC-002](specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) only when comparing calling and echo organizations. Group membership is a routing decision, not independent evidence.
4. Add [SPEC-003](specs/SPEC-003-Variable-Granularity-Localization.md) when coarse-to-fine, widening or branching policies are needed. Exact stopping requires valid bounds; heuristic pruning must be labeled.
5. Add [SPEC-004](specs/SPEC-004-In-Place-Growth-and-Discoverability.md) when testing persistent growth. Validate and version changes before publication; retain rollback and expiry policies.

Use the [Validation Roadmap](research/VALIDATION-ROADMAP.md) for stage gates and the [Baseline Registry](research/BASELINES-AND-RELATED-WORK.md) for controls. In particular, compare against optimized inverted retrieval and local aggregation, not just a naive scan. Report quality, latency, total work, memory, communication and maintenance cost together.

**Conformance Before Runtime:** a faster implementation with different evidence semantics is not a valid speed comparison.

## 7. Brain-inspired thinking without biological overclaiming

The brain is a source of functional observations and alternative computational constraints. The DBM design perspective used here invites us to reconsider habitual assumptions about centralized control, passive data, explicit addressing and the separation of storage from computation.

Ask what can be done locally, what needs communication, what can be activated selectively, what can grow incrementally and what must respond before all information arrives. These are productive engineering questions even if the biological mechanisms turn out to be different.

[MES-006](papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md) and [EXT-001](extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md) explore a possible functional relationship between shared danger triggering, action readiness and generalized associative search. A survival-related trigger may initiate useful computation before exact object recognition. The proposed evolutionary relationship is not an established historical sequence. Common ancestry, independent development and functional analogy remain competing explanations.

The brain is not asserted to store literal IR trees, cross-tree chains or software accumulators. Engineering success cannot settle the biological hypothesis. See TH-013–016 and OQ-020–024 for independent research questions.

## 8. What is established, and what is not?

| Evidence category | How to interpret it |
|---|---|
| D — Defined | A specified computational structure or contract |
| A — Analytical | A result under explicit assumptions |
| F — Fixture-supported | Limited support from a small teaching fixture |
| H — Engineering hypothesis | A proposed effect requiring controlled validation |
| B — Biological hypothesis | A proposed biological relationship requiring independent evidence |
| O — Open | Unresolved or insufficiently evidenced |

These categories are not a single confidence ladder. The [Claims and Evidence ledger](research/CLAIMS-AND-EVIDENCE.md) is authoritative for individual claims. The [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) provides structural entry points, not a list of established discoveries.

MES-SI does not yet establish superiority over optimized search, autonomous discoverability learning at scale, a biological search mechanism or novelty of every component. Related work includes inverted retrieval, associative memory, spreading activation, adaptive indexing and event-driven computing. The [related-work document](research/BASELINES-AND-RELATED-WORK.md) is an initial map, not an exhaustive literature review.

## 9. Make your first Relay small

A useful contribution need not implement MES-SI or endorse its hypotheses. Select one SC identifier in the registry, one CE claim, one TH hypothesis or one OQ residual. Find its relevant specification and choose the smallest experiment that could distinguish competing explanations.

For example, OQ-009 asks where MES might improve upon optimized inverted retrieval. A contributor could implement two equivalent retrieval paths on a fixed synthetic dataset, record both quality and cost, and publish a negative result if the conventional index wins. That result can redirect research toward discoverability learning rather than duplicating established retrieval mechanisms.

A compact Relay record can use this template:

```yaml
relay_title: ""
repository_version: v0.1.0
structural_claims: []
claims: []
hypotheses: []
open_questions: []
implementation_revision: ""
comparison_and_scope: ""
reproduction_steps: []
resource_budget: ""
observed_evidence: []
negative_evidence: []
limitations: []
remaining_residuals: []
next_relay: ""
```

Keep observations separate from interpretations. Preserve unsuccessful trials. Use the fuller experiment templates in the research documents when publishing results. Consult [Relay Invitation](RELAY-INVITATION.md) and [relay/README](relay/README.md) for contribution organization.

## 10. Where to go next

- [CONTENTS](CONTENTS.md): complete repository map.
- [GLOSSARY](GLOSSARY.md): vocabulary and distinctions.
- [FIGURE-INDEX](FIGURE-INDEX.md): figure inventory and intended reading locations.
- [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md): longer-term research opportunities.
- [OPEN-QUESTIONS](research/OPEN-QUESTIONS.md): addressable residuals and low-cost probes.
- [VALIDATION-ROADMAP](research/VALIDATION-ROADMAP.md): staged engineering execution.

This guide uses the planned v0.1.0 repository paths. During assembly, navigation and figure assets may still be pending; verify links against the final release tree. Figures are explanatory illustrations, and the specifications govern computational semantics.

> Start with a familiar phenomenon. Locate one structural question. Build the smallest discriminating experiment. Let its evidence and residuals guide the next Relay.
