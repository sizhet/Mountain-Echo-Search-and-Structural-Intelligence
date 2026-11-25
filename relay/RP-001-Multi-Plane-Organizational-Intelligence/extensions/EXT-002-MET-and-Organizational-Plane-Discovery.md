# EXT-002 — MET and Organizational Plane Discovery

*From Learning Methods within Computational Spaces to Learning How to Create Computational Spaces*

**MES-SI Relay Piece RP-001 | Multi-Plane Organizational Intelligence (MPOI)**  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0  
**Status:** Exploratory extension; proposed learning architecture and validation program  
**License:** Apache-2.0, inherited from the parent repository

## Abstract

Method Evolution and Transfer (MET) investigates how intelligence can discover, adapt, validate and reuse methods rather than merely accumulate task-specific answers. MPOI extends the learning target to the computational organization within which methods operate. A failed search may indicate an inadequate method, but it may also indicate that a useful method or object is inaccessible through the current organization. This extension proposes Organizational Plane Discovery as a residual-driven method-learning problem. It distinguishes method execution, method discoverability and the discovery of new computational spaces; introduces reusable discovery-method records and a bounded proposal–probe–validation loop; and examines transfer, counterexamples, credit assignment and lifecycle costs. The goal is not unrestricted structural generation, but learning when and how to reorganize computation under explicit semantic, evidence, resource and authority constraints.

## 1. Research position

A computational problem is ordinarily presented together with an implicit organization: a table, graph, sequence, vector space, search tree or collection of executable methods. That organization determines which operations are inexpensive, which relationships are readily visible and which questions are difficult to formulate.

The [core paper](../RP-001-Beyond-Mountain-Echo-Search.md) proposes that these organizations can themselves be objects of intelligence. The native population remains identifiable while alternative organizations expose different computational opportunities. MET can learn not only a solver but also a procedure for recognizing when a different organization is appropriate.

Three questions should be separated:

1. Given a computational space, which method should solve the task?
2. Given a method population, which organization makes useful methods discoverable?
3. Given a recurring limitation, which computational space should be constructed, adapted or retired?

The third question is a meta-level learning problem, not a claim of unlimited self-improvement. A useful answer may be an existing index, a conventional transform, a revised query plan or no change at all. Novelty is not an acceptance criterion.

This extension elaborates MPOI-SD-005 and SD-009, especially H-007 (method discovery), H-008 (plane discovery) and H-009 (bounded evolution). It is non-normative; [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md) remains the governing K2 contract.

## 2. Three learning targets and their boundaries

| Learning target | Native learning object | Candidate output | Validation target |
|---|---|---|---|
| Method Learning | Executable method and its contract | New or adapted method | Task correctness and utility |
| Method Discoverability Learning | Method descriptors and access relationships | Better retrieval organization | Recall, precision, eligibility and access cost |
| Organizational Plane Learning | Plane descriptor, topology, algorithms and interfaces | New or revised computational organization | Semantic validity and lifecycle utility |

These targets can interact without being conflated. A better method descriptor does not automatically improve the method's executable behavior. A new plane can expose a useful method without inventing it. A new solver may improve task performance without any new plane.

Method objects can carry discovery-oriented descriptors such as function, ordered solution path, prerequisites, cost model, failure signature, evidence and applicability boundary. These descriptors remain versioned projections or authorized metadata. A learner must not silently change an executable method's meaning in order to make it easier to retrieve.

The recursive opportunity is that discovery methods themselves can become native method objects. A library of organization-building methods may be indexed by the residuals they address, their prerequisites and their successful adaptation paths. Recursion must be bounded by the same budget and termination policies as ordinary computation.

## 3. Organizational Residual as a discovery entrance

An Organizational Residual is an observed or hypothesized gap attributable to the way computation is organized. Attribution is a hypothesis until tested. A task failure alone does not identify its source.

| Observed symptom | Competing explanations | Candidate low-cost probe |
|---|---|---|
| Repeated expensive scans | Missing index; poor query plan; unsuitable workload | Temporary grouping versus optimized scan |
| Missed transferable methods | Poor descriptors; missing method; wrong eligibility rule | Path retrieval against exhaustive eligibility oracle |
| Recurrent mixed-signal ambiguity | Inadequate representation; noise; nonstationarity | Transform or local time-frequency probe |
| Contradictory risk assessments | Different conditioning; stale evidence; model error | Align horizon, assumptions and provenance |
| Excessive update work | Over-materialization; skew; stale dependencies | Incremental maintenance versus retirement |
| Slow multi-plane response | Relay overhead; duplicate evidence; expensive native operations | Profile each stage and remove redundant routes |

