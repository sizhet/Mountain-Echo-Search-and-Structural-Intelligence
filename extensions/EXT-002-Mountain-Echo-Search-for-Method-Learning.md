# EXT-002 — Mountain-Echo Search for Method Learning

## From Method Retrieval to Growing Method-Discovery Intelligence

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Research extension / proposed engineering relay  
**License:** Apache-2.0

## Abstract

A method library should accumulate more than executable methods. It should also accumulate the structural intelligence required to discover, distinguish, combine, and appropriately activate those methods. Mountain-Echo Search (MES) offers a candidate localization layer in which method knowledge bodies participate in their own discovery through perspective-triggered associations, local applicability comparisons, and evidence accumulation. Method Evolution and Transfer (MET), in turn, offers a research direction for learning and improving the methods used by MES itself. This extension proposes a bidirectional relay between these systems, including path-level retrieval, subject-dependent calling, controlled discoverability growth, and a falsifiable engineering roadmap. It does not assume that the proposed architecture outperforms conventional retrieval or that it reproduces a biological mechanism.

## 1. The missing dimension of method learning

A system may possess a useful method and still fail to use it. The method may be poorly indexed, described using vocabulary different from the current task, hidden inside a successful historical path, or activated too late to matter. Conversely, a familiar method may be retrieved repeatedly despite a violated prerequisite.

These are not necessarily failures of the method's solution algorithm. They are failures of discovery, localization, applicability judgment, or resource allocation.

We distinguish three learning targets:

| Intelligence dimension | Learning target | Example residual |
|---|---|---|
| Solution Intelligence | How to solve a problem | An infeasible schedule |
| Discoverability Intelligence | When and how a method should become a candidate | A useful method was never activated |
| Discovery Method Intelligence | How to find and discriminate methods | An expensive search repeatedly visits irrelevant candidates |

The three dimensions interact but should not be conflated. Improving a descriptor is not proof that the solution algorithm improved. Improving retrieval recall is not proof that the selected method produces better outcomes.

The immediate relay is therefore a **Method Retrieval Kernel**, not a claim that MES replaces the entire MET architecture.

## 2. Brain-inspired thinking without biological overclaiming

A familiar melody can sometimes be recognized before its final note. A partial problem description can likewise remind an experienced practitioner of a useful method before every requirement is specified. These observations motivate a computational question: can relevant knowledge participate in localization without requiring a centralized procedure to inspect every stored method?

The DBM-inspired design stance is to reconsider assumptions inherited from conventional programming: passive records, explicit enumeration, centralized joins, and rigid separation of storage and computation. It suggests testing selective activation, local comparisons, asynchronous evidence accumulation, and incremental structural growth.

These are engineering constraints and opportunities, not established descriptions of neural implementation. Logical in-place computation means that evidence is associated with its owning knowledge body; physical locality and reduced data movement require separate measurements. Conventional indexes and distributed retrieval systems may already satisfy some of these constraints.

## 3. A method as a searchable knowledge body

A Method IR is a structured representation of a method, not necessarily a tree in its physical implementation. It may contain:

- Problem and objective perspectives.
- Preconditions, invariants, exclusions, and required resources.
- Input/output contracts and executable implementation references.
- Transformation steps, branching decisions, and intermediate states.
- Validation procedures, failure signatures, and historical evidence.
- Transfer boundaries, provenance, and version information.

A Discovery Descriptor exposes selected perspectives through addressable associations. It is a versioned discovery asset rather than a substitute for the method's semantic contract.

For example, a shortest-path method may expose graph structure, additive costs, and nonnegative edge weights. A task with negative edge weights may still activate the method as a candidate, but its applicability check must reject an implementation requiring nonnegative weights. The discovery signal cannot override the prerequisite.

## 4. Vertical Method IRs and horizontal associations

Vertical structure preserves the relationships within a method: objective, constraints, steps, evidence, and outcomes. Horizontal associations connect comparable perspectives across methods and historical paths.

A query about a constrained scheduling problem might call associations for resource capacity, precedence, time windows, and dynamic arrivals. Each entrance may be implemented by a direct link, posting list, differential tree, hierarchical group, or learned localization plugin.

A method may respond to several observations. Its local accumulator combines admissible evidence under the query's declared semantics. Overlapping groups must not multiply evidence from the same observation. Missing or unvisited evidence remains unknown, not automatically negative.

This is compatible with SPEC-001 through SPEC-004. The method-specific interpretation of evidence and applicability is an extension, not a silent modification of the minimal K0 kernel.

