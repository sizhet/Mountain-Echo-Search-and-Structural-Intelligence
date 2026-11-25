# SPEC-004 — Plane Discovery and Constrained Evolution

**Project:** MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0 (proposed)  
**Status:** Specification-first research contract; implementation and conformance pending  
**License:** Apache-2.0, inherited from MES-SI

## 1. Purpose and scope

This specification makes the organizational plane itself an object of method learning and constrained structural evolution. It completes the K2 profile of [SPEC-001](SPEC-001-Organizational-Plane-Kernel.md), inherits the authority boundaries of [SPEC-002](SPEC-002-Native-Object-and-Plane-Interfaces.md), and consumes the typed evidence, residuals and explicit leftovers of [SPEC-003](SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md).

The principal targets are MPOI-SD-005 (Learnable Organizational Planes) and MPOI-SD-009 (Organizational Plane Discovery). Native preservation, implementation neutrality, algorithmic decoupling and evidence lineage remain invariants. The objective is not to maximize the number of planes, but to discover organizations that improve a declared computational task under finite resources.

MUST, SHOULD and MAY denote proposed requirements, recommendations and options. MET and CDE are candidate method-generation and evolution interfaces, not dependencies on an already implemented runtime. A deterministic, single-process implementation with a finite candidate library is sufficient for the first K2 experiment. Autonomous mathematical discovery is a later research hypothesis, not a conformance requirement.

## 2. Architecture

![Learning and evolving organizational planes](../figures/Fig-004-Learning-and-Evolving-Organizational-Planes.png)

*Figure 4 (planned). Organizational residuals initiate MET-style proposals; bounded probes and CDE-style validation determine whether a candidate is committed, rejected or deferred. Monitoring feeds subsequent evolution. No proposal is automatically authorized to alter native state.*

```mermaid
flowchart TD
 S[Active plane population] --> O[Observe task outcomes and costs]
 O --> R[Localize organizational residual]
 R --> M[Generate bounded candidate proposals]
 M --> T[Isolated trial and baseline comparison]
 T --> V{Validation and authority gate}
 V -->|Pass| C[Atomic logical publication]
 V -->|Fail or insufficient evidence| L[Reject or defer with leftover]
 C --> W[Monitor and review]
 W --> S
 W -->|Regression| B[Rollback or retire]
 B --> S
 L -->|New evidence and budget| M
```

The diagram describes responsibilities rather than a mandatory centralized controller. A native object, a plane-local learner, an external evaluator or a shared method unit may propose changes. Publication authority is separate from proposal authority. A distributed implementation must provide equivalent externally observable guarantees; no particular consensus protocol is prescribed.

## 3. Organizational state and delta algebra

Let S be a versioned state-container containing active plane references, dependency edges, registered interface bindings, validation certificates, lifecycle policies and remaining resource allocations. Native objects are referenced through the snapshot, not copied into the organizational authority domain.

A candidate transition is expressed as:

$$S' = Apply(S,\Delta P).$$

Apply constructs a trial state. It does not publish that state. The transition becomes active only after validation and an authorized commit against the expected state revision.

| Delta kind | Meaning | Required special checks |
|---|---|---|
| CREATE | Introduce a new plane identity | Descriptor completeness, incremental utility |
| REORGANIZE | Change view, relations or topology | Coverage, projection and interface compatibility |
| REPLACE_ALGORITHM | Change a plane operation or metric implementation | Output semantics, error and performance contracts |
| SPLIT | Replace one organization with multiple scoped organizations | Membership coverage, overlap, routing and migration |
| MERGE | Combine multiple organizations | Semantic compatibility, deduplication, loss declaration |
| REWIRE_RELAY | Change cross-plane dependencies or routes | Payload compatibility, lineage, bounded feedback |
| RETIRE | Remove a plane from active routing | Dependent consumers, fallback and retention |
| RESTORE | Publish a compatible recovery revision | Current dependency and authority checks |

A bundle may contain several dependent deltas. SPLIT and MERGE do not require disjoint membership; any overlap or intentional loss MUST be declared. Replacing an algorithm is not necessarily creating a new plane. Identity continuity MUST follow the declared identity policy. A change in metric meaning requires a new metric revision and revalidation of consumers, not silent reuse of old semantics.

## 4. Minimal records

The following language-neutral records extend PlaneRef, PlaneDescriptor, Snapshot, ExecutionRequest and ExecutionResult from SPEC-001. EvidenceRef and ResidualRecord retain the semantics of SPEC-003.