A DiscoveryOpportunity, as defined in SPEC-004, binds the task scope, snapshot, residuals, leftovers, baselines, competing explanations and resource budget. A discovery learner should prefer probes that discriminate between explanations, not merely those that make its favored proposal look successful.

A useful diagnostic decomposition is to ask whether the deficit lies in observation, representation, organization, algorithm, coordination, resources or task feasibility. These categories overlap; they are not an additive numerical decomposition unless a validated attribution model exists. Unresolved attribution remains an ExplicitLeftover.

## 4. Learning discovery methods rather than storing successful planes

A plane descriptor describes an organization. A discovery method describes a reusable procedure for deciding whether and how to construct one. The distinction matters for transfer: a successful grouping in one scheduling system may not be reusable as a concrete group structure in another, but its discovery procedure may transfer.

A candidate discovery-method record is an optional MET-side projection, not a new required kernel record:

```text
DiscoveryMethodRecord(
    method_ref, revision, opportunity_signature,
    applicability_conditions, required_capabilities,
    proposal_operator_refs, ordered_discovery_path,
    probe_templates, expected_benefit_model,
    cost_model, known_failure_signatures,
    validated_scope, evidence_refs, counterexample_refs,
    unresolved_leftovers
)
```

Its ordered discovery path is particularly important. For example:

```text
observe repeated scans
  -> identify stable query perspective
  -> estimate selectivity and update frequency
  -> propose grouping and index alternatives
  -> compare against optimized native execution
  -> validate membership and lifecycle costs
  -> publish, defer or reject
```

The path captures why the organization was considered, which alternatives were eliminated and which constraints made the result valid. It is more informative for method learning than a list of final successful plane types.

MET-style Method Transfer Units (MTUs) may slice such paths into reusable units: a selectivity probe, an alignment gate, a maintenance-cost estimator or a counterexample generator. This is a proposed mapping to MET, not a replacement for its existing contracts. A transferred MTU must preserve prerequisites, output semantics and validation obligations.

## 5. A bounded discovery-method library

| Candidate family | Structural operation | Applicability signal | Failure boundary |
|---|---|---|---|
| Perspective extraction | Expose a component or relation | Repeated access to a stable attribute | Attribute lacks task relevance |
| Grouping and indexing | Build shared addresses | Selective repeated queries | High update or skew costs |
| Differential localization | Organize by value or distance | Ordered or metric-like comparisons | Invalid metric or weak pruning |
| Transform | Change representation or basis | Hidden structure under current coordinates | Loss, leakage or invalid assumptions |
| Relational projection | Build graph or hypergraph | Dependencies dominate task semantics | Spurious edges or stale relationships |
| External evidence adapter | Introduce another observation source | Persistent evidence insufficiency | Incomparable or dependent evidence |
| Relay reorganization | Change computation dependencies | Repeated coordination bottlenecks | Cycles, duplicated evidence or overhead |
| Simplification | Merge, retire or reuse structures | Low utilization or redundant planes | Loss of required coverage |

A discovery method may compose these operators. For instance, extract a solution-path perspective, normalize its operation vocabulary, group methods by path signatures, and add a prerequisite gate. Each step needs a loss declaration where relevant. A composed proposal does not become valid merely because its individual operators are familiar.

The library is intentionally open. Conventional database design, feature engineering, query optimization and adaptive indexing are legitimate sources of operators and strong comparison baselines.

## 6. MET–CDE learning loop

![Learning and evolving organizational planes](../figures/Fig-004-Learning-and-Evolving-Organizational-Planes.png)

*Figure 4 (planned). Discovery methods generate organizational proposals; CDE constrains exploration and publication; outcomes return to the learning library.*

