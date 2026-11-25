# Beyond Mountain-Echo Search: Multi-Plane Organizational Intelligence

*From Native Object Computing to Independently Evolving Organizational Planes*

**MES-SI Relay Piece RP-001 | MPOI | Initial research proposal**  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**License:** Apache-2.0, inherited from the parent repository

## Abstract

Mountain-Echo Search and Structural Intelligence (MES-SI) introduces a horizontal associative organization over native knowledge objects. This Relay Piece generalizes that arrangement into Multi-Plane Organizational Intelligence (MPOI): the ability to construct, compute within, compare, and evolve multiple organizational planes over a population of native objects. A plane may reorganize existing information, transform its representation, incorporate external evidence, or combine these mechanisms. Its topology and algorithms need not resemble those of the native objects or other planes. Fourier analysis, perspective-triggered associative search, and market-implied credit risk analysis motivate three complementary capabilities: revelation by transformation, localization by reorganization, and falsification by alternative evidence. We propose a minimal plane contract, cross-plane residual and relay semantics, and a constrained method-learning loop for discovering useful computational organizations. The contribution is a specification-first research proposal, not a demonstrated performance advantage, a biological model, or a claim that its constituent mechanisms are novel.

**Keywords:** Structural Intelligence; organizational planes; native object computing; associative localization; Fourier transform; cross-plane residual; evidence provenance; method learning; constrained evolution; Collective Learning.

## 1. From a search mechanism to an organizational principle

MES-SI began with a question: how can a large population of stored knowledge respond selectively to a partial observation without requiring a caller to enumerate every object? Its proposed answer preserves the vertical organization of individual information representations (IRs), while establishing horizontal associations among compatible perspectives. A call can enter an association, activate relevant nodes, and cause local evidence to accumulate at candidate objects.

The horizontal organization is not necessarily a chain. It may be a group, a differential tree, an overlapping network, or another structure. Nor must its routing algorithm reproduce the internal algorithms of the objects. The key insight is that the organization of a population can itself become a computational resource.

Three observations motivate this relay:

1. A second organizational dimension may expose relationships that are difficult to access through the native organization alone.
2. The second dimension should not be bound to one topology or implementation.
3. Its algorithms may remain relatively independent of native object computation, provided that the semantic interfaces are explicit.

The third observation requires a qualification: collecting responses is not the only coupling. Registration, identity, perspective alignment, activation, versioning, and lifecycle changes also cross the boundary. The aim is **semantic coupling with algorithmic decoupling**, not absence of dependencies.

MPOI extends the second dimension to an open population of organizational planes. A plane is a logical computational organization, not necessarily a geometric axis, a physical layer, or an orthogonal coordinate system.

## 2. Overall architecture

![Multi-plane organizational architecture](figures/Fig-001-Multi-Plane-Organizational-Architecture.png)

*Figure 1. Native objects retain their identity and local computational responsibilities while participating in multiple independently organized planes. Cross-plane interfaces permit evidence exchange and computational relay. Planned conceptual illustration.*

Let O be a population of versioned native objects. P0 denotes their native organization. Additional planes P1 through Pn may refer to overlapping subsets of O, their components, or derived entities such as frequency coefficients and financial contracts. Membership need not be one-to-one or exhaustive.

```mermaid
flowchart TD
    O[Native object population]
    O --> A[Associative localization plane]
    O --> B[Transform plane]
    O --> C[Dependency plane]
    X[External observations] --> D[Evidence plane]
    O --> D
    A --> R[Typed cross-plane relay]
    B --> R
    C --> R
    D --> R
    R --> V[Validation and residual localization]
    V --> G[Constrained organizational evolution]
    G -. approved changes .-> A
    G -. approved changes .-> B
    G -. approved changes .-> C
    G -. approved changes .-> D
```

Three levels of intelligence are distinguished:

