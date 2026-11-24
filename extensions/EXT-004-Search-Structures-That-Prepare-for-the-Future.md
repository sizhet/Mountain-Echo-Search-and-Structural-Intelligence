# EXT-004 — Search Structures That Prepare for the Future

## Anticipatory Structural Intelligence under Resource Constraints

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Research extension / proposed engineering relay  
**License:** Apache-2.0

## Abstract

A search structure can improve not only its response to a present query but also the conditions under which future queries will be processed. Mountain-Echo Search (MES) proposes that accumulated knowledge bodies acquire discoverability through local associations, shared triggering, and residual-driven growth. This extension explores the next step: Anticipatory Structural Intelligence, the bounded ability to prepare useful computational structures before a concrete demand arrives. Preparation may involve new entrances, candidate groups, reusable alignment methods, or validated method-path descriptors. It must remain distinguishable from evidence, prediction, and authorization. We propose a lifecycle, resource accounting model, candidate interfaces, and controlled experiments for evaluating whether preparation yields transferable net benefits. Neither biological implementation nor engineering superiority is assumed.

## 1. From responding to preparing

The passive chess piece in [MES-004](../papers/MES-004-When-Passive-Pieces-Come-Alive.md) becomes a participant in computation. It can respond to a relevant call, improve its discoverability, and offer itself within an authorized context. A further possibility is that it can improve the conditions of a future encounter before that encounter occurs.

A method that repeatedly receives a scheduling task under different terminology might learn a more useful discovery descriptor. A musical memory neighborhood might prepare an entrance for a recurring interval pattern. Several complementary methods might acquire a shared entrance because previous tasks repeatedly required them together.

None of these structures needs to know the exact next query. They can prepare for a family of plausible computations.

**Anticipatory Structural Intelligence is the ability to propose, validate, maintain, and retire structural changes intended to improve future computation under uncertainty and resource constraints.**

The proposed Delta is a change in the computational conditions of the future, not a claim that the future has already been observed.

## 2. Brain-inspired thinking and DBM

A familiar context can make related memories or action possibilities easier to access. Animals may prepare for action before the identity of a stimulus is fully resolved. These observations invite alternative computational designs; they do not establish that the brain implements the explicit records or algorithms proposed here.

The DBM-inspired design exercise asks what happens if local computation is relatively cheap, moving information is costly, resources are finite, and a useful response may be required before a complete global search finishes. Conventional programming habits often make us assume that a central caller must explicitly identify all useful data and methods. MES instead permits accumulated knowledge to develop local entrances and response arrangements.

Preparation must respect selective activation, bounded communication, incremental maintenance, and the possibility of silence. Logical in-place growth is not necessarily physical memory locality. A centralized prototype can test the semantics but cannot establish a neuromorphic or biological advantage.

An open biological question is whether experience-dependent preparation of associative pathways can be functionally distinguished from ordinary retrieval, priming, and action readiness. Comparative neuroscience evidence would be needed independently of the engineering experiments.

## 3. Preparation is not prediction

| Mechanism | Primary output | Example |
|---|---|---|
| Prediction | Estimate of a future event or demand | A scheduling task may recur |
| Cache | Previously computed result or data | Reuse a valid alignment result |
| Prefetch | Earlier movement of data | Load a likely needed method |
| Precomputation | Work performed before demand | Compute a local summary |
| Structural preparation | Changed conditions for later computation | Create a reusable perspective entrance |
| Method learning | Improved procedure or control policy | Learn when to widen a search |

These categories overlap. A cache or adaptive index can implement structural preparation; MES does not claim to invent these mechanisms. Its research question concerns their integration with active knowledge bodies, local evidence, collective discoverability, and validated structural growth.

Prediction can inform preparation, but a preparation policy may also use robust recurring constraints without a precise forecast. Conversely, an accurate prediction need not justify preparation if its cost exceeds the expected benefit.

## 4. Six preparation targets

