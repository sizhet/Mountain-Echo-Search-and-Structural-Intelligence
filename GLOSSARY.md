# GLOSSARY — Mountain-Echo Search and Structural Intelligence (MES-SI)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Working terminology; proposed computational semantics, not a biological ontology

## 1. How to use this glossary

This glossary connects the accessible mountain-echo metaphor to implementable search contracts and research questions. Terms are grouped by computational responsibility. Definitions describe the MES-SI usage, not universal definitions across disciplines. For normative requirements, the applicable SPEC takes precedence. For empirical status, consult [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) and the [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md).

## 2. Representation and addressing

| Term | Working definition |
|---|---|
| Mountain-Echo Search (MES) | Search through perspective-triggered association, local response and candidate-associated evidence accumulation. The metaphor does not prescribe a physical topology. |
| MES-SI | Mountain-Echo Search and Structural Intelligence: a research program extending MES toward adaptive localization, growing discoverability and co-evolving search methods. |
| IR | Intermediate representation of accumulated or observed information. In MES it may be a tree or richer structure; it does not mean inverted retrieval. |
| Knowledge IR | A stored, identifiable and revisioned representation of a knowledge body, containing perspective nodes and potentially structural relations. |
| Knowledge body / entity | The owner of a representation and its associated evidence or discovery state. It need not be an autonomous software agent. |
| Perspective | A defined dimension or way of observing, comparing or organizing information, with a value schema and comparator semantics. |
| Perspective identity | The identity of the comparison dimension, distinct from the observed value within it. |
| Perspective value | A particular observation or stored value under a perspective, such as ear shape under an ear-shape perspective. |
| Perspective node | An identifiable occurrence of a perspective and value within a knowledge IR, with ownership and provenance. |
| Observation | A query-scoped perspective value with weight and reliability; not necessarily a verified fact. |
| Vertical IR structure | Internal organization of a knowledge body, including its components, relations and hierarchy. |
| Horizontal association | A relation across knowledge IRs that enables relevant nodes to be reached together or through one another. |
| Cross-tree chain | The initial conceptual form of horizontal associations linking corresponding perspective nodes. A logical chain need not be implemented as a linear linked list. |
| Value neighborhood | A set or region of values related under an explicit comparison rule. Membership does not establish equality. |
| Association entrance | A routable entry into an association structure, such as a bucket, index key, graph node or group address. |
| Addressability | The ability to refer to a structure through an available identifier or routing mechanism. |
| Discoverability | The ability to be found under relevant tasks, observations and resource constraints, even when the caller does not know the exact identity. |
| Meta-localization | Finding the appropriate perspective, comparator or association entrance before searching its values. K0 assumes explicit perspective IDs; learned meta-localization remains open. |
| Composite perspective | A comparison dimension that incorporates multiple components or relations, rather than treating all features as independent. |
| Sequential perspective | A comparison dimension that preserves relevant order, timing or transition structure, as in musical fragments. |

Primary references: [MES-002](papers/MES-002-The-Mountain-Echo-Search-Skeleton.md), [SPEC-001](specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md), [SPEC-003](specs/SPEC-003-Variable-Granularity-Localization.md).

## 3. Calling, triggering and echoing

| Term | Working definition |
|---|---|
| Query | A search request containing observations, a snapshot, a budget and a policy version. |
| Trigger | A condition or signal that initiates a computation or changes readiness. A trigger need not be a search request. |
| Calling | A query-associated request to activate a specified entrance or scope. |
| Calling Intelligence | The proposed capability to select what, when, where and at what granularity to call, subject to cost and evidence needs. |
| Activation | A bounded event that makes a node or structure eligible to participate in computation. Activation is not proof of relevance. |
| Individual Calling | Addressing individual targets or entrances separately. |
| Parallel Individual Calling | Scheduling multiple individually addressed calls concurrently. Parallelism is a scheduling property. |
| Group Calling | Addressing a group through a shared logical entrance without requiring the caller to enumerate every member. |
| Hierarchical Group Calling | Routing through nested group entrances with bounded expansion and duplicate suppression. |
| Shared Trigger | A common condition or signal capable of activating multiple relevant structures. It may be implemented with group routing, broadcast or other mechanisms. |
| Convergent Triggering | Multiple cues contributing to a common trigger or readiness decision. |
| Divergent Activation | One trigger activating multiple candidate structures or functions. |
| Echo | A structured query-associated response with source, candidate, observation, evidence, status and provenance. |
| Echo Intelligence | The proposed capability to decide whether, when and how to respond, filter or aggregate echoes while preserving evidence semantics. |
| Echo envelope | A transport container for one or more responses; an envelope is not an independent observation. |
| Individual / Filtered / Grouped / Hybrid Echo | Response policies returning individual responses, selected responses, grouped responses or a combination. These policies are independent of calling mode. |
| Calling and Echo Implementation Neutrality | The principle that the architecture does not require a specific routing topology, scheduling model or response organization. |
| Completion | A terminal report about a call's execution, not necessarily about the completeness of the search space. |
| Propagation budget | A limit on traversal, events, time or other resources consumed by activation. |
| Cancellation fence | A boundary preventing late responses from modifying a finalized result. |