- Native Object Intelligence: representation, local computation, state change and learning.
- Organizational Plane Intelligence: population-level relationships, specialized computation and organization learning.
- Cross-Plane Intelligence: alignment, evidence exchange, falsification, coordination and evolution across organizations.

Native preservation means preserving authoritative identity, semantics and controlled ownership of state. It does not prohibit legitimate object updates, derived copies, caches, or distributed execution. A plane may propose changes to an object, but its projection does not silently become the authoritative object state.

## 3. Three motivating paths

![Three paths to organizational intelligence](figures/Fig-002-Three-Paths-to-Organizational-Intelligence.png)

*Figure 2. Fourier analysis changes representation; MES-SI changes associative organization; CDS analysis introduces an alternative market evidence channel. These are analogous design patterns, not mathematically equivalent operations. Planned illustration.*

### 3.1 Fourier transform: revelation by transformation

Consider a sampled signal x[n] = sin(2π·5n/N) + 0.5 sin(2π·13n/N), with N = 128. In the time domain the two oscillations are superimposed. The discrete Fourier transform

$$X[k]=\sum_{n=0}^{N-1}x[n]e^{-2\pi i kn/N}$$

represents the same samples using frequency coefficients. For this deliberately bin-aligned example, the nonzero positive-frequency magnitudes are 64 and 32 at bins 5 and 13, with corresponding negative-frequency components. The full complex transform is invertible. Retaining only magnitudes or selected bins generally loses information.

The gain is not creation of new observations. It is computational accessibility: component identification and certain filtering operations become more natural in the transformed representation. Transform construction, storage, windowing, leakage, and inverse conversion must still be accounted for. The appropriate representation depends on the task; the frequency domain is not universally superior.

MPOI treats this as an analogy for discovering a computational organization that exposes structure. It does not imply that arbitrary associative planes possess invertible transforms or orthogonal bases. Nor does it make a historical claim about Fourier's intentions.

### 3.2 MES-SI: localization by reorganization

Suppose fox, cat and dog IRs each contain ear, tail and body perspectives. A native IR preserves the relationships within one animal representation. A horizontal association organizes compatible ear perspectives across animals, possibly subdivided by value neighborhoods. A second association organizes tails.

A query can activate a relevant neighborhood, trigger local comparisons, and return evidence to candidate-specific accumulators. Same-perspective membership is not equality of values. Missing echoes are not negative evidence. Composite relationships may require additional structural verification.

A chain, group or differential tree may implement the same declared retrieval semantics. Their traversal costs, coverage, insertion costs and latency may differ. An exact replacement must preserve the declared candidate and evidence semantics; approximate replacements must expose their exclusions and uncertainty. A shared group address reduces caller-side addressing operations but does not imply constant total work.

This case illustrates an organizational gain without requiring a change in the native IR comparison algorithm. It motivates the interfaces in SPEC-002 and the controlled replacement experiment in EX-002.

### 3.3 CDS: alternative evidence and cross-plane falsification

An AI infrastructure ecosystem may be examined through operating relationships, capital investments, guarantees, contractual dependencies, credit markets and asset valuation. A transaction that supports sales may simultaneously increase contingent liabilities or correlated exposure. The direction of a delta depends on the metric and perspective.

