# Mountain-Echo Search and Structural Intelligence (MES-SI)

### From Shared Triggering to Growing Discoverability Intelligence

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**License:** Apache-2.0 (intended repository license; see [LICENSE](LICENSE))  
**Status:** Specification-first open research and Collective Learning Relay Piece

> Make knowledge easier to find. Let knowledge learn how to be found. Let search intelligence grow with knowledge.

## 1. Why can we recognize so quickly?

A few notes of a song can bring a familiar melody to mind. A brief glimpse of an animal can suggest a fox, a dog or a cat. Sometimes recognition is immediate; sometimes we need to look again, listen longer or wait for another clue.

How can a small amount of incoming information locate relevant knowledge within a large and continually growing collection?

Comparing two specified objects is a one-to-one problem. Discovering which of many objects deserves comparison is a one-to-many problem. MES-SI investigates the latter, together with the accumulation of evidence needed for recognition.

Imagine calling toward a landscape of mountains. Relevant mountains respond with echoes. Different calls may reach different mountains, and several echoes may support the same candidate. The caller need not individually inspect every mountain.

**Mountain-Echo Search (MES)** is a computational proposal inspired by this metaphor: organize knowledge so that perspective-based calls can selectively activate relevant structures, and let those structures participate in their own discovery.

This is not a claim that the brain literally stores trees or sends mountain-like echoes. It is an invitation to investigate alternative computational organizations.

## 2. Start here

| If you are interested in… | Recommended entry |
|---|---|
| The everyday recognition problem | [MES-001 — Why Can We Recognize So Quickly?](papers/MES-001-Why-Can-We-Recognize-So-Quickly.md) |
| The computational skeleton | [MES-002 — The Mountain-Echo Search Skeleton](papers/MES-002-The-Mountain-Echo-Search-Skeleton.md) |
| A small executable example | [EX-001 — Recognizing an Animal](examples/EX-001-Recognizing-an-Animal.md) |
| Music and sequential recognition | [EX-002 — Recognizing a Song from a Fragment](examples/EX-002-Recognizing-a-Song-from-a-Fragment.md) |
| Knowledge that learns how to be found | [MES-004 — When Passive Pieces Come Alive](papers/MES-004-When-Passive-Pieces-Come-Alive.md) |
| Implementing a minimal kernel | [SPEC-001 — Minimal Mountain-Echo Kernel](specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) |
| Existing algorithms and fair comparisons | [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md) |
| Brain function and evolutionary hypotheses | [MES-006 — From Danger Triggering to Generalized Search](papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md) |
| Contributing an independent research delta | [Relay Invitation](RELAY-INVITATION.md) |

For guided reading, see [START-HERE](START-HERE.md). For the complete document map, see [CONTENTS](CONTENTS.md) and [GLOSSARY](GLOSSARY.md).

## 3. The computational skeleton

MES distinguishes two complementary dimensions of knowledge organization:

- **Vertical IRs:** intermediate representations of individual knowledge objects, containing perspective nodes and potentially richer structural relations.
- **Horizontal associations:** links across IRs connecting comparable perspective nodes, value neighborhoods or learned groups.

IR means *intermediate representation*, not inverted retrieval. A horizontal association is a route to potentially relevant evidence, not evidence of a match by itself.

```mermaid
flowchart LR
    Q[Incoming IR] --> P[Perspective observations]
    P --> L[Localize entrances]
    L --> A[Horizontal associations]
    A --> K1[Candidate IR A]
    A --> K2[Candidate IR B]
    A --> K3[Candidate IR C]
    K1 --> E1[Local evidence accumulator A]
    K2 --> E2[Local evidence accumulator B]
    K3 --> E3[Local evidence accumulator C]
    E1 --> R[Competition and decision]
    E2 --> R
    E3 --> R
    R --> F[Result and residuals]
    F --> G[Propose and validate growth]
    G -. Next snapshot .-> A
```

The diagram is a logical view, not a prescribed physical topology. Local computation can be simulated in a conventional program or implemented using distributed actors, indexes, event-driven systems or other suitable mechanisms.

### A six-stage search cycle