Primary reference: [SPEC-002](specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md). See also [EX-003](examples/EX-003-Individual-versus-Group-Calling.md).

## 4. Evidence and recognition

| Term | Working definition |
|---|---|
| Evidence | Information bearing on a candidate under an observation and comparison contract. Evidence may support or oppose a candidate. |
| Evidence polarity | The direction of support or opposition, distinct from reliability and availability. |
| Weak evidence | Limited or uncertain support or opposition that should not automatically be discarded or treated as decisive. |
| Reliability | A declared factor expressing confidence in an observation or evidence source under the applicable policy; not necessarily a calibrated probability. |
| Weight | The importance assigned to an observation in a scoring policy, distinct from reliability. |
| Candidate | A knowledge body considered for recognition or retrieval. An activated candidate is not necessarily a valid match. |
| Candidate accumulator | Query-scoped state owned by or associated with a candidate, retaining evidence by observation and revision. |
| In-place evidence computing | Computing evidence logically at the relevant knowledge structure rather than requiring all raw information to be fetched into a separate search procedure. |
| In-place accumulation | Maintaining candidate-associated evidence state; global ranking may still require coordination. |
| Logical in-place computing | Ownership and placement in the computational model, independent of actual machine layout. |
| Physical in-place computing | Execution near or within the physical storage or hardware representing the knowledge. Requires separate measurement. |
| Deduplication | Preventing repeated deliveries or overlapping routes from multiplying the same observation's contribution. |
| Coverage | The extent of requested evidence actually evaluated under a declared scope. Coverage is distinct from score. |
| Unknown evidence | Evidence not established because it is missing, unavailable, unvisited, filtered or otherwise unresolved. It must not silently become negative evidence. |
| Conflicting evidence | Incompatible evidence requiring explicit reconciliation or preservation as a residual. |
| Competitive recognition | Comparing candidates using evidence, coverage, constraints and stopping policies. |
| Early recognition / early stopping | Returning a decision before all possible computation completes. Exact claims require valid bounds; heuristic decisions must be labeled. |
| Active Waiting | Deliberately retaining a provisional decision while awaiting potentially discriminating evidence within a resource budget. |
| Golden Residual | A particularly informative unresolved question or missing observation that may discriminate among competing candidates. Candidate SI relay terminology. |
| Bound certificate | A justified, scope- and version-specific guarantee used to bound remaining candidate scores or search possibilities. |
| Residual | An unresolved discrepancy, uncertainty, missing capability or failure that may guide further search or structural change. |

For K0, the score is the sum of weight × reliability × signed evidence over unique evaluated observations. Unknown contributions are not asserted to be zero evidence. Partial scores are not calibrated probabilities. See [SPEC-001](specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md) and [SPEC-003](specs/SPEC-003-Variable-Granularity-Localization.md).

## 5. Localization and granularity

| Term | Working definition |
|---|---|
| Localization | Restricting computation to a relevant region, candidate set, structure or path. |
| Perspective-Triggered Associative Localization | Localization initiated through perspective-sensitive association entrances and bounded activation; a candidate SIF localization structure. |
| Differential tree | A hierarchical structure that partitions or organizes values using comparison or difference criteria. An optional localizer, not a requirement of MES. |
| Variable-granularity localization | Choosing and revising the resolution of a search, including coarse, fine and overlapping scopes. |
| Alignment | Establishing how an observation and a stored representation can be compared under a declared method. |
| Localization plan | A versioned selection of entrances, scopes, budgets and guarantees for search execution. |
| Refinement | Narrowing or increasing the resolution of a current search region. |
| Widening | Expanding the search scope when evidence or guarantees are insufficient. |
| Branching | Exploring multiple plausible regions or alignment alternatives. |
| Switching | Changing localization strategy or structure when the current one is inadequate. |
| Exhaustive / Approximate / Unknown guarantee | Declared search coverage semantics. Exhaustive refers to a defined scope; approximate may omit candidates; unknown makes no completeness guarantee. |