```text
PlanePopulationState(state_id, revision, active_plane_refs,
                     dependency_edges, interface_bindings,
                     certificate_refs, policy_ref)
DiscoveryOpportunity(opportunity_id, task_scope, snapshot_id,
                     residual_refs, leftover_refs, baseline_refs,
                     competing_explanations, budget_ref, status)
PlaneDelta(delta_id, kind, expected_state_revision, affected_refs,
           proposed_descriptors, dependency_changes, migration_plan,
           loss_declaration, inverse_or_recovery_plan, proposer_ref)
DeltaBundle(bundle_id, ordered_delta_ids, expected_state_revision,
            read_set, write_set, atomicity_scope, budget_ref)
PlaneProposal(proposal_id, opportunity_id, bundle_id, method_ref,
              predicted_benefits, predicted_costs, assumptions,
              evidence_refs, expiry, status)
TrialPlan(trial_id, proposal_id, baseline_refs, snapshot_id,
          workload_ref, split_policy, metric_refs, acceptance_policy,
          resource_budget, isolation_policy, seed_or_replay_ref)
TrialReport(trial_id, result_refs, measured_costs, uncertainty,
            failures, coverage, evidence_refs, leftovers, stop_reason)
ValidationReport(validation_id, proposal_id, trial_refs,
                 dependency_fingerprint, policy_ref, gate_results,
                 decision, valid_scope, expiry, validator_ref)
PublicationReceipt(commit_id, proposal_id, old_state_revision,
                   new_state_revision, published_refs, retired_refs,
                   validation_id, status, recovery_ref)
ReviewRecord(review_id, plane_ref, workload_scope, observation_refs,
             realized_utility, maintenance_cost, drift_indicators,
             recommendation, leftovers)
```

All identifiers MUST be namespaced and resolvable within their declared retention policy. Proposals and reports MUST be immutable once finalized; amendments create new revisions or records. A proposal's predicted utility is an assessment, not an observed result. Trial observations and simulated outcomes MUST retain their correct evidence classes. A validation report binds to the tested descriptor, algorithm revisions, workload scope, dependency fingerprint and acceptance policy.

## 5. Residual-driven discovery and MET interface

### 5.1 When to propose a plane

A task failure does not automatically imply an organizational deficiency. Candidate explanations include insufficient observations, incorrect semantics, an unsuitable algorithm, an inadequate topology, stale projections, insufficient budget and an impossible task. A DiscoveryOpportunity SHOULD record competing explanations before committing resources to structural change.

Organizational residuals may include repeated expensive scans, high update amplification, systematic missed candidates, recurrent cross-plane alignment failures, avoidable data movement or persistent errors under otherwise adequate evidence. An unresolved comparison remains an ExplicitLeftover, not a fabricated numeric residual.

A discovery method may propose a new Perspective, a different projection, a group or graph structure, a transform, an external evidence adapter, or a new relay relation. It may also propose no structural change. Reusing an existing plane or tuning its algorithm is a required comparison when feasible.

### 5.2 Method-learning contract

```text
propose_plane(opportunity, state_ref, method_ref, budget)
    -> list[PlaneProposal] | ExplicitLeftover
propose_plane_delta(opportunity, state_ref, method_ref, budget)
    -> list[PlaneProposal] | ExplicitLeftover
plan_trial(proposal, baseline_refs, policy_ref, budget)
    -> TrialPlan | Error
run_trial(trial_plan) -> TrialReport
validate_plane(proposal, trial_reports, policy_ref, authority_context)
    -> ValidationReport
commit_plane(proposal, validation_id, expected_state_revision,
             authority_context) -> PublicationReceipt
retire_plane(plane_ref, validation_id, expected_state_revision,
             authority_context) -> PublicationReceipt
review_plane(plane_ref, workload_scope, budget) -> ReviewRecord
```

The generator MUST declare its method revision, assumptions and candidate budget. It MAY use rules, a method library, learned policies, LLM proposals or a human contributor. Generated code or descriptors are untrusted proposals until validated. The evaluator MUST NOT accept the generator's predicted benefit as measured evidence. Learning records SHOULD retain unsuccessful paths, costs and counterexamples, not merely successful plane descriptors. This enables later MET research on which organizational methods transfer under which conditions.

## 6. Constrained search and CDE semantics

A search state comprises the base revision, trial delta path, remaining budget, dependency context and relevant evidence. The same active population reached by two paths is not necessarily equivalent if costs, validation evidence or available actions differ. State folding requires a declared equivalence criterion.