```mermaid
flowchart TD
 A[Observe task and organization] --> B[Localize residual and competing explanations]
 B --> C[Retrieve discovery methods]
 C --> D[Generate bounded proposals including no change]
 D --> E[Low-cost discriminating probes]
 E --> F[Isolated comparative trial]
 F --> G{SPEC-004 validation gates}
 G -->|Pass and authorized| H[Commit versioned plane delta]
 G -->|Fail or inconclusive| I[Reject or defer with leftovers]
 H --> J[Monitor realized utility and drift]
 I --> K[Archive paths and counterexamples]
 J --> K
 K --> C
```

MET proposes; CDE governs the exploration of versioned organizational states. The responsibilities may be distributed among native objects, plane-local learners and shared learning units. No centralized brain unit is required by this extension.

The loop uses the existing SPEC-004 operations `propose_plane`, `propose_plane_delta`, `plan_trial`, `run_trial`, `validate_plane`, `commit_plane` and `review_plane`. DiscoveryMethodRecord supplies an optional learning-side representation referenced by `method_ref` in PlaneProposal. It does not bypass any validation gate.

Candidate generation can use deterministic rules, retrieval, learned ranking, human design or LLM-generated proposals. A generated descriptor or implementation is untrusted until validated. Predicted utility is not measured evidence. Trial and held-out evaluation must be separated where generalization is claimed.

CDE supplies finite candidate and depth limits, shared resource accounting, path-specific delta non-reuse, bounded feedback and explicit stop reasons. The no-change candidate remains feasible whenever the current state is valid. Repeated failed probes must not reset the parent budget by changing proposal identifiers.

## 7. Bottom-up transfer fixture: discovering a path plane

[EX-004](../examples/EX-004-Method-Learning-across-Organizational-Planes.md) demonstrates a manually constructed solution-path plane. The following proposed follow-up asks whether a discovery procedure can identify the need for such a plane.

**Source episode:** domain-oriented method retrieval misses eligible cross-domain candidates. An exhaustive oracle reveals that relevant methods share ordered operations and compatible prerequisites. The discovery procedure proposes a normalized path index and validates it against domain retrieval, exhaustive retrieval and a conventional multi-field index.

**Target episode:** a software diagnostic method library uses different domain labels but includes recurring split–test–narrow paths. Transfer the discovery procedure, not the source index or the source methods. Re-establish operation equivalence, check the target prerequisite vocabulary, construct a temporary projection and compare against the target oracle.

**Counterexample:** two methods have identical path labels but one assumes monotonicity while the target task violates it. A path match is only localization evidence. The applicability gate must withhold the method; even passing that gate establishes eligibility rather than successful execution.

**Negative control:** if a conventional multi-field index already provides equivalent retrieval at lower lifecycle cost, the new plane should be rejected or reused through an existing interface. The discovery method may still be useful if it correctly recommends no structural change.

This fixture is a proposed experiment, not a report of autonomous discovery. EX-004's synthetic retrieval results do not establish that the procedure can learn its own descriptors or transfer to an unseen domain.

## 8. Bottom-up transfer fixture: learning when not to build

[EX-005](../examples/EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md) illustrates SCAN, GROUP and TOP under changing query/update workloads. Its candidates and cost model are supplied by the experiment designer.

A next-stage MET experiment should learn the discovery policy from multiple workload episodes, then evaluate it on held-out distributions. The transferable object is the procedure for identifying repeated access, estimating selectivity, measuring update amplification and deciding whether construction costs can be amortized.

For a simple work-only illustration, suppose a new organization saves 7 work units per query before maintenance, costs 2 units per query in maintenance and relay, and requires 42 units to build and validate. Its net benefit after q queries is 5q - 42. At eight queries the benefit is -2; at nine it is +3. This is a constructed arithmetic example, not a measured benchmark. An uncertain forecast of nine queries is not sufficient to guarantee positive realized utility.

A useful learner should sometimes predict that no organization is worth constructing, and should revise its decision when update costs or task demand change. Retiring an obsolete plane is a successful discovery-policy outcome when required coverage and recovery constraints are preserved.

## 9. Learning credit, evidence and counterexamples

A successful trial can reflect a good perspective, topology, algorithm, workload forecast or simply favorable data. Credit assignment should not reward every component equally without evidence. Use controlled ablations where feasible: hold the native method fixed while changing topology, hold topology fixed while changing algorithm, and compare candidate-generation policies under equal probe budgets.