1. **Perspective decomposition:** obtain observations from an incoming IR.
2. **Perspective calling:** localize entrances and issue bounded calls.
3. **Local activation:** reach relevant knowledge nodes and compare compatible values.
4. **Echo accumulation:** retain evidence, provenance and coverage at candidate scope.
5. **Competitive recognition:** rank candidates, refine, widen, wait or stop according to a declared policy.
6. **Residual-driven growth:** propose, validate and, when authorized, publish changes for subsequent queries.

For the minimal K0 profile, a candidate's partial score is the sum of weighted, reliability-adjusted signed evidence over unique evaluated observations. Coverage is recorded separately. Missing, filtered or unvisited evidence is not automatically negative evidence. Duplicate routes must not inflate scores. A high partial score alone does not certify a winner over unseen candidates.

See [MES-002](papers/MES-002-The-Mountain-Echo-Search-Skeleton.md) and [SPEC-001](specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md).

## 4. Calling intelligence and echo intelligence

A mountain need not be called individually. A group of mountains may share an entrance, and a hierarchy may route a call toward more specific regions.

MES deliberately separates addressing from scheduling and response organization:

| Calling mode | Meaning |
|---|---|
| Individual | Explicit calls to individual entrances |
| Parallel individual | Individual calls scheduled concurrently |
| Group | A shared logical entrance addresses a group |
| Hierarchical group | A group entrance delegates to nested groups or members |

Echoes may be individual, filtered, grouped or hybrid. A group call does not require a group echo. Parallel individual calls are not equivalent to shared addressing. A reduction in caller-visible calls does not establish a reduction in total work.

The **Calling and Echo Implementation Neutrality Principle** leaves these choices open to engineering comparison and future learning. A chain, tree, bucket, graph or conventional index may be appropriate under different constraints.

Differential trees and learned alignment methods may control granularity within a perspective. Coarse localization can activate useful candidates before all fine-grained comparisons are complete. Refinement, widening, branching and switching remain available when evidence is insufficient. Approximate pruning must be distinguished from certified exclusion.

See [MES-003](papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md), [SPEC-002](specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) and [SPEC-003](specs/SPEC-003-Variable-Granularity-Localization.md).

## 5. When passive pieces come alive

Conventional programs often treat stored objects as passive material manipulated by an external algorithm. MES asks what becomes possible when a knowledge object can respond to a call, compute evidence locally and improve the conditions under which it will be found again.

This motivates **Discoverability Intelligence**: the capacity of a knowledge structure to improve its future discoverability under a declared task distribution, resource budget and validation policy.

| Level | Candidate capability |
|---|---|
| L0 | Passive stored knowledge |
| L1 | Addressable knowledge |
| L2 | Responsive knowledge |
| L3 | Adaptive discoverability |
| L4 | Proactive discovery offers |
| L5 | Anticipatory structural preparation |

These are proposed capability levels, not stages of consciousness or biological evolution. A responsive software object need not possess subjective experience. Proactive offers are not validated evidence, and a local proposal is not permission to publish a global change.

**Bidirectional Discovery** means that a search method can seek relevant knowledge while knowledge structures can improve how they become discoverable to relevant searches. **Collective Discoverability** extends this idea to relations and groups: complementary methods, dependencies and competing alternatives may learn how to be discovered together.

The benefits must be tested against noise, duplicated evidence, maintenance, memory, communication and opportunity costs. Growth may include pruning, expiry, splitting, merging and rollback, not just adding links.

See [MES-004](papers/MES-004-When-Passive-Pieces-Come-Alive.md), [SPEC-004](specs/SPEC-004-In-Place-Growth-and-Discoverability.md) and [EXT-003](extensions/EXT-003-From-Individual-to-Collective-Discoverability.md).

## 6. Triple co-evolution: knowledge, structure and method

MES-SI proposes that three related objects of learning may evolve together:

```mermaid
flowchart TD
    K[Knowledge: what is known] <--> S[Search structure: where and how to localize]
    S <--> M[Search method: how to call and decide]
    M <--> K
    K --> V[Evidence and residuals]
    S --> V
    M --> V
    V --> G[Bounded validation and growth]
    G -. Validated deltas .-> K
    G -. Validated deltas .-> S
    G -. Validated deltas .-> M
```

New knowledge may introduce new associations. Search outcomes may expose inefficient entrances or missing perspectives. Method learning may improve alignment, granularity, call ordering, stopping or growth policies. Each change must be evaluated independently and in combination.

