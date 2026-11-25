# EXT-004 — CDE and the Evolution of Organizational Planes

*From Searching within Computational Spaces to Evolving the Spaces Themselves*

**MES-SI Relay Piece RP-001 | Multi-Plane Organizational Intelligence (MPOI)**  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0  
**Status:** Exploratory extension; proposed research mechanisms and validation program  
**License:** Apache-2.0, inherited from MES-SI

## Abstract

Constrained Delta Evolution (CDE) provides a research framework for exploring state transitions under finite resources, explicit constraints and validation. Multi-Plane Organizational Intelligence (MPOI) extends the possible subject of that exploration: instead of searching only for solutions within a fixed computational organization, a system may also explore changes to the organization that makes solutions accessible. This extension distinguishes native-state evolution, plane evolution and cross-plane relay evolution. It proposes a coupled but authority-separated state representation, typed structural deltas, path-sensitive search, dependency-aware validation and lifecycle accounting. A small executable fixture demonstrates why locally attractive structural changes may require a coordinated bundle, and why restoring an earlier organization is not equivalent to erasing history. The proposed architecture is a research direction, not evidence of autonomous invention or superiority over established adaptive database and optimization methods.

## 1. Research position

The [core paper](../RP-001-Beyond-Mountain-Echo-Search.md) establishes three levels of intelligence: Native Object Intelligence, Organizational Plane Intelligence and Cross-Plane Intelligence. [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md) defines the proposed K2 contract for discovery and evolution. This extension explains the CDE research opportunities behind that contract without adding mandatory interfaces.

CDE was developed in the broader SI research program as a candidate structure for constrained state exploration, path memory, delta application, localization, search, dynamic programming and branch-and-bound. Its relevance to MPOI is that the state being explored need not be a solution alone. A state may also describe the computational organization used to discover, evaluate and revise solutions.

Three questions follow:

1. Which solution should be selected under the current organization?
2. Which organization makes the relevant solutions accessible at acceptable cost?
3. Which cross-plane relationships allow evidence and residuals to guide both kinds of search?

These questions interact, but they are not equivalent. A better answer does not establish a better organization; a cheaper organization does not establish a better answer. Both require scoped evaluation.

## 2. Three coupled evolution domains

| Domain | State subject | Example delta | Authority boundary |
|---|---|---|---|
| Native | Object state, task assignment, method revision | Change a task assignment | Native owner and operation policy |
| Organizational | Plane descriptors, memberships, topology, algorithms | Split a perspective group | Plane publication policy |
| Cross-plane | Relay bindings, alignment mappings, dependency edges | Replace a relay route | Interface and consumer policies |

A conceptual joint state is

$$X=(N,P,R,V,B,H),$$

where N denotes native snapshot references, P the organizational population, R cross-plane bindings, V validation and policy references, B remaining resource allocations, and H path and observation history. This is a research-level composition of existing SPEC records, not a new normative schema. In particular, the organizational State-Container references N; it does not acquire authority over native objects by containing those references.

A transition can be expressed as a bundle of native, organizational and relay deltas. Native changes must pass native authority checks independently. The minimal K2 profile uses a fixed native snapshot during each isolated trial and does not require atomic transactions across external native authorities. Where such atomicity is unavailable, use explicitly staged transitions, compensation where feasible, and unresolved leftovers rather than promising global rollback.

A changed native revision can invalidate a projection. A changed plane can invalidate a consumer mapping. A changed relay can alter which observations reach a learner. These dependencies create a co-evolution opportunity, not permission for implicit writes.

## 3. Delta granularity and identity

The eight organizational delta kinds remain those of SPEC-004:

| Delta | Research question |
|---|---|
| CREATE | Is a new computational view worth constructing? |
| REORGANIZE | Can existing access relations be improved without changing native semantics? |
| REPLACE_ALGORITHM | Can a better local method preserve the current output contract? |
| SPLIT | Can scoped organizations reduce work while preserving declared coverage? |
| MERGE | Can redundant structures share resources without losing meaningful distinctions? |
| REWIRE_RELAY | Can another route improve investigation or coordination? |
| RETIRE | Is continued maintenance justified by future demand and obligations? |
| RESTORE | Can a previously useful organization be safely republished against current dependencies? |

A delta is a proposed transition with preconditions, affected references, costs, expected benefits and recovery information. It is not merely a difference between two serialized objects. Two deltas with identical endpoint descriptors can differ in migration cost, evidence, permissions and failure modes.

Granularity matters. Moving one membership, rebuilding a group and replacing an entire plane may all address the same residual. The smallest syntactic delta is not necessarily the cheapest operational delta. MET may learn which granularity is appropriate, while CDE compares alternatives under a shared budget.