| Target | Candidate change | Invalidation example |
|---|---|---|
| Addressability | Add a perspective entrance | Perspective schema changes |
| Alignment | Prepare a comparator or alignment plan | Comparator revision changes |
| Collective discovery | Create a complementary group | Membership or applicability changes |
| Evidence computation | Prepare a reusable local summary | Source revision changes |
| Method discovery | Improve a method/path descriptor | Method applicability is falsified |
| Execution readiness | Reserve a bounded resource or prepare a plan | Deadline, permission, or context changes |

The last category is deliberately separated from execution. Preparing a plan does not authorize its execution. A prepared summary does not automatically become evidence for a later query. A new entrance is a routing opportunity, not proof of relevance.

## 5. Preparation across the three co-evolving structures

![Triple co-evolution of knowledge, search structures, and methods](../figures/Fig-007-Triple-Co-Evolution.png)

Following [MES-005](../papers/MES-005-Growing-Search-Intelligence.md), distinguish knowledge K, search structure S, and search method M. A preparation Delta can modify any of these, or propose a validated bundle across them.

- K: improve a method's applicability descriptor without changing its solution algorithm.
- S: add a shared entrance or an alternative bounded localization route.
- M: learn a calling policy that uses the entrance only in an appropriate context.

These changes have different causal effects. An evaluation must isolate each component before attributing improvements to their combination. A new entrance may increase recall while a new policy decreases cost; neither effect should be silently attributed to the other.

## 6. From individual preparation to collective preparation

[EXT-003](EXT-003-From-Individual-to-Collective-Discoverability.md) introduces relationships that learn when knowledge should be discovered together. Such relationships can prepare for future task families.

Consider a feasibility checker, a constructive scheduler, and a local improvement method. Repeated evidence may justify a candidate shared entrance for tasks involving both hard constraints and optimization. The group need not activate all members every time. A cheap feasibility check may precede more expensive calls; a task with no optimization objective may never activate the improvement method.

The group can learn complementary, competitive, or dependency-based readiness. It must retain individual applicability checks and alternative routes. A frequently successful group must not suppress unfamiliar methods simply because they have less historical evidence.

## 7. The preparation lifecycle

```text
Observed workload / validated residual
    -> identify recurring computational bottleneck
    -> propose bounded preparation Delta
    -> evaluate against a no-change baseline
    -> reject, or commit a versioned trial
    -> observe actual future uses and costs
    -> retain, revise, expire, or roll back
```

A proposal can be evaluated in a sandbox or by replay using only information available at the proposal time. Replay estimates are not future observations. A trial may be committed with a limited scope, expiry, and monitoring policy even when its estimated benefit is uncertain, provided its risk and resource costs are acceptable.

A preparation that is never used is not necessarily irrational in hindsight: rare but costly events may justify readiness. Nevertheless, unused preparations consume resources and must be accounted for. Repeatedly unsuccessful preparation should trigger policy learning or retirement.

## 8. Candidate interfaces

The following records extend, rather than replace, the contracts in [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md). Field names are illustrative extension proposals, not new normative requirements.

| Record | Proposed fields |
|---|---|
| PreparationOpportunity | opportunity_id, observation_refs, context_scope, bottleneck, horizon, uncertainty, snapshot_id |
| PreparationProposal | proposal_id, opportunity_ref, delta_bundle_ref, estimated_benefit, estimated_cost, dependencies, budget_ref, expiry |
| PreparationTrial | trial_id, proposal_ref, committed_revision, baseline_ref, policy_version, monitoring_scope, status |
| PreparationUse | trial_ref, query_id, actual_context, validity_check, work_saved_estimate, outcome_ref |
| PreparationReview | trial_ref, observed_costs, quality_metrics, benefit_estimate, uncertainty, decision, provenance |

A proposal references the existing Growth Delta or Delta Bundle rather than bypassing its validation. Proactive offers continue to require valid DiscoverySubscriptions. A PreparationUse records actual use, not a new Echo. Any evidence emitted during use follows SPEC-001 and SPEC-002 semantics, including deduplication and provenance.