**Anticipatory Structural Preparation** asks whether present computation can improve the conditions of future computation before the next query arrives. Prepared links, groups, local indexes and method descriptors may be useful, but predicted future needs are not evidence that those needs have already occurred. Net value must include construction, validation, maintenance and opportunity costs.

See [MES-005](papers/MES-005-Growing-Search-Intelligence.md), [EXT-002](extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md) and [EXT-004](extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md).

## 7. Brain-inspired thinking, without biological overclaiming

The DBM-oriented design perspective invites us to step outside habits inherited from conventional programming: centralized control, passive data, explicit addressing and strict separation of storage from computation.

Brain functions motivate alternative computational constraints: local processing, limited data movement, selective activation, asynchronous responses, incremental learning and timely action under incomplete evidence. These are design opportunities, not established descriptions of neural implementation. Logical in-place computing does not by itself demonstrate physical memory–compute locality.

An evolutionary question is whether shared danger-triggering mechanisms could have contributed to more general associative discovery. A small cue may activate action readiness before complete object recognition. Multiple cues may converge on a shared trigger, while one trigger may diverge toward several candidate memories or actions.

Possible explanations include direct evolutionary generalization, a shared ancestral mechanism, independent development followed by integration, or merely functional analogy. Feeding, navigation and other adaptive pressures are alternative drivers. Engineering reuse cannot distinguish these biological explanations by itself.

See [MES-006](papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md), [EXT-001](extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md) and TH-013–TH-016 in the [hypothesis registry](research/TESTABLE-HYPOTHESES.md).

## 8. Bottom-up examples

The examples are small synthetic teaching fixtures, not production benchmarks or evidence about the brain. Their embedded code and reported checks provide entry points for reproduction.

| Example | What to investigate |
|---|---|
| [EX-001 — Recognizing an Animal](examples/EX-001-Recognizing-an-Animal.md) | Multi-perspective evidence, ambiguity and incremental insertion |
| [EX-002 — Recognizing a Song from a Fragment](examples/EX-002-Recognizing-a-Song-from-a-Fragment.md) | Relative intervals, sequential perspectives and incomplete observations |
| [EX-003 — Individual versus Group Calling](examples/EX-003-Individual-versus-Group-Calling.md) | Evidence equivalence, logical calls versus propagation costs |
| [EX-004 — A Method That Learns to Be Found](examples/EX-004-A-Method-That-Learns-to-Be-Found.md) | Descriptor changes and held-out method retrieval |
| [EX-005 — From Danger Trigger to Search](examples/EX-005-From-Danger-Trigger-to-Search.md) | Reuse of a trigger kernel across different computational objectives |

No full runtime, production-scale speedup, autonomous method learning or independent biological validation is claimed for this release.

## 9. Specification-first implementation

| Specification | Responsibility |
|---|---|
| [SPEC-001](specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) | K0 reference semantics, evidence identity, snapshots, ranking and residuals |
| [SPEC-002](specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) | Calls, groups, propagation, echoes, completion and cancellation |
| [SPEC-003](specs/SPEC-003-Variable-Granularity-Localization.md) | Alignment, refinement, widening, bounds and optional learned localization |
| [SPEC-004](specs/SPEC-004-In-Place-Growth-and-Discoverability.md) | Growth proposals, validation, budgets, discovery offers and versioned publication |

The four specifications contain 78 proposed conformance checks. They are not a report of 78 passing tests. Implement the smallest profile first, establish correctness against an exhaustive oracle, and only then compare runtime and lifecycle costs.

## 10. Research assets and validation

| Research document | Contents |
|---|---|
| [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) | 26 claims, CE-001–CE-026, with evidence boundaries |
| [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) | 16 hypotheses, TH-001–TH-016 |
| [Open Questions](research/OPEN-QUESTIONS.md) | 24 open questions and seven candidate Relay packages |
| [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md) | Six baselines, six controls and preliminary literature positioning |
| [Validation Roadmap](research/VALIDATION-ROADMAP.md) | 14 work packages, including two foundational packages |
| [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) | 16 addressable candidate structures, SC-001–SC-016 |

The recommended first experiment compares a minimal MES implementation against an optimized inverted index using identical IRs, evidence semantics, correctness requirements and workloads. Measure total work, critical-path latency, memory, communication and update costs. Include dense and sparse activation, skew, missing observations and growth workloads.