Preserve identity where the declared identity policy permits it; publish new revisions for changed descriptors. If metric semantics change, do not silently reuse the old metric revision. Retain historical evidence with the exact revision that produced it.

## 4. Nested and interleaved search

![Learning and evolving organizational planes](../figures/Fig-004-Learning-and-Evolving-Organizational-Planes.png)

*Figure 4 (planned): organizational discovery, bounded exploration, validation, publication and monitoring.*

One possible architecture uses an inner search for task solutions and an outer search for organizational configurations. Let A(P,N,q) be the task computation for query q under plane population P and native snapshot N. An outer evaluator compares the quality and cost of A across candidate populations. This is not a requirement to exhaustively solve every inner problem before exploring a new plane. Low-cost probes, valid bounds and partial results can guide the outer search.

An alternative interleaves the two searches: a task residual initiates an organizational proposal; the proposal changes the trial access structure; a new task probe supplies evidence; the next delta is selected. This may reduce unnecessary full evaluations, but also creates risks of adaptive overfitting and unaccounted search cost.

```mermaid
flowchart TD
 A[Task search under current organization] --> B[Task or resource residual]
 B --> C[Localize source of limitation]
 C --> D[MET proposes organizational deltas]
 D --> E[CDE bounded trial paths]
 E --> F[Task and interface probes]
 F --> G{Validation gates}
 G -->|Pass and authorized| H[Publish consistent revision]
 G -->|Fail or inconclusive| I[Record counterexample or leftover]
 H --> A
 I -->|New evidence and remaining budget| D
```

The same root budget must cover inner search, outer search, failed trials, communication and cleanup. A nested learner must not allocate a fresh unlimited budget to itself. A finite candidate count and work bound provide termination even when no improvement is found.

## 5. Path-sensitive CDE and structural localization

CDE path memory is particularly important when exploring organizations. The same delta instance is not reapplied within a path. A revised delta requires an explicit revision and justification. A return to an earlier topology is a new transition, not a reset of the path budget.

State equivalence for dynamic programming or transposition caching must account for future-relevant context. Equal active descriptors do not imply equal search states if remaining budget, migration obligations, validation certificates or permitted next actions differ. A safe cache key may include snapshot and policy fingerprints, dependency revisions, remaining budget class and the relevant path constraints. Whether these can be compressed is an empirical and formal research question.

NoSubtree pruning must be scoped. A failed SPLIT due to a missing consumer mapping does not rule out a SPLIT followed by a compatible REWIRE_RELAY. Pruning all descendants is justified only when the failure is invariant under the permitted refinements. Similarly, branch-and-bound requires an admissible bound on the declared objective; an optimistic MET score is not such a bound.

A useful localization sequence is to distinguish source error, semantic mismatch, stale projection, algorithm limitation, topology limitation and resource limitation before proposing structural change. [EXT-003](EXT-003-Cross-Plane-Falsification-and-Residual-Localization.md) develops discriminating probes for this purpose. The investigation path and the subsequent evolution path should both be retained, including rejected alternatives.

## 6. Coordinated deltas and publication

Some structural changes are useful only as bundles. A new topology may require a new consumer mapping; retiring a plane may require fallback routing; replacing an algorithm may require a compatible metric adapter. Intermediate trial states can be incomplete if isolated, but active publication must preserve the declared interface invariants.

Use the SPEC-004 DeltaBundle read set, write set, expected revision and atomicity scope. Stage materialization and consumer migration before switching the active routing revision. Validate the complete bundle, not just its individually attractive components. Concurrent proposals that touch overlapping dependencies require conflict detection and revalidation. Disjoint write sets alone are insufficient if a shared read dependency changes.

The six SPEC-004 gates remain the decision boundary: descriptor and authority, semantic conformance, evidence integrity, resource feasibility, comparative utility, and dependency and recovery. A failed hard gate cannot be offset by a large efficiency score. INCONCLUSIVE is a legitimate result. A validation certificate is scoped to the tested workload, dependencies, revisions and policy; it is not a permanent property of the topology.

Recovery publishes a new compatible revision. Old snapshots and evidence remain historical records. Restoring a previous organization against changed native data may require rebuilding its projections. External effects are not automatically reversible.

## 7. Lifecycle utility and co-evolution credit

For a fixed evaluation horizon, compare a candidate with a feasible baseline at equivalent quality and scope. One work-only formulation is

$$J_H=\sum_{t=1}^{H}(W_{base,t}-W_{candidate,t})-C_{build}-C_{probe}-C_{migration}-C_{cleanup}.$$