A local alignment need not finish before global recognition if the decision policy and remaining-evidence guarantees permit stopping. See [MES-003](papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md).

## 6. Growing knowledge and discoverability

| Term | Working definition |
|---|---|
| In-place growth | Incrementally proposing and validating changes near their logical owners, without requiring wholesale reconstruction. Publication still requires consistency and authorization. |
| Discoverability Intelligence | The proposed capability of knowledge structures to improve how they are located, activated and recognized. |
| Growing Discoverability Intelligence | Discoverability that changes through accumulated experience, validated structural updates and feedback. |
| Individual Discoverability | How effectively a particular knowledge body is found under relevant conditions. |
| Bidirectional Discovery Intelligence | Search actively seeks knowledge while knowledge structures actively participate in their own discovery. It does not imply consciousness or unrestricted agency. |
| Collective Discoverability Intelligence | Learning how related, complementary or competing knowledge bodies can be found together through useful group structures. |
| Discovery descriptor | A versioned representation of a knowledge body's applicability or discovery conditions. |
| Discovery subscription | A bounded registration of interest in specified triggers or conditions. |
| Discovery signal | An offer or readiness notification that may initiate search; not itself an Echo or proof of a match. |
| Anticipatory Structural Intelligence | Preparing validated structures or capabilities for possible future tasks before those tasks arrive. Benefits must be assessed net of preparation, maintenance and opportunity costs. |
| Preparation opportunity | A candidate future-oriented structural change with a declared expected use, scope, horizon and cost. |
| Growth Delta | A proposed versioned change to knowledge, association, descriptor or policy state, with validation and rollback information. |
| Delta bundle | A coordinated set of changes that must satisfy shared consistency requirements before publication. |
| Growth budget | Resource limits governing proposals, validation, publication and maintenance. |
| Snapshot isolation | Keeping a query's view consistent while later revisions are proposed or committed. |
| Retirement | Removing or disabling outdated, harmful or uneconomic discovery structures under a controlled policy. |
| Triple Co-Evolution | The proposed mutual adaptation of knowledge (K), search structure (S) and search method (M), not a guarantee that every update improves all three. |

### 6.1 Capability levels (conceptual)

| Level | Capability |
|---|---|
| L0 | Passive: stored knowledge is accessed externally. |
| L1 | Addressable: knowledge has usable discovery entrances. |
| L2 | Responsive: knowledge participates in query-associated computation. |
| L3 | Adaptive: discovery conditions can change with validated experience. |
| L4 | Proactive: bounded discovery signals can be initiated by knowledge structures. |
| L5 | Anticipatory: structures can prepare for possible future discovery. |

These levels are design vocabulary, not a biological scale, maturity certification or mandatory progression. See [SPEC-004](specs/SPEC-004-In-Place-Growth-and-Discoverability.md), [MES-004](papers/MES-004-When-Passive-Pieces-Come-Alive.md), [MES-005](papers/MES-005-Growing-Search-Intelligence.md), [EXT-003](extensions/EXT-003-From-Individual-to-Collective-Discoverability.md) and [EXT-004](extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md).

## 7. Brain-inspired thinking and SI Relay vocabulary

| Term | Working definition |
|---|---|
| DBM-oriented design perspective | The brain-inspired research perspective used here to reconsider conventional programming assumptions. No expanded acronym or neural implementation is imposed by MES-SI. |
| Brain Servo / Brain Unit (BU) | A conceptual functional computing unit in the broader SI research vocabulary; not a claimed anatomical unit. |
| Brain-inspired design constraint | A computational constraint motivated by observed brain functions, such as limited data movement, local processing, selective activation or timely response. |
| Action readiness | Preparation to respond under uncertainty, which may precede precise object recognition. Readiness is not authorization to execute an action. |
| Subject-state-driven calling | Calling influenced by internal needs, goals or state as well as external observations. |
| Trigger CCC | Earlier SI terminology for contextual conditions and control governing triggering. |
| Bi-Source CCC | Trigger evaluation using both external evidence and internal subject state. |
| Function Tunnel Network (FTN) | Earlier SI research on activation and reuse of connected functional structures; candidate relay to MES, not a required kernel component. |
| Tunnel Switching | Candidate switching between functional structures under changing conditions. |
| Survival-driven SI evolution hypothesis | The conjecture that survival-related triggering contributed to later associative search capabilities. Alternative origins remain open. |
| SI / SIF | Structural Intelligence / Structural Intelligence Framework: the broader research context for composable intelligent structures. |
| MET | Method Evolution and Transfer: learning, adapting and transferring methods, including how to discover and use them. |
| CDE | Constrained Delta Evolution: candidate structural evolution and path-search mechanism under explicit constraints. |
| WE-SIO / OCSRE | World-entity and object-centric structural intelligence research directions, relevant to object-native computation and local growth. |
| SP-READTI | Related subject-perspective residual/evidence research direction, relevant to competition, early recognition and active waiting. |
| DGML-IFL | Dynamic-growing method learning and iterative falsification/localization; relevant to learning from counterexamples. |
| CEVI | Related equivalence and validation research direction, relevant to alignment and scope-bounded equivalence claims. |
| SCI-CON | Related consciousness research direction; MES responsiveness alone implies no consciousness. |
| Method Retrieval Kernel | A candidate application of MES for locating methods and historical solution paths under task-specific perspectives. |
| Solution Intelligence | Capability to solve a task. |
| Discovery Method Intelligence | Capability to learn and improve the procedure by which useful knowledge or methods are found. |
| Relay | A bounded contribution that transfers, validates, extends or challenges a research structure. |
| Collective Learning | Cumulative research through independently useful, traceable contributions, including negative results. |