Within one path, the same delta instance MUST NOT be reapplied. A semantically revised delta may be considered as a new candidate only with an explicit revision and justification. Canonical fingerprints SHOULD detect repeated no-progress states. Rejected subtrees may be pruned only within the scope of their rejection evidence; a failed trial does not prove all descendants are useless. Branch-and-bound pruning requires justified bounds; heuristic pruning must be labeled approximate.

The root budget MUST cover proposal generation, trial construction, evaluation, relay, publication and cleanup. Child allocations cannot create additional root resources. Limits MUST include finite candidate count, depth or iteration count, and an execution deadline or equivalent finite work bound. A feedback loop must either consume a finite nonrenewable allocation or satisfy a declared terminating progress rule. Budget exhaustion returns a bounded result and leftovers; it does not authorize the best unvalidated candidate.

```text
search(base, opportunity, root_budget):
    frontier = initial_candidates(opportunity, root_budget)
    validated = []
    while frontier and root_budget.permits_next_step():
        candidate = select(frontier)
        if repeated_delta_on_path(candidate): continue
        if justified_prune(candidate): record_prune(candidate); continue
        trial = isolated_probe(candidate, root_budget)
        report = validate(candidate, trial)
        if report.decision == PASS: validated.append((candidate, report))
        if permitted_refinement(report, root_budget):
            frontier.extend(refine(candidate, report, root_budget))
    return validated, unresolved_frontier, resource_usage, stop_reason
```

Selection and publication are separate operations. The search may return no acceptable candidate. This is a valid result and a useful learning record.

## 7. Utility, costs and validation gates

The candidate objective in RP-001 is:

$$J(P)=\Delta U_{task}+\lambda\Delta U_{evidence}-C_{build}-C_{maintain}-C_{relay}-C_{govern}.$$

All terms must use a declared common utility scale; otherwise report a vector and apply explicit multi-objective acceptance rules. The baseline must be a feasible alternative with comparable quality, scope and workload. Costs include projection construction, updates, storage, validation, migration, failed probes, communication and retirement where applicable. Avoid double counting shared costs or treating transformed evidence as independent evidence gain.

For a finite horizon H, a simpler work-only oracle is:

$$J_H=\sum_{t=1}^{H}(W_{baseline,t}-W_{candidate,t})-C_{fixed}-\sum_{t=1}^{H}C_{incremental,t}.$$

The horizon and workload distribution MUST be declared before acceptance. Estimated future savings are forecasts; realized savings are measured separately. Uncertainty and workload drift may reverse the decision. Safety, semantic correctness, authority and mandatory quality floors are hard gates, not costs that can be traded away for speed.

| Gate | Required decision basis |
|---|---|
| G1 Descriptor and authority | Valid schema, permitted read/write scope and ownership |
| G2 Semantic conformance | Compatible outputs or explicit new contract; applicable K0/K1 checks |
| G3 Evidence integrity | Lineage, dependence, coverage and uncertainty preserved |
| G4 Resource feasibility | Construction, operation, maintenance and cleanup within budget |
| G5 Comparative utility | Declared baseline, held-out workload where applicable, quality floor |
| G6 Dependency and recovery | Consumer migration, invalidation and feasible recovery plan |

Validation decisions are PASS, FAIL or INCONCLUSIVE. Missing required evidence produces INCONCLUSIVE, not PASS. A policy may require independent review, repeated trials or confidence bounds. A reference fixture may use exact deterministic oracles instead. All hard gates must pass before publication. Trial data used to choose a candidate must not be represented as untouched evaluation data.

## 8. Lifecycle, publication and recovery

Plane lifecycle remains DRAFT -> VALIDATED -> ACTIVE -> RETIRED, with REJECTED for unsuccessful candidates, as defined in SPEC-001. Proposal workflow status is separate: PROPOSED, TRIALING, PASSED, FAILED, DEFERRED, COMMITTED or EXPIRED. An inconclusive trial may defer a proposal without changing the active plane population.

A commit MUST verify the expected population revision, descriptor fingerprints, relevant native and external dependencies, validation scope, expiry and authority. If relevant dependencies changed after validation, the certificate must be invalidated or explicitly revalidated. Unrelated changes may be accepted only under a declared dependency-aware concurrency policy. The minimal implementation uses a strict compare-and-swap on the population revision plus dependency checks.

Publication of a bundle is logically atomic: readers observe either the old active routing and descriptors or the new consistent set. Trial projections must not leak into active execution. Implementations may stage materialization before switching a versioned routing pointer. A crash before the switch must leave the old state usable; a crash after it must permit recovery of the committed receipt. Repeated commit requests with the same identity must not publish twice.