![Vertical IRs and horizontal links](../figures/Fig-002-Vertical-IRs-and-Horizontal-Links.png)

## 5. Bidirectional discovery

There are two complementary directions:

1. The task calls relevant method perspectives and searches for suitable methods.
2. A method, through a registered descriptor or bounded subscription, offers itself when an eligible task context appears.

The second direction need not imply an independently running process for every method. An event dispatcher, shared trigger, or group entrance may implement the same logical behavior.

A Discovery Signal is an offer to consider a candidate. An Echo is the result of a comparison under a declared evidence contract. An applicability decision evaluates prerequisites. An execution authorization is a separate decision.

The sequence is therefore:

```text
Task context -> Call or bounded subscription -> Discovery Signal
             -> Local comparison -> Echo -> Candidate ranking
             -> Applicability gate -> Authorized probe or execution
             -> Outcome evidence -> Residual -> Growth proposal
```

No method may execute merely because it has learned to advertise itself. Discovery is not authority.

![When passive pieces come alive](../figures/Fig-006-When-Passive-Pieces-Come-Alive.png)

## 6. Learning paths, not only nodes

A method library that stores only named methods can lose the intelligence embedded in the path by which a solution was discovered. A useful historical trace may contain a failed first attempt, a localization step, a reformulation, a low-cost probe, a successful transformation, and a validation step.

MES can index a Method Trace Unit (MTU) or another explicitly defined path slice using perspectives such as:

| Perspective | Example |
|---|---|
| Entry condition | Initial formulation is underdetermined |
| Residual signature | Candidate satisfies local but not global constraints |
| Transformation | Replace a rigid partition with overlapping candidates |
| Decision transition | Widen search after a failed narrow probe |
| Exit condition | A feasible solution with verified constraints |
| Transfer boundary | Requires a reversible state representation |

A path fragment is not automatically executable in another context. Its entry and exit contracts, state assumptions, and dependencies must be checked. Alternative alignments of the same trace are competing hypotheses rather than independent evidence.

The objective is to retrieve useful transitions and partial methods, not merely whole algorithm names. This connects MES to method slicing, SOS transition retrieval, and task-graph to action-graph planning explored in the recent MET relay discussions. Exact cross-repository interface compatibility remains to be checked.

## 7. Relay to the method-learning loop

The following is a proposed functional mapping to the six-unit method-learning architecture, rather than a normative restatement of its original interfaces.

| Method-learning function | Candidate MES contribution |
|---|---|
| Method library | Searchable Method IRs and historical traces |
| Method slicing | Perspective-addressable path fragments |
| Solution recommendation | Candidate activation and evidence ranking |
| Engineering implementation | Retrieval of implementation and test assets |
| Validation and archiving | Outcome-linked provenance and residuals |
| Falsification and iteration | Discovery, alignment, and applicability corrections |

The RP-001 bottom-up loop provides a natural host for this localization layer. RP-002 generative method control motivates the separation of discovery from execution authorization. RP-003 engineering MVP discussions motivate concrete adapters for adaptive search, transition retrieval, and planning. These are proposed relay points; they are not claims that the repositories already implement MES.

## 8. Candidate interface contracts

The following records are extension-level proposals. Core Query, Call, Echo, Result, Residual, and growth semantics remain governed by the existing SPECs.

```text
MethodAsset:
  method_id, revision, ir_ref, implementation_ref
  prerequisite_contract, outcome_contract, provenance

TaskContext:
  query_ref, subject_state_ref, objective_ref
  observations, constraints, resource_budget

MethodDiscoveryDescriptor:
  descriptor_id, method_ref, revision
  perspective_entries, subscription_scope
  exclusions, response_budget, provenance

ApplicabilityReport:
  query_id, method_ref, snapshot_id
  status: SATISFIED | VIOLATED | UNKNOWN | CONFLICTING
  checked_constraints, evidence_refs, unresolved_constraints

MethodTraceSlice:
  slice_id, source_trace_ref, entry_contract, exit_contract
  transition_refs, dependencies, validation_refs

DiscoveryOutcome:
  query_id, candidate_ref, discovery_evidence_refs
  applicability_report_ref, execution_outcome_ref (optional)
  cost, residual_refs, policy_version
```

A report with UNKNOWN or CONFLICTING hard prerequisites must not be treated as an execution authorization. A low-cost probe may be separately authorized if its own safety and resource constraints are satisfied. All records must preserve revision and provenance links.

## 9. A minimal control loop