See [MES-006](papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md), [EXT-001](extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md) and [EXT-002](extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md). Upstream terminology and interfaces require independent version alignment.

## 8. Profiles and research governance

| Identifier | Meaning |
|---|---|
| K0 | Minimal reference kernel with explicit perspectives and bounded, synchronous search semantics. |
| G0–G2 | Calling profiles: explicit groups, hierarchical/overlapping bounded routing, asynchronous cancellation. |
| E0–E1 | Echo profiles: lossless transport grouping and semantic aggregation. |
| L0–L2 (SPEC-003) | Localization profiles: direct adapter, fixed differential/bucket localization, adaptive multi-branch localization. These are distinct from the L0–L5 discoverability capability levels. |
| GR0–GR2 | Growth profiles: incremental insertion, residual-driven learning, proactive/anticipatory preparation. |
| CE / TH / OQ / SC / WP | Claim and evidence / testable hypothesis / open question / structural claim / validation work package identifiers. |
| B0–B5 / C1–C6 | Baselines and supplementary controls; see the baseline registry. |
| V0–V4 / VB | Progressive engineering validation stages and independent biological research. |
| Conformance Before Runtime | Establish semantic correctness before interpreting runtime optimization results. |
| Residual-First | Treat unresolved discrepancies and failures as explicit inputs to further research. |
| Explicit Leftover | A recorded unresolved issue, excluded capability or unvalidated assumption. |
| Minimum Viable Validation (MVV) | The smallest experiment capable of discriminating between meaningful competing claims. |
| Structural Delta | A specified difference in computational organization or behavior, whose novelty and utility require separate assessment. |

Evidence statuses: **D** defined; **A** analytical; **F** fixture-supported; **H** engineering hypothesis; **B** biological hypothesis; **O** open. These are categories, not a linear confidence scale. See [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), [Open Questions](research/OPEN-QUESTIONS.md), [Baselines](research/BASELINES-AND-RELATED-WORK.md) and [Validation Roadmap](research/VALIDATION-ROADMAP.md).

## 9. Distinctions to preserve

- Same perspective does not mean same value; similar values do not establish object identity.
- Group addressing does not imply parallel execution or constant total work.
- An association or activation is not evidence of a match; an echo is not necessarily positive evidence.
- Silence, timeout and budget exhaustion do not establish absence.
- Local evidence accumulation does not eliminate the need for global comparison.
- A discovery offer does not authorize execution; future preparation does not constitute future evidence.
- A growth proposal is not a committed revision; learning is not necessarily improvement.
- Logical in-place computing does not establish physical locality or energy savings.
- A computational analogy does not establish a biological mechanism or evolutionary history.
- A defined structural combination does not establish originality or superiority over existing methods.

## 10. Terminology maintenance

Use stable identifiers when revising definitions. Record the affected SPEC, examples, evidence and compatibility implications. Preserve earlier meanings when necessary for reproducing experiments. Proposed terminology changes should include a motivating residual and a minimal example distinguishing the old and new meanings. Do not silently change comparison semantics under an existing version.

This glossary is a living navigation aid, not an additional normative specification. For unresolved terms, consult [OPEN-QUESTIONS](research/OPEN-QUESTIONS.md) or contribute a bounded terminology Relay.

> Make distinctions explicit. Make structures addressable. Make evidence traceable. Make the next Relay possible.