Archive the opportunity, method revision, candidate path, rejected alternatives, probe costs, trial scope, validation decision and realized utility. Negative examples are valuable: a failed transform may expose a stationarity constraint; an expensive index may expose an update-rate boundary. DGML-IFL-style iterative falsification can narrow applicability conditions instead of discarding a whole discovery method after one failure.

Cross-plane evidence must preserve lineage under [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md). Multiple derived descriptions of the same observation do not become independent evidence. An external adapter may add observations, but their dependence and comparability still require assessment.

A candidate learning objective is to maximize validated held-out task utility minus discovery and lifecycle costs, subject to semantic and authority gates. If utility dimensions cannot be placed on a common justified scale, retain a vector and explicit acceptance policy rather than inventing weights. Record failed probes and deferred proposals in the denominator of efficiency measurements.

## 10. Validation program and baselines

| ID | Proposed experiment | Primary comparison | Failure condition |
|---|---|---|---|
| MD-01 | Residual-source diagnosis | Always-build policy | Mislocalization increases total cost |
| MD-02 | Path-based discovery | Domain and multi-field retrieval | No held-out eligibility benefit |
| MD-03 | Discovery-path transfer | Reuse final descriptor only | No transfer benefit after adaptation costs |
| MD-04 | Candidate ranking | Fixed rules and random bounded search | No utility gain at equal probe budget |
| MD-05 | Counterexample learning | Positive-only archive | No reduction in repeated invalid proposals |
| MD-06 | Workload drift | Static organization and adaptive index | Switching or maintenance erases savings |
| MD-07 | No-change and retirement | Always-retain policy | Required coverage lost or no lifecycle benefit |
| MD-08 | Bounded recursive discovery | Flat candidate library | Budget violations or no incremental benefit |

The initial MVP can use a deterministic candidate library, replayable workloads and exact oracles. A learned policy is a later increment, not a prerequisite. Use development episodes to tune discovery methods and separate held-out episodes for evaluation. Include failed, deferred and no-change episodes. Report candidate validity, realized utility, total probe work, coverage, transfer success after execution, false acceptance and recovery outcomes. Compare against optimized conventional systems, not merely deliberately weak scans.

These experiments are proposed and have not been run for this extension. A successful finite-library experiment would support selection and adaptation within that library, not open-ended invention of mathematical representations.

## 11. Explicit leftovers and Relay invitation

- How can operation-path equivalence be learned without collapsing different causal or executable semantics?
- How can a learner distinguish an absent method from a method hidden by its current organization when no exhaustive oracle is available?
- Which discovery-method slices transfer across domains, and at what adaptation cost?
- How should weak evidence guide cheap probes without becoming an authorization signal?
- Can a plane-local learner propose useful structural changes while preserving global resource and evidence constraints?
- How can the discovery library itself be reorganized without unbounded meta-level recursion?
- What is the minimum evidence required to retire an organization whose future usefulness is uncertain?
- Can learned discovery policies outperform strong adaptive indexing and automated feature-engineering baselines on held-out tasks?

Contributors may relay a discovery episode, a failed proposal, a counterexample, a reusable MTU, a stronger baseline or a reproducible trial. A useful relay includes the original residual, alternative explanations, ordered discovery path, assumptions, resource costs, evidence lineage and explicit leftovers. A negative result is welcome when it narrows the applicability boundary.

## 12. Repository connections and closing principle

- [RP-001 core paper](../RP-001-Beyond-Mountain-Echo-Search.md): conceptual foundations and hypotheses.
- [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md) and [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md): native preservation and interface authority.
- [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md) and [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md): evidence, discovery and constrained publication.
- [EXT-001](EXT-001-Multi-Plane-Intelligence-and-Brain-Inspired-Computing.md): brain-inspired functional constraints.
- [EXT-003](EXT-003-Cross-Plane-Falsification-and-Residual-Localization.md) and [EXT-004](EXT-004-CDE-and-the-Evolution-of-Organizational-Planes.md): planned companion extensions.
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md): planned governance assets.

The deeper opportunity is to make the discovery of computational organizations a reusable learning capability. The object, the method, the organization and the discovery procedure can each evolve at their own rate, with explicit interfaces and independently validated changes.

> Learn methods that solve problems.  
> Learn organizations that reveal methods.  
> Learn discovery paths that create useful computational spaces.  
> Validate every structural gain before making it persistent.