```python
# Interface-level pseudocode, not a runnable implementation.
def discover_and_learn(task, snapshot, policy):
    query = build_query(task, snapshot, policy)
    result = mes_search(query)
    for candidate in result.ranked_candidates:
        report = check_applicability(candidate, task, snapshot)
        if report.status == 'SATISFIED':
            offer_for_authorization(candidate, report)
        else:
            retain_unresolved_or_rejected(candidate, report)
    return result


def learn_from_validated_outcome(outcome, current_revision):
    residuals = classify_residuals(outcome)
    proposal = propose_discovery_delta(residuals, current_revision)
    validation = validate_on_isolated_snapshot(proposal)
    if validation.accepted:
        return commit_if_revision_matches(proposal, current_revision)
    return retain_rejected_proposal(proposal, validation)
```

The two loops are separated deliberately. A query operates against a consistent snapshot. Learning proposals do not silently alter its candidate universe or evidence semantics. The second loop requires validated outcome evidence; a method's own confidence is insufficient.

## 10. Worked relay: finding a scheduling method

Consider an artificial method library containing FIFO, earliest-deadline-first (EDF), and a resource-constrained search method. The task has deadlines, precedence constraints, and two shared resources.

Initially, the EDF descriptor responds strongly to deadline observations. The resource-constrained method is missed because its descriptor exposes only the phrase 'capacity allocation'. An applicability gate detects that EDF alone does not enforce the required resource and precedence constraints. The system records an unresolved task, not a successful method selection.

A later validated solution trace demonstrates that the resource-constrained method was applicable under the declared task model. This creates a discovery residual. A candidate Delta adds a structured association for shared-resource contention, rather than simply adding every scheduling-related word to the descriptor.

On a separate validation set, the new association should improve discovery of applicable methods without causing excessive activation for unrelated tasks. The method algorithm itself is unchanged. If the new descriptor increases false offers beyond a declared budget, reject or narrow the Delta.

This is a conceptual continuation of [EX-004](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md), not an additional measured experiment. EDF may still be useful as a heuristic or component; its suitability depends on the precise scheduling model.

## 11. MET as a learning plugin for MES

The relay is reciprocal. MES provides candidate localization for MET; MET may propose improvements to MES's own search methods.

Candidate learnable assets include perspective alignment, value neighborhoods, differential tree construction, calling granularity, group membership, response filtering, evidence scheduling, and stopping policies.

A learned alignment must declare its scope, version, cost, and fallback. A heuristic localization proposal must not claim exhaustive coverage or exact top-k guarantees without an appropriate certificate. SPEC-003 provides the relevant distinction between traversal completion and search guarantees.

The recursive relationship is bounded: a method for improving discovery is itself a MethodAsset, but its activation and execution remain subject to an independent control plane. A recursion-depth limit, per-query budget, and stable fallback prevent a search for search methods from consuming the entire task budget.

## 12. Three-way co-evolution

Let K denote method knowledge, S the search structure, and M the search methods. A growth proposal can modify one or several of these assets:

```text
(K_t, S_t, M_t) + validated Delta -> (K_next, S_next, M_next)
```

A new method can create new associations. A new association can expose previously overlooked paths. A better search method can reorganize entrances or change calling granularity. The resulting search outcomes can reveal further gaps in the method library.

![Triple co-evolution](../figures/Fig-007-Triple-Co-Evolution.png)

This is a candidate CDE-compatible evolution model: preserve path provenance, validate changes, enforce resource constraints, and permit rollback. It does not imply that every growth operation must invoke a full CDE engine. Local GR0/GR1 implementations are sufficient for initial experiments.

## 13. Residual localization and governance

Different residuals require different corrections.

| Residual | Candidate localization | Possible Delta |
|---|---|---|
| Applicable method not offered | Descriptor or routing | Add or refine an association |
| Irrelevant method repeatedly offered | Subscription or granularity | Narrow scope or suppress trigger |
| Correct method ranked too low | Evidence aggregation | Revalidate scoring policy |
| Candidate violates prerequisite | Applicability model | Correct or extend the contract |
| Correct method fails in execution | Solution method or implementation | Repair and independently validate |
| Search consumes excessive resources | Calling or stopping policy | Change granularity or budget allocation |

A failure can have multiple causes. Preserve alternative explanations until discriminating evidence becomes available. Do not repair the discovery index to conceal an execution defect.

Growth governance should include deduplication, bounded subscriptions, revision checks, rollback, independent evaluation, and explicit accounting for index maintenance. Methods must not be rewarded solely for being selected: such a reward would encourage over-advertising rather than useful discovery.