```text
propose_preparation(snapshot, observed_residuals, budget)
    -> PreparationProposal | no_proposal
validate_preparation(proposal, baseline, historical_cutoff)
    -> ValidationReport
commit_trial(proposal, report, expected_revision)
    -> PreparationTrial | conflict | rejected
use_preparation(trial, query, snapshot)
    -> valid_route | unavailable | invalidated
review_trial(trial, observations, budget)
    -> retain | revise | expire | rollback
```

Queries retain snapshot consistency. A trial cannot retroactively modify finalized results. Expired or invalidated routes must be excluded from new queries; fallback behavior must be explicit. Dependencies should include semantic versions as well as source revisions.

## 9. Resource-constrained preparation

For a preparation p over a finite horizon H, one illustrative estimate is:

```text
ExpectedNet(p,H) = sum over task families j of
    expected_count(j,H) * expected_saving(p,j)
    - construction_cost(p)
    - maintenance_cost(p,H)
    - validation_cost(p,H)
    - opportunity_cost(p,H)
```

All terms must use a declared common unit, such as weighted work units. Savings may be negative when preparation increases activation or communication. Storage, tail latency, and energy should also be reported separately. If conversions are unjustified, use a vector of objectives and Pareto comparison rather than a scalar sum.

Quality, permissions, and resource ceilings are independent gates. A favorable expected value cannot excuse an invalid evidence claim or an unauthorized action. Forecast uncertainty and distribution shift must be considered. Avoid counting the same saving twice when two preparations serve the same task.

## 10. Worked example: a prepared method entrance

Suppose repeated scheduling queries use different vocabulary for a common task family. The system proposes a new shared entrance that reduces the expected discovery work per eligible query from 12 to 5 units. The method's actual applicability checker remains unchanged.

Assume construction costs 20 units, validation 8, maintenance over the horizon 6, and opportunity cost 8. Total cost is 42 units. The following are hypothetical arithmetic scenarios, not measured results.

| Eligible future queries | Gross saving | Net saving |
|---:|---:|---:|
| 0 | 0 | -42 |
| 3 | 21 | -21 |
| 6 | 42 | 0 |
| 10 | 70 | 28 |

The break-even count is six eligible queries under these assumptions. If the entrance also produces irrelevant activations, their work must be deducted. If the task family changes, the entrance may expire or be revised. A static index or conventional adaptive index could realize the same saving; the experiment must compare against those alternatives.

The preparation is useful only if it improves the actual future search under the same quality requirements. It cannot turn an inapplicable method into an applicable one.

## 11. Residuals that guide future preparation

| Residual | Candidate preparation | Required check |
|---|---|---|
| Repeated missed candidate | Add a descriptor or entrance | Recall and false offers |
| Repeated ambiguous alignment | Prepare a discriminative perspective | Alignment validity |
| Repeated late recognition | Prepare an earlier useful call | Decision quality and latency |
| Repeated redundant calls | Propose a shared entrance | Deduplication and total work |
| Repeated method composition | Prepare a path or group descriptor | Dependencies and applicability |
| Unused or stale preparation | Retire or revise structure | Fallback and maintenance savings |

Residual frequency is not the only criterion. Severity, recurrence uncertainty, and opportunity cost matter. A rare high-impact residual may warrant a bounded readiness policy, while a frequent harmless residual may not.

## 12. MET and CDE relay

[EXT-002](EXT-002-Mountain-Echo-Search-for-Method-Learning.md) proposes MES as a candidate Method Retrieval Kernel for MET. Preparation adds another learning target: methods for deciding what to prepare, when, at which granularity, and when to stop maintaining it.

A MET plugin can propose a preparation policy or reusable alignment method. CDE can represent candidate structural changes, alternatives, and rollback paths. These are candidate mappings, not verified compatibility with every historical interface. The existing MES validation boundary remains authoritative for MES state changes.

Recursion must be bounded: learning a preparation method must not generate an unlimited chain of preparations for learning preparation methods. Use explicit budgets, finite horizons, termination conditions, and a simple fallback policy.

## 13. Failure modes and safeguards