Existing inverted indexes, dynamic pruning, associative memory, spreading activation, adaptive indexing, actor systems and case-based reasoning already provide many relevant mechanisms. MES-SI's candidate contribution lies in their testable structural integration and co-evolution, not a claim that every mechanism is new. If a mature implementation satisfies the same contract at lower cost, reuse it.

Engineering validation proceeds from V0 (conformance) through V1 (search kernel), V2 (adaptive localization), V3 (growing discoverability) and V4 (transfer). VB is an independent biological research track. Negative and inconclusive results are legitimate outputs.

## 11. Repository organization

```text
Mountain-Echo-Search-and-Structural-Intelligence/
├── README.md
├── START-HERE.md
├── CONTENTS.md
├── GLOSSARY.md
├── FIGURE-INDEX.md
├── RELAY-INVITATION.md
├── FUTURE-DIRECTIONS.md
├── CHANGELOG.md
├── CITATION.cff
├── .zenodo.json
├── LICENSE
├── papers/       # Six conceptual papers
├── specs/        # Four proposed interface contracts
├── examples/     # Five synthetic teaching labs
├── extensions/   # Four candidate research relays
├── research/     # Six research governance documents
├── figures/      # Eight canonical illustrations
├── relay/        # Incremental Relay Pieces
│   ├── README.md
│   └── RP-001-Multi-Plane-Organizational-Intelligence
│         ├── README.md
│         ├── examples/     # Five synthetic teaching labs
│         ├── specs/        # Four proposed interface contracts
│         ├── extensions/   # Four candidate research relays
│         ├── research/     # Four research governance documents
│         └── figures/      # Four canonical illustrations
│
└── release/      # Release notes and ResearchGate materials
```

This is the intended v0.1.0 layout. Navigation, figure assets and release metadata should be checked against the actual repository before publication. See [FIGURE-INDEX](FIGURE-INDEX.md) for canonical figure names and captions. Illustrations are conceptual, not empirical results.

## 12. Collective Learning and Relay interfaces

MES-SI is intended to be useful beyond object recognition. Candidate applications include scene retrieval, musical fragments, method libraries, strategies, action graphs and residual localization.

Within the Structural Intelligence research program, the following are candidate relay interfaces, not verified integration contracts:

| Research direction | Potential relay |
|---|---|
| SIF / Scoring Tree | Perspective-triggered localization and evidence aggregation |
| SP-READTI / BM-ODWEI | Competitive recognition, active waiting and weak evidence |
| CDE | Bounded structural deltas and state/path exploration |
| WE-SIO / OCSRE | Object-native and in-place computation |
| MET / DGML-IFL | Method retrieval, method learning and counterexample-driven localization |
| SBDI / CEVI | Replaceable plugins and explicit equivalence boundaries |
| Function Tunnel Network / shared triggering | Triggered activation and reusable functional structures |
| SCI-CON / UIERU | Brain-inspired questions and structural relay evolution |

A contributor need not adopt the whole framework. Reproduce a fixture, strengthen a baseline, discover a counterexample, propose a better comparator, test a growth policy or review a biological hypothesis. A small reproducible delta is a valuable Relay.

Begin with [RELAY-INVITATION](RELAY-INVITATION.md), [OPEN-QUESTIONS](research/OPEN-QUESTIONS.md), [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md) or the [relay directory](relay/README.md). Preserve the original evidence, assumptions, resource costs and remaining residuals when reporting changes.

## 13. Citation, license and release status

Suggested citation (before DOI assignment):

> Tan, Sizhe & GPT-Obot. (2026). *Mountain-Echo Search and Structural Intelligence (MES-SI): From Shared Triggering to Growing Discoverability Intelligence*. Version 0.1.0. Open research repository.

Use [CITATION.cff](CITATION.cff) and [.zenodo.json](.zenodo.json) for release metadata once finalized. No DOI is asserted here before assignment. See [CHANGELOG](CHANGELOG.md) and [release notes](release/GitHub-Release-Notes-v0.1.0.md). The intended license is Apache-2.0; verify the license file and third-party material permissions before publication.

DOI: 10.5281/zenodo.24801708

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Let the brain inspire alternative computational structures. Let specifications clarify what is proposed. Let strong baselines and evidence decide what works. Let residuals open the next Relay.**