Here W includes recurring operation, maintenance and relay work; fixed costs must not be counted again in W. Forecast and realized values are recorded separately. If evidence quality, latency, energy and monetary cost cannot be converted to a justified common scale, retain a vector and apply declared acceptance rules. Mandatory correctness and authority remain hard constraints.

Co-evolution creates a credit-assignment problem. A new plane and a better algorithm may arrive together. Compare the original organization and algorithm, the original organization with the new algorithm, the new organization with the original compatible algorithm, and the combined change where feasible. If a combination is undefined, declare that limitation rather than inventing an ablation result. External evidence and additional compute require separate accounting.

A low-use plane may be valuable for rare high-consequence tasks. Retirement should consider declared service obligations and fallback quality, not frequency alone. Conversely, sunk construction cost does not justify future maintenance. Monitoring may trigger KEEP, REFRESH, REORGANIZE or RETIRE recommendations, each subject to the relevant policy.

## 8. Bottom-up fixture: coordinated split and relay migration

This deterministic fixture complements [EX-005](../examples/EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md). It tests a different issue: a cheaper topology is not publishable until its consumer binding is migrated. The native population contains four immutable IDs. The old plane exposes one group; the new plane exposes two groups. The consumer must resolve every ID exactly once. Costs are assigned abstract work units, not measured timings. The fixture deliberately uses a finite hand-authored candidate library.

```python
from dataclasses import dataclass, replace

NATIVE = (1, 2, 3, 4)
@dataclass(frozen=True)
class State:
    revision: int
    groups: tuple
    routes: tuple

base = State(0, (('all', NATIVE),), ('all',))

def resolve(s):
    groups = dict(s.groups)
    if any(r not in groups for r in s.routes):
        return None
    return tuple(sorted(i for r in s.routes for i in groups[r]))

def valid(s):
    return resolve(s) == NATIVE

def split(s):
    return replace(s, groups=(('lo', (1, 2)), ('hi', (3, 4))))

def rewire(s):
    return replace(s, routes=('lo', 'hi'))

# Each trial consumes root budget; no delta instance repeats on a path.
budget = 3
reports = []
for path in [('SPLIT',), ('REWIRE_RELAY',), ('SPLIT', 'REWIRE_RELAY')]:
    assert budget > 0 and len(set(path)) == len(path)
    budget -= 1
    trial = base
    for d in path:
        trial = {'SPLIT': split, 'REWIRE_RELAY': rewire}[d](trial)
    reports.append((path, valid(trial), trial))
assert [r[1] for r in reports] == [False, False, True]
assert valid(base) and base.revision == 0 and budget == 0

# Toy horizon: 10 queries, baseline 8 WU, candidate 3 WU,
# construction/migration 12 WU, all three probes 3 WU.
gain = 10 * (8 - 3) - 12 - 3
assert gain == 35

def commit(active, trial, expected_revision, authorized):
    if not authorized or active.revision != expected_revision or not valid(trial):
        return active
    return replace(trial, revision=active.revision + 1)

candidate = reports[-1][2]
assert commit(base, candidate, 0, False) == base
published = commit(base, candidate, 0, True)
assert published.revision == 1 and valid(published)
assert commit(published, candidate, 0, True) == published
# Recovery is a new publication, not historical erasure.
restored = commit(published, base, 1, True)
assert restored.revision == 2 and valid(restored)
assert base.revision == 0 and published.revision == 1
print('Trial gates:', [r[1] for r in reports])
print('Remaining probe budget:', budget)
print('Modeled net gain:', gain)
print('Publication history:', [base.revision, published.revision, restored.revision])
```

The three-unit budget in this fixture is specifically a probe sub-budget; the separate fixed-cost accounting includes construction and migration. A production root budget must additionally reserve validation, publication and recovery resources. The simplified commit function checks only authority, revision and exact coverage; it is not an implementation of all six gates or a durable transaction protocol. The recovery example assumes unchanged native dependencies and an authorized compatible restoration. It does not establish crash safety or distributed atomicity.

Expected interpretation: both individual deltas fail the interface oracle, but their isolated combination passes. A search that prunes every descendant of the failed SPLIT would miss the valid bundle. The modeled gain is conditional on the assigned costs and workload. No timing or autonomous discovery claim follows.

## 9. Learning the evolution path

[EXT-002](EXT-002-MET-and-Organizational-Plane-Discovery.md) proposes learning discovery paths. CDE supplies additional training signals: rejected branches, costs, validation scope, dependency conflicts and recovery outcomes. A candidate non-normative learning record is:

```text
EvolutionPathRecord(
    opportunity_ref, base_state_ref, ordered_delta_refs,
    trial_report_refs, prune_justifications, validation_refs,
    resource_usage, publication_receipt_ref, review_refs,
    applicability_scope, counterexample_refs, leftovers
)
```

A learner should distinguish a useful delta operator from a useful ordering of operators. It may learn that consumer migration must accompany a topology change, that a small probe should precede a costly build, or that an existing plane should be reused instead of creating another. Such lessons are transferable only after checking target preconditions. A successful path is not a universal recipe.

Collective Learning may relay these records between research groups or agents. Evidence lineage, privacy, authority and version compatibility must be preserved. Repeated reports derived from one trial do not constitute independent confirmation.

## 10. Proposed validation program

| ID | Experiment | Baseline and failure criterion |
|---|---|---|
| PE-01 | Coupled delta bundle | Compare single-delta greedy search; fail if invalid intermediate state becomes active or valid bundle is missed under an exact search claim. |
| PE-02 | Path-sensitive folding | Compare exhaustive bounded path enumeration; fail if merging states loses a feasible continuation. |
| PE-03 | NoSubtree scope | Inject recoverable and invariant failures; fail if pruning removes a valid descendant under exact mode. |
| PE-04 | Workload drift | Compare static and adaptive indexes including switching costs; fail if claimed lifecycle gain disappears on held-out workloads. |
| PE-05 | Concurrent publication | Inject stale revisions and shared read conflicts; fail if incompatible state is published. |
| PE-06 | Recovery and retention | Inject failures before and after publication; fail if historical evidence is rewritten or fallback is unusable. |
| PE-07 | Relay feedback | Introduce cyclic dependencies and duplicate evidence; fail if budget or confidence is manufactured. |
| PE-08 | Evolution-path transfer | Compare learned path selection with fixed rules and equal-budget search; fail if held-out gain is absent or preconditions are violated. |

The fixture in Section 8 covers only a narrow portion of PE-01, PE-03 and PE-05/06. Full experiments remain proposed. Relevant baselines include adaptive indexing, materialized-view selection, query optimization, graph rewiring, transactional schema migration and standard configuration search. MPOI/CDE must demonstrate incremental value beyond these established mechanisms rather than rename them.

## 11. Open residuals and relay invitation

- How can a compact state representation preserve enough path context for safe folding without eliminating the benefits of dynamic programming?
- Can structural utility bounds be obtained cheaply enough to support useful branch-and-bound?
- How should a system distinguish temporary workload drift from a durable organizational opportunity?
- Which cross-plane dependency changes require atomic publication, and which can safely use staged compatibility?
- How can a learner attribute gains to topology rather than algorithm, extra evidence or increased compute?
- Can discovery and evolution paths transfer across domains with different physical resource constraints?
- How should rare high-value planes be maintained without uncontrolled organizational accumulation?
- Can distributed local evolution preserve global authority, lineage and finite resource constraints without a central coordinator?

These questions invite small executable counterexamples and comparative experiments. A negative result that localizes an invalid assumption is a useful Relay contribution. Brain-inspired organizational plasticity motivates questions about local adaptation but does not validate any particular CDE mechanism biologically.

## 12. Conclusion

The proposed extension of CDE is from solution-state exploration to exploration of the structures through which solutions become computationally accessible. Native objects, organizational planes and cross-plane relay relationships may co-evolve, provided their authority boundaries and evidence histories remain explicit. MET can learn the methods and paths of structural discovery; CDE can constrain their exploration; CEVI and DGML-IFL can help align and investigate their results. None of these connections establishes a unified implemented runtime.

> Preserve the native objects.  
> Explore the organization of computation.  
> Validate coordinated deltas before publication.  
> Learn from both structural growth and structural retirement.

### Internal reading and relay links

- [SPEC-001 — Organizational Plane Kernel](../specs/SPEC-001-Organizational-Plane-Kernel.md)
- [SPEC-002 — Native Object and Plane Interfaces](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md)
- [SPEC-003 — Cross-Plane Evidence, Residual and Relay](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md)
- [SPEC-004 — Plane Discovery and Constrained Evolution](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md)
- [EX-005 — Discovering and Evolving a New Organizational Plane](../examples/EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md)
- [EXT-001 — Multi-Plane Intelligence and Brain-Inspired Computing](EXT-001-Multi-Plane-Intelligence-and-Brain-Inspired-Computing.md)
- [EXT-002 — MET and Organizational Plane Discovery](EXT-002-MET-and-Organizational-Plane-Discovery.md)
- [EXT-003 — Cross-Plane Falsification and Residual Localization](EXT-003-Cross-Plane-Falsification-and-Residual-Localization.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md) (planned)