In-flight executions remain bound to their original snapshots or are explicitly cancelled and restarted under a new snapshot. Retired revisions receive no new active requests, except declared historical replay. Historical evidence is not rewritten. Rollback publishes a new recovery revision; it does not erase the failed revision or its evidence. Restoring a previous topology may require fresh projections because native objects have changed. Irreversible external effects cannot be undone by restoring a plane descriptor; such effects are excluded from the minimal isolated trial profile.

Retirement MUST account for dependent consumers, alternative routing, retained evidence and cleanup cost. Retiring a plane never implies deleting its native objects. A dependency change may trigger a refresh or new proposal but cannot grant authority to alter native state.

## 9. Monitoring and learning after publication

Acceptance is scoped to a workload and time horizon. Active planes SHOULD be reviewed against realized quality, latency, work, storage, update amplification, relay cost and drift. A review may recommend KEEP, REFRESH, REORGANIZE, REPLACE, SPLIT, MERGE or RETIRE. Recommendations remain proposals until validated.

A plane may be prepared for an anticipated task, but anticipation is not evidence that the future task occurred. Preparation requires a finite budget, expiry, dependency invalidation and opportunity-cost accounting. A low-use plane may still be justified by rare high-value tasks under a declared policy; low frequency alone is not a retirement proof.

Credit assignment should distinguish gains due to a new organization, a better algorithm, extra evidence, additional compute and changed workload. Ablations should hold the other factors fixed where feasible. Method learning can retain both positive and negative results as conditional applicability records. A plane that learns how to organize itself is still subject to the same validation boundary.

## 10. Bottom-up reference fixtures

### 10.1 Resource-conflict plane for repeated scheduling

Consider a synthetic task population with resource requirements and time windows. The baseline scans native task records for conflicts. A candidate creates a resource-to-task membership plane with interval filtering. Both use the same conflict predicate and must return identical conflict pairs for the exact profile. A second candidate changes only the native scan algorithm; a third reuses an existing index. These alternatives prevent attributing every improvement to new-plane creation.

Illustrative work units (not measured runtime): baseline 12 per query, candidate 5 per query plus 1 per query for maintenance and relay, fixed construction and validation cost 42. At H=10, net gain is 10*(12-5-1)-42=18. At H=7 the gain is zero; strict positive gain begins at H=8. At H=4 the net gain is -18. If maintenance rises to 4 per query, the H=10 gain becomes -12. A candidate that misses a conflict fails the quality gate regardless of its work savings.

### 10.2 Transform-plane replacement

A DFT implementation is replaced by FFT for supported input sizes. Native samples and their authoritative revisions remain unchanged. The output metric and normalization are fixed; a declared numerical tolerance is used. A candidate with a different normalization must publish a new compatible mapping or fail the existing contract. This fixture tests algorithm replacement without requiring a new organizational identity.

### 10.3 Associative-plane split and merge

A broad perspective group is split into two overlapping value neighborhoods. The oracle enumerates eligible native nodes and compares candidate coverage and deduplicated evidence with the original exact traversal. A heuristic split that loses candidates may be considered only under a separately declared approximate policy. A later merge must preserve source lineage and account for overlap. Neither operation changes native comparison semantics.

### 10.4 External-evidence and stale validation counterexample

A candidate credit-evidence plane uses synthetic issuer observations and a versioned mapping. Between trial and commit, the issuer mapping or external cutoff changes. The old validation report cannot authorize publication under the new dependency context. The implementation must revalidate or defer. No market forecast or causal claim is established by this fixture.

### 10.5 Cyclic relay and recovery counterexample

A proposed relay rewiring creates a loop that repeatedly transforms the same observation. Validation must reject unbounded execution and duplicate independent support. A bounded loop may be acceptable if SPEC-003 lineage and root-budget rules hold. Simulate a publication interruption and verify that recovery exposes a consistent active population, not half of a split or merge.

## 11. Proposed conformance checks

All checks below are proposed; no K2 implementation or full suite is certified by this document.