## 14. Validation program

Compare systems using identical method assets, task splits, applicability semantics, and execution budgets. Include the following baselines:

- B0: exhaustive applicability comparison.
- B1: optimized inverted index with structured filters and scoring.
- B2: embedding retrieval or hybrid retrieval with equivalent reranking and prerequisite checks.
- B3: static MES associations and local accumulation.
- B4: MES with validated descriptor and grouping growth.
- B5: MES with MET-assisted localization proposals, where implemented.

Report both discovery-only and end-to-end results. Include candidate recall, precision, missed applicable methods, false offers, constraint violations, task success, latency distributions, comparisons, bytes moved, memory, update cost, and learning/proposal cost. Count failed probes and rejected Deltas. Evaluate at matched quality or report quality-cost frontiers.

Use chronological or held-out task families to separate growth feedback from evaluation. Prevent leakage from validation tasks into descriptor construction. Include unfamiliar vocabulary, new methods, distribution shifts, conflicting prerequisites, and overlapping groups. Measure actual concurrency and physical data movement only in implementations that support them.

## 15. Testable hypotheses

| ID | Hypothesis | Evidence that would weaken it |
|---|---|---|
| ML-H1 | Structured perspective activation improves applicable-method recall at matched cost | No improvement over tuned hybrid retrieval |
| ML-H2 | Descriptor growth reduces missed discovery without unacceptable false offers | Held-out precision or resource use deteriorates |
| ML-H3 | Path-slice retrieval improves transfer to new tasks | Whole-method retrieval performs equally well or better |
| ML-H4 | Local evidence accumulation reduces coordination or data movement | Measured communication and latency do not improve |
| ML-H5 | MET-assisted localization improves the quality-cost frontier | Learning overhead outweighs search gains |
| ML-H6 | Reciprocal growth improves long-run task success | Gains disappear under distribution shift or rollback tests |

These hypotheses are not established results. EX-004 supplies a small synthetic teaching example, not evidence of general superiority.

## 16. A staged engineering relay

Stage A: build a deterministic method library with explicit perspectives and hard prerequisite checks. Establish exhaustive and indexed baselines.

Stage B: introduce local accumulators, overlapping groups, and path-slice retrieval. Verify equivalent evidence semantics and budget handling.

Stage C: add versioned discovery descriptors, outcome-linked residuals, and isolated Delta validation. Evaluate held-out tasks before accepting changes.

Stage D: introduce optional MET alignment and calling-policy proposals. Retain a fixed fallback and measure learning overhead.

Stage E: test anticipatory preparation, multi-center discovery, and distributed execution only when earlier stages provide a reproducible baseline.

Each stage should be independently publishable as a small Relay Piece. Conformance precedes runtime optimization. A failed hypothesis is a useful collective-learning result.

## 17. Explicit leftovers and collective learning

Open questions include how to bootstrap perspective identity without circular search, how to represent implicit method knowledge in LLMs, how to identify transferable path slices, how to learn calibrated applicability boundaries, and how to allocate resources between current discovery and future preparation.

The proposed interfaces have not been checked against every historical MET, CDE, SIF, or RP specification. No new executable implementation or benchmark is supplied in this extension. Biological plausibility and comparative literature coverage require independent investigation.

Researchers can relay a single component: a path retrieval benchmark, an applicability checker, a learned localization plugin, a descriptor-growth policy, or a physical-locality experiment. Contributions need not endorse the complete SI architecture.

## 18. Reading and relay links

- [MES-004 — When Passive Pieces Come Alive](../papers/MES-004-When-Passive-Pieces-Come-Alive.md)
- [MES-005 — Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
- [SPEC-001 — Minimal Mountain-Echo Kernel](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md)
- [SPEC-002 — Calling, Echo and Grouping Interfaces](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md)
- [SPEC-003 — Variable Granularity Localization](../specs/SPEC-003-Variable-Granularity-Localization.md)
- [SPEC-004 — In-Place Growth and Discoverability](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md)
- [EX-004 — A Method That Learns to Be Found](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md)
- [EXT-001 — Shared Triggering and Function Tunnel Relay](EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md)
- [Validation roadmap](../research/VALIDATION-ROADMAP.md)

Figure and roadmap links follow the planned repository layout and may remain unresolved until those assets are added.

## Closing principle

> Let methods learn how to solve problems. Let them learn how to be found. Let the system learn better methods of finding them. Validate each improvement separately, and let the three grow together.