Preparation can amplify historical bias, create self-confirming feedback, consume resources needed by current tasks, or become stale. A popular entrance may attract more calls and appear increasingly useful simply because alternatives were never examined. Evaluate against independent workloads, preserve exploration capacity, and record unvisited alternatives as unknown rather than negative evidence.

Other safeguards include rate limits on offers, dependency invalidation, trial expiry, versioned rollback, bounded group propagation, and separation of preparation from action authorization. A prepared route must not override a current task's constraints. A failed prediction must not silently become a negative observation about the underlying knowledge body.

## 14. Testable hypotheses

| ID | Hypothesis | Falsification condition within declared workload |
|---|---|---|
| AP-H1 | Bounded preparation reduces amortized search work | Net work does not improve after all maintenance costs |
| AP-H2 | Local preparation reduces update amplification | Comparable global/adaptive baseline uses no more update work |
| AP-H3 | Prepared entrances improve timely discovery | No latency benefit at matched recall and precision |
| AP-H4 | Collective preparation improves complementary method discovery | No improvement over independent descriptors at matched budget |
| AP-H5 | Residual-driven preparation transfers to held-out task families | Gains disappear on chronological held-out workloads |
| AP-H6 | Adaptive retirement improves robustness under shift | No improvement over fixed expiry or no-preparation policy |

These are conditional hypotheses, not universal claims. Negative results are valuable relay assets.

## 15. Validation roadmap

Stage 1: implement a deterministic workload simulator with recurring, novel, and shifting task families. Verify expiry, dependency invalidation, budget accounting, snapshot consistency, and fallback.

Stage 2: compare static MES, reactive growth, conventional caching/prefetching, optimized adaptive indexing, and anticipatory MES using identical IRs, matching rules, workloads, and quality thresholds. Include an oracle forecast only as a clearly labeled upper-bound reference, never as a deployable baseline.

Stage 3: evaluate chronological train/validation/test splits. All proposals must use only past observations. Include a cold-start phase, a stable phase, and a distribution shift. Count construction, validation, maintenance, failed proposals, unused structures, and rollback costs.

Stage 4: ablate individual preparation, collective preparation, method-policy adaptation, and retirement. Report recall, precision, false offers, P50/P95/P99 latency, total work, communication, memory, and maintenance overhead. Repeat across seeds and report uncertainty.

Stage 5: transfer to music-fragment retrieval and method-path retrieval. Separate gains due to representation, routing, and method learning. A physical distributed implementation is a later experiment; logical locality alone does not demonstrate energy or communication advantages.

## 16. Explicit leftovers and Collective Learning

Open questions include how to estimate the value of rare opportunities, how to allocate preparation budgets among competing knowledge neighborhoods, how to detect self-reinforcing discovery bias, how to transfer preparation policies across domains, and how to maintain useful exploration under resource pressure.

Researchers in adaptive indexing, caching, associative memory, online learning, planning, and neuromorphic computing are invited to contribute a reproducible Delta or a counterexample. Biological researchers may independently investigate functional analogies to priming and readiness. No claim of biological ancestry or novelty over these fields is established by this extension.

## 17. Closing principle

**Let accumulated structures improve the conditions of future computation. Let uncertainty limit preparation, evidence govern use, and observed value determine what deserves to remain.**

## Related documents

- [MES-004 — When Passive Pieces Come Alive](../papers/MES-004-When-Passive-Pieces-Come-Alive.md)
- [MES-005 — Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
- [SPEC-003 — Variable Granularity Localization](../specs/SPEC-003-Variable-Granularity-Localization.md)
- [SPEC-004 — In-Place Growth and Discoverability](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md)
- [EX-004 — A Method That Learns to Be Found](../examples/EX-004-A-Method-That-Learns-to-Be-Found.md)
- [EXT-002 — Mountain-Echo Search for Method Learning](EXT-002-Mountain-Echo-Search-for-Method-Learning.md)
- [EXT-003 — From Individual to Collective Discoverability](EXT-003-From-Individual-to-Collective-Discoverability.md)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md)