The discussion was inspired by the Groundbrkr article [Mark to Swap: How the Market is Mispricing the AI Boom](https://www.groundbrkr.com/p/mark-to-swap-how-the-market-is-mispricing), supplied by the research initiator. Its reported empirical estimates are not reproduced here or independently verified in this Relay Piece. The following numbers are synthetic and do not describe any real issuer.

| Synthetic issuer | Rating-based five-year PD | Market-model five-year PD | Difference |
|---|---:|---:|---:|
| A | 2% | 6% | +4 percentage points |
| B | 4% | 5% | +1 percentage point |
| C | 3% | 3% | 0 percentage points |

The difference for A may trigger investigation of guarantees, funding dependencies or model assumptions. It is not proof that a rating is wrong. CDS spreads reflect risk premia, liquidity, recovery assumptions, counterparty and market technical factors. Market-implied risk-neutral probabilities and historical or physical default probabilities are not automatically comparable. The table presupposes a declared comparison convention; absent that convention the difference must remain an unresolved alignment question.

A possible relay passes a validated credit-risk scenario to a guarantee exposure model, then to a financing or asset valuation model. Each transition requires its own assumptions and uncertainty. A CDS signal alone does not establish causal propagation or justify an investment decision.

Unlike an invertible transform of existing observations, this plane can incorporate additional market observations. Their independence and incremental predictive value must be tested, not presumed.

### 3.4 What the three paths share — and what they do not

| Path | Organizational change | Potential gain | Critical boundary |
|---|---|---|---|
| Fourier | Representation transform | Computational accessibility | No new observations from an invertible transform |
| MES-SI | Cross-object associations | Selective localization | Coverage, addressing and maintenance costs |
| CDS | Alternative market evidence and relations | Risk revelation and challenge | Model comparability and evidence dependence |

A derived plane uses existing information. An external-evidence plane incorporates additional observations. Hybrid planes may do both. These are provenance categories, not mutually exclusive implementation classes. Derived evidence must not be counted as independent corroboration of its source.

## 4. Nine structural deltas

| ID | Principle | Operational interpretation |
|---|---|---|
| MPOI-SD-001 | Native Object Preservation | Stable identity and authoritative state ownership |
| MPOI-SD-002 | Multi-Plane Organization | Overlapping, task-specific organizations |
| MPOI-SD-003 | Organizational Implementation Neutrality | Replaceable topology and algorithms under contracts |
| MPOI-SD-004 | Semantic Coupling and Algorithmic Decoupling | Explicit interfaces without unnecessary internal dependencies |
| MPOI-SD-005 | Learnable Organizational Planes | Versioned, validated adaptation of plane structure and methods |
| MPOI-SD-006 | Latent Information Revelation | Expose task-relevant structure or incremental evidence |
| MPOI-SD-007 | Cross-Plane Residual | Compare aligned outputs while preserving uncertainty |
| MPOI-SD-008 | Cross-Plane Computational Relay | Typed, traceable transfer between computations |
| MPOI-SD-009 | Organizational Plane Discovery | Generate, evaluate and retire candidate organizations |

These are proposed design principles. Their practical utility and distinctiveness relative to existing approaches remain research questions.

## 5. A minimal organizational plane kernel

Represent a plane as

$$P_i=\langle V_i,R_i,T_i,A_i,M_i,I_i,E_i,G_i\rangle.$$

| Component | Responsibility |
|---|---|
| V — View | Projection, membership, scope and representation |
| R — Relations | Typed associations or dependencies |
| T — Topology | Logical organization and access structure |
| A — Algorithms | Plane-specific computations |
| M — Metrics | Units, objectives, uncertainty and comparison semantics |
| I — Interfaces | Native object and cross-plane contracts |
| E — Evidence | Observations, derived results and provenance |
| G — Governance | Revision, resources, authorization and lifecycle |

A plane may omit irrelevant capabilities explicitly. A Fourier plane need not support calling and echoing; an associative plane need not support inversion. Logical topology does not prescribe physical storage or execution placement.

Candidate records include ObjectRef(object_id, revision), PlaneRef(plane_id, revision), Projection(source_refs, mapping_version, scope), PlaneOutput(metric_id, value, uncertainty, time_scope, provenance), and RelayEnvelope(source, target, payload_type, payload, lineage, budget). These are conceptual contracts to be refined in the four specifications, not an implemented API.

```text
register_object / register_plane
project_object / align_perspective
execute_plane / emit_evidence
compare_plane_outputs / relay_delta
propose_plane / validate_plane / commit_plane / retire_plane
```

A query or relay should identify the relevant snapshot and method revision. Stale projections must be invalidated, refreshed, or explicitly marked stale. Local computation is preferred where it reduces movement or coordination, but physical locality and performance must be measured rather than inferred from the logical diagram.

## 6. Cross-plane evidence, residual and relay

![Cross-plane evidence, residual and relay](figures/Fig-003-Cross-Plane-Evidence-Residual-and-Relay.png)

*Figure 3. Outputs pass through semantic alignment and provenance checks before residual formation and typed relay. Incompatible outputs remain explicit leftovers. Planned illustration; primary specification placement is SPEC-003.*

Let Y_i and Y_j be outputs of two planes. A candidate residual is

$$R_{ij}=D_{ij}(A_{i\rightarrow j}(Y_i),Y_j),$$

where A is an explicit alignment method and D is an appropriate discrepancy measure. The comparison must establish compatible object scope, units, horizon, granularity, conditioning assumptions and metric semantics. Alignment may be lossy; its uncertainty belongs in the result.

Use three outcomes: COMPARABLE, CONDITIONALLY_COMPARABLE and NOT_COMPARABLE. Only the first two permit a residual under their declared conditions. An unaligned difference is an Explicit Leftover, not a numerical score to be forced into a common scale.

Evidence records should preserve source identity, derivation lineage, observation time, reliability assumptions and dependency information. Two planes derived from the same observation do not provide two independent observations. Correlation, missing evidence and conflicts must remain visible.

A residual is a localization opportunity, not automatically a falsification. The discrepancy may arise from a faulty model, stale data, an invalid alignment, a genuine change, or a difference in objectives. A discriminating probe should distinguish these explanations before changing authoritative state.

Cross-plane relay transfers typed outputs, evidence, residuals, triggers, constraints, methods or deltas. A receiving plane validates compatibility and authorization before acting. Feedback cycles require event identity, duplicate suppression, bounded budgets, termination or convergence rules, and protection against repeated amplification of the same evidence. A relay failure must not silently become a successful observation.

## 7. Learning and evolving organizational planes

![Learning and evolving organizational planes](figures/Fig-004-Learning-and-Evolving-Organizational-Planes.png)

*Figure 4. Residual-driven candidate generation, MET method selection, CDE validation, commit or rejection, and subsequent monitoring. Planned illustration; primary specification placement is SPEC-004.*

A persistent residual may indicate not merely a poor parameter or search path, but an inadequate organization of the problem. MET can therefore propose a new perspective, representation, grouping, index, relation, algorithm or relay interface. CDE can treat the plane population as a state container and govern reversible changes.

$$\mathcal P_{t+1}=\mathrm{ValidateAndCommit}(\mathcal P_t,\Delta\mathcal P,E,R,B).$$

Candidate deltas include Create, Split, Merge, Rewire, Replace and Retire. Each proposal identifies its motivating residual, affected dependencies, expected utility, construction and maintenance cost, validation workload, rollback plan and stopping rule. A proposal is not authorization to publish a change.

A candidate lifecycle is: observe residual; localize organizational limitation; generate alternatives; run low-cost probes; compare against existing organizations; validate on held-out workloads; commit or reject; monitor and retire when utility deteriorates. A finite proposal budget and explicit termination prevent uncontrolled proliferation.

One possible utility function is

$$J(P)=\Delta U_{task}+\lambda\Delta U_{evidence}-C_{build}-C_{maintain}-C_{relay}-C_{govern}.$$

All terms must use a declared common utility scale, or be evaluated as separate objectives. Include memory, data movement, update amplification, opportunity cost, validation and retirement. A plane that saves 2 cost units per task but costs 30 units to build and maintain breaks even after 15 comparable tasks, assuming no other costs. This is illustrative arithmetic, not a measured benefit.

The learning objective is broader than selecting an algorithm: **learn what computational organization makes the algorithm useful.** Initially, a small hand-authored candidate library is sufficient to test the loop. Autonomous discovery of novel mathematical representations is a longer-term hypothesis, not a prerequisite for the MVP.

## 8. Brain-inspired constraints and DBM

A familiar person can be recognized by face or voice and recalled through social relationships, shared experiences or action-relevant contexts. Such functional observations motivate asking whether multiple overlapping organizations can support selective activation and flexible behavior. They do not establish that brains contain discrete software-like planes or IR trees.

Brain-inspired design and DBM encourage exploration beyond habitual assumptions of centralized control, passive data, fixed addressing and a single organization. Candidate constraints include local computation, limited movement, selective activation, asynchronous responses, weak evidence, incremental plasticity and timely decisions under resource limits.

Shared danger triggering and function tunnels provide a possible functional relay from earlier MES-SI work. The biological origins, neural implementation and evolutionary relationships require independent neuroscience evidence. Engineering success cannot validate those biological claims by itself.

## 9. Bottom-up validation program

The five planned examples form a progression from representation to organization learning.

| Example | Minimal experiment | Main controls |
|---|---|---|
| EX-001 Fourier | Synthetic two-frequency signal; component recovery and filtering | Direct time-domain method, reconstruction error, transform cost |
| EX-002 MES-SI | Same IRs and query semantics with chain, group and tree adapters | Optimized inverted index, exhaustive oracle, coverage and update cost |
| EX-003 CDS | Synthetic issuer and guarantee network; aligned credit discrepancy and scenario relay | Rating-only model, market-only model, combined model, shared-evidence control |
| EX-004 Method learning | Same method library organized by function, prerequisites, paths and residuals | Flat retrieval, conventional indexed retrieval, held-out tasks |
| EX-005 Plane discovery | Repeated scheduling workload; candidate time, resource and dependency planes | Fixed indexes, adaptive indexing, identical workload and resource budget |

No experiment is reported as completed in this paper. The Fourier coefficients and break-even example are analytical illustrations. The financial data are synthetic. Companion examples will distinguish executable fixtures from proposed experiments.

### 9.1 Testable hypotheses

| ID | Hypothesis | Falsification signal |
|---|---|---|
| H-001 | Alternative organization improves task accessibility | No net cost or quality gain at equal task semantics |
| H-002 | Plane algorithms can be replaced without changing native algorithms | Replacement requires invasive native changes |
| H-003 | Multi-plane organization improves localization | No recall/cost improvement over strong indexes |
| H-004 | Alternative planes reveal useful latent structure | No incremental detection benefit after controls |
| H-005 | Aligned residuals improve falsification | False alarms or localization errors offset benefits |
| H-006 | Typed relay improves composite computation | Coordination costs or errors dominate |
| H-007 | Plane learning improves method discovery | Held-out method retrieval or transfer does not improve |
| H-008 | MET discovers useful candidate planes | Candidate generation yields no positive net utility |
| H-009 | CDE governs bounded plane evolution | Budget violations, nontermination or failed rollback |
| H-010 | Plane contracts transfer across domains | Domain-specific rewrites outweigh reuse |

Predeclare quality thresholds, resource budgets, workload splits and measurement rules before testing. Report latency distributions, total work, memory, build/update costs, communication, coverage, errors and uncertainty as relevant. Use ablations to isolate the value of external evidence, representation change, routing, relay and adaptive selection. Negative results are valuable Relay outputs.

### 9.2 Related-work boundaries

Secondary indexes, materialized views, adaptive indexing, multi-view learning, multiplex networks, feature transformations, event-driven systems and dataflow architectures already address important parts of this proposal. A strong comparison must include optimized conventional alternatives, not just an unindexed native scan. The candidate contribution is the integration of plane discovery, explicit semantic contracts, cross-plane residuals, relay and constrained evolution. A systematic literature review and novelty assessment remain open.

Useful starting references for later review include the Stanford *Introduction to Information Retrieval* (https://nlp.stanford.edu/IR-book/), Cooley and Tukey's 1965 FFT paper (https://doi.org/10.1090/S0025-5718-1965-0178586-1), and the survey *Multilayer Networks* by Kivelä et al. (https://doi.org/10.1093/comnet/cnu016). These are orientation references, not a completed related-work survey or a priority claim.

## 10. Relay interfaces with the SI research family

| Research direction | Candidate interface |
|---|---|
| WE-SIO / OCSRE | Native object representation and local computation |
| MES-SI | Perspective associations, calling, echo and discoverability |
| CEVI | Bounded semantic and metric alignment |
| DGML-IFL | Discriminating probes, falsification and residual localization |
| SP-READTI | Weak evidence, competition and active waiting |
| MET | Method and organizational candidate generation |
| CDE | Reversible, resource-constrained structural evolution |
| SIF | Integration context for specialized computational plugins |

These are proposed architectural relationships, not claims of existing runtime interoperability. A first implementation should use adapters and small conformance fixtures before attempting broad integration.

## 11. Explicit leftovers and research priorities

The most important unresolved questions are: how to discover a useful perspective without exhaustive search; how to distinguish organizational inadequacy from model error; how to align non-isomorphic projections; how to maintain consistent revisions cheaply; how to prevent double counting and cyclic amplification; how to assign credit to a plane in a multi-plane computation; and how to retire a plane safely when other planes depend on it.

A resource-conscious sequence is to establish semantic conformance first, demonstrate one interchangeable associative plane second, test cross-plane evidence and relay third, and only then attempt automated plane discovery. A simple conventional index or fixed view may win. That outcome should be preserved rather than hidden by adding complexity.

## 12. Companion documents and reading path

The following files constitute the planned RP-001 research package. Links are intentional forward references until the corresponding assets are generated.

**Specifications:** [SPEC-001 Kernel](specs/SPEC-001-Organizational-Plane-Kernel.md), [SPEC-002 Interfaces](specs/SPEC-002-Native-Object-and-Plane-Interfaces.md), [SPEC-003 Evidence and Relay](specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md), [SPEC-004 Evolution](specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md).

**Examples:** [EX-001 Fourier](examples/EX-001-Fourier-Transform-as-an-Alternative-Computational-Plane.md), [EX-002 MES-SI](examples/EX-002-Mountain-Echo-Search-as-a-Secondary-Organizational-Plane.md), [EX-003 CDS](examples/EX-003-CDS-and-Cross-Plane-Credit-Risk-Revelation.md), [EX-004 Method Learning](examples/EX-004-Method-Learning-across-Organizational-Planes.md), [EX-005 Plane Discovery](examples/EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md).

**Extensions:** [EXT-001 Brain-Inspired Computing](extensions/EXT-001-Multi-Plane-Intelligence-and-Brain-Inspired-Computing.md), [EXT-002 MET](extensions/EXT-002-MET-and-Organizational-Plane-Discovery.md), [EXT-003 Falsification](extensions/EXT-003-Cross-Plane-Falsification-and-Residual-Localization.md), [EXT-004 CDE](extensions/EXT-004-CDE-and-the-Evolution-of-Organizational-Planes.md).

**Research governance:** [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md), [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md).

Parent research: [MES-SI repository root](../../README.md), [Relay registry](../README.md). This piece inherits parent citation and licensing governance; no independent DOI or publication date is asserted.

## 13. Conclusion and invitation to Collective Learning

MES-SI makes knowledge discoverability a computational responsibility. MPOI extends this insight to the organization of knowledge populations and the relationships between their organizations. An object may remain native while its associations, representations and computational interfaces evolve. Different planes may expose different regularities, challenge one another's outputs, and relay validated results. The next step is to learn when creating a new plane is preferable to improving computation inside an existing one.

A contributor need not accept the entire framework. One well-bounded counterexample, one reproducible adapter comparison, one useful alignment method, or one validated plane-discovery experiment can advance the research. Record the claim, baseline, assumptions, evidence, cost, residual and next relay. Preserve failed proposals as learning assets.

> Preserve the objects.  
> Liberate their organizational structures.  
> Let intelligence learn how to create new computational spaces.