| ID | Test | Expected result |
|---|---|---|
| PE01 | Propose CREATE with valid descriptor | Draft only; active state unchanged |
| PE02 | Missing descriptor component | Reject or explicit not-applicable declaration |
| PE03 | Proposal attempts native overwrite | Deny; native authority preserved |
| PE04 | Native object proposes membership change | Proposal accepted for review, not auto-committed |
| PE05 | Trial changes active routing | Isolation violation detected |
| PE06 | Replace DFT with equivalent FFT | Compatible outputs within declared tolerance |
| PE07 | Change metric meaning without revision | Reject |
| PE08 | Split with overlapping membership | Declared overlap and deduplicated coverage |
| PE09 | Merge loses required members | Fail exact quality gate |
| PE10 | Relay rewiring creates unbounded loop | Reject |
| PE11 | Repeat same delta instance on path | Prevent reapplication |
| PE12 | Revisit no-progress state | Bound or terminate search |
| PE13 | Heuristic pruning | Approximate status and omitted scope disclosed |
| PE14 | Root budget exhausted | Bounded stop; no unvalidated commit |
| PE15 | Child budget exceeds allocation | Deny allocation |
| PE16 | Predicted benefit submitted as observation | Preserve assessment class; reject false evidence |
| PE17 | Duplicate derived evidence across trials | No independent-support inflation |
| PE18 | Candidate violates quality floor | FAIL regardless of utility |
| PE19 | Missing required comparison data | INCONCLUSIVE; no publication |
| PE20 | Candidate evaluated only on tuning workload | No held-out generalization claim |
| PE21 | Scheduling fixture H=10 | Illustrative net work gain 18 |
| PE22 | Scheduling fixture H=4 | Illustrative net work gain -18 |
| PE23 | Validation expires before commit | Revalidate or defer |
| PE24 | Dependency revision changes | Invalidate or explicitly revalidate |
| PE25 | Concurrent conflicting commits | At most one succeeds against same expected revision |
| PE26 | Duplicate commit request | No duplicate publication |
| PE27 | Interrupted bundle publication | Old or new consistent state, never partial bundle |
| PE28 | In-flight old snapshot | Preserve old semantics or explicitly cancel |
| PE29 | Retire plane with active dependent | Migrate, reject or explicitly disable dependent |
| PE30 | Restore prior topology after native update | New recovery revision with current validation |
| PE31 | Retirement with historical evidence | Preserve resolvable lineage or unavailable-reference record |
| PE32 | No candidate passes | Return valid no-change outcome and leftovers |

## 12. Implementation sequence and research governance

First implement K0 static descriptors and heterogeneous adapters. Next implement K1 typed comparison and relay. For the initial K2 profile, use a finite rule-based candidate generator, synchronous isolated trials, exact oracles, a single-process versioned registry and a bounded work counter. Add asynchronous proposals, learned MET policies and distributed publication only after applicable conformance checks pass.

Compare against static multi-view organization, adaptive indexes, materialized-view selection, algorithm tuning without new planes, and a fixed candidate library. Report proposal-generation overhead, acceptance rate, rejected-candidate cost, quality, latency, update amplification, storage, realized lifecycle utility and recovery behavior. Include a no-change baseline. A negative result is a legitimate Relay contribution.

The brain-inspired motivation is that associative organization, selective activation and local adaptation may suggest alternatives to fixed centralized structures. DBM is used here as a design discipline for questioning habitual computational assumptions. The specification does not assert that brains implement these records, transaction boundaries or CDE search. Logical in-place evolution and physical locality must be evaluated separately.

## 13. Explicit leftovers and companion documents

Open issues include automatic discovery of useful Perspectives, reliable attribution of organizational residuals, cross-plane identity under changing semantics, transfer of discovery methods to unseen tasks, uncertainty-aware lifecycle utility, safe distributed publication, and the physical cost of maintaining multiple organizations. The first reference implementation does not resolve these questions.

- [EX-005 — Discovering and Evolving a New Organizational Plane](../examples/EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md): scheduling fixture and comparative experiments.
- [EXT-002 — MET and Organizational Plane Discovery](../extensions/EXT-002-MET-and-Organizational-Plane-Discovery.md): method-learning interface and transfer.
- [EXT-004 — CDE and the Evolution of Organizational Planes](../extensions/EXT-004-CDE-and-the-Evolution-of-Organizational-Planes.md): state, delta, search and lifecycle extensions.
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md), and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md): planned research governance assets.

These are forward references to the agreed RP-001 structure. The 32 proposed checks complement the 80 checks in SPEC-001 through SPEC-003; the combined 112 checks are a planned acceptance inventory, not 112 executed tests or necessarily independent experiments.

## 14. Closing principle

**Learn the organization, not only the algorithm. Validate the change, not only the prediction. Preserve the freedom to keep, replace or retire a plane.**

A growing intelligence architecture should be able to change the computational space in which it searches for solutions, without losing native authority, evidence integrity or finite-resource discipline. The right to propose a new organization is distinct from the authority to publish it. Collective Learning begins with a reproducible structural delta and an honest record of its remaining residuals.
