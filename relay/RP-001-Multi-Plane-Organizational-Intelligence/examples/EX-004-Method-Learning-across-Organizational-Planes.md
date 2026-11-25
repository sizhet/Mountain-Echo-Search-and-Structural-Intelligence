# EX-004 — Method Learning across Organizational Planes

**Project:** MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0 (proposed)  
**Status:** Executable synthetic retrieval and transfer-gating fixture; real transfer and learning validation pending  
**License:** Apache-2.0, inherited from MES-SI

## 1. From organizing objects to organizing methods

The first three examples demonstrate transformation, associative localization and alternative evidence. This example treats a method itself as a native object. A method may be difficult to discover by its name or application domain but easy to discover through its solution path, prerequisites, failure signature or residual structure.

The central research question is not merely whether a larger method library improves retrieval. It is whether reorganizing the same library exposes transferable computational structures that a domain-oriented organization misses. A second question is whether a method can acquire better discoverability without silently changing its executable semantics.

This is a bridge from MES-SI to Method Evolution and Transfer (MET). The method library is a population of native objects; its multiple organizations are independently replaceable computational planes. The proposed architecture does not require a new neural model, nor does it establish that human brains use such planes.

## 2. Research contract

This example targets MPOI-SD-002, SD-004, SD-005, SD-007, SD-008 and SD-009, with particular emphasis on H-003, H-006, H-007 and H-008 in the [core paper](../RP-001-Beyond-Mountain-Echo-Search.md).

| Contract | Application |
|---|---|
| [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md) | Native identity, versioned projection and typed plane outputs |
| [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md) | Independent method and plane authority; optional calling |
| [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md) | Evidence lineage, alignment, residual and bounded relay |
| [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md) | Proposal, trial, validation and publication of new organizations |

The executable fixture implements only a restricted synchronous retrieval and eligibility gate. It does not execute the retrieved methods, train a model or implement the full K0–K2 kernel. Its ground truth is a declared synthetic eligibility and structural-match oracle, not observed task success.

## 3. Native method population

A native method record owns its identity, revision, executable reference, input/output contract, applicability constraints and validation history. Its projections may contain descriptors but may not overwrite its executable behavior.

For the small fixture, executable references are conceptual; no executable solver is supplied. Each record has a domain, function, ordered path, required capabilities and residual signature. All records are synthetic descriptions of familiar method families.

| ID | Domain | Function | Ordered path | Required capabilities | Residual |
|---|---|---|---|---|---|
| M1 | signal | isolate | observe, transform, select, reconstruct | sampled | mixed_components |
| M2 | scheduling | allocate | observe, branch, bound, select | finite, bound | conflict |
| M3 | diagnosis | isolate | observe, branch, bound, select | finite, bound | ambiguity |
| M4 | scheduling | allocate | observe, rank, select | rankable | conflict |
| M5 | software | isolate | observe, split, test, narrow | testable | ambiguity |
| M6 | manufacturing | isolate | observe, split, test, narrow | testable | defect |
| M7 | logistics | allocate | observe, branch, bound, select | finite, bound | conflict |
| M8 | search | isolate | observe, split, test, narrow | monotone | ambiguity |

These labels are intentionally small and hand-authored. For example, the path of M8 is only a coarse description of a monotone search procedure. Sharing a path does not establish equivalent semantics. M2 and M7 may require very different objective functions and state representations despite their identical abstract paths.

## 4. Five organizational planes

| Plane | Projection | Computation | Limitation |
|---|---|---|---|
| P1 Function | function tag | exact lookup | broad functional similarity |
| P2 Problem | domain tag | exact lookup | misses cross-domain candidates |
| P3 Path | ordered step tuple | exact path lookup | coarse abstraction; order matters |
| P4 Prerequisite | required capability set | subset eligibility | declared eligibility is not correctness |
| P5 Residual | residual signature | exact lookup | shared symptoms may have different causes |

P0 is the native method population. Each plane uses references to P0 at a pinned snapshot. A practical implementation may use an inverted index, trie, graph or vector retrieval with explicit alignment. The fixture uses simple dictionaries and sets so the semantics remain inspectable.

![Multi-plane organizational architecture](../figures/Fig-001-Multi-Plane-Organizational-Architecture.png)

*Planned Figure 1. The same native population can support multiple organizations without a mandatory common internal algorithm.*

The path plane preserves order: a method that tests before splitting is not automatically equivalent to one that splits before testing. The prerequisite plane treats an absent capability as not established; it does not infer that the capability is impossible. A missing descriptor must be represented as unknown in a real implementation rather than silently converted to an empty requirement set.

## 5. Three transfer queries

The queries are declared before executing retrieval. Each asks for a method with a particular abstract path and function, subject to capabilities that the target environment is assumed to possess. The oracle returns every method satisfying these three declared conditions. Domain and residual are diagnostic perspectives, not mandatory constraints in this particular fixture.

| Query | Target domain | Function | Path | Available capabilities | Residual |
|---|---|---|---|---|---|
| Q1 | scheduling | allocate | observe, branch, bound, select | finite, bound | conflict |
| Q2 | manufacturing | isolate | observe, split, test, narrow | testable | defect |
| Q3 | diagnosis | isolate | observe, split, test, narrow | testable | ambiguity |

Q1 explores transfer between scheduling and logistics. Q2 explores transfer between manufacturing and software. Q3 deliberately creates a mismatch between a domain-local method and the requested path. M8 is a counterexample: it shares the path but requires a monotonicity property not established by Q2 or Q3.

The expected oracle sets are Q1={M2,M7}, Q2={M5,M6}, Q3={M5,M6}. These sets are consequences of the fixture definition. They are not independent labels from real applications.

## 6. Retrieval, gating and cross-plane residual

Compare four retrieval policies under the same oracle:

- B0: domain lookup alone, without applicability filtering.
- B1: domain lookup followed by the common function, path and prerequisite gate.
- B2: exhaustive native scan followed by that same gate.
- P: path lookup followed by the common gate.

B0 illustrates a weak retrieval policy, not a competitive production baseline. B1 isolates the effect of the domain candidate generator. B2 is the exact correctness baseline. P is a simple indexed implementation, not a claim of superiority over conventional indexing.

For each query, let D be the domain candidate set and L the path candidate set. The directional retrieval residual is the pair `(L - D, D - L)`. This is a set discrepancy over aligned method identities and a common snapshot, not a numeric difference between incompatible scores. It is not independent evidence that any method will succeed. The eligibility gate localizes the discrepancy further into admitted candidates, function mismatches and missing prerequisites.

For Q3, D={M3}, L={M5,M6,M8}. The residual exposes three alternative candidates. M8 is withheld because monotonicity is not established; M5 and M6 become transfer proposals. M3 is not rejected as a method in general; it fails the current requested path contract.

## 7. Reproducible reference fixture

Run the following Python 3 code without third-party dependencies. The code counts candidate gate evaluations, not physical operations or wall-clock time. Index construction is excluded from those counts and must be included in a lifecycle benchmark.

```python
from dataclasses import dataclass
from collections import defaultdict

@dataclass(frozen=True)
class Method:
    id: str
    domain: str
    function: str
    path: tuple
    requires: frozenset
    residual: str

T = ('observe', 'transform', 'select', 'reconstruct')
B = ('observe', 'branch', 'bound', 'select')
S = ('observe', 'split', 'test', 'narrow')
G = ('observe', 'rank', 'select')

def m(i, d, f, p, req, r):
    return Method(i, d, f, p, frozenset(req), r)

native = (
    m('M1','signal','isolate',T,['sampled'],'mixed_components'),
    m('M2','scheduling','allocate',B,['finite','bound'],'conflict'),
    m('M3','diagnosis','isolate',B,['finite','bound'],'ambiguity'),
    m('M4','scheduling','allocate',G,['rankable'],'conflict'),
    m('M5','software','isolate',S,['testable'],'ambiguity'),
    m('M6','manufacturing','isolate',S,['testable'],'defect'),
    m('M7','logistics','allocate',B,['finite','bound'],'conflict'),
    m('M8','search','isolate',S,['monotone'],'ambiguity'),
)
before = repr(native)
by_id = {x.id:x for x in native}
indexes = {}
for field in ('domain','function','path','residual','requires'):
    idx = defaultdict(set)
    for x in native:
        idx[getattr(x,field)].add(x.id)
    indexes[field] = idx
queries = (
    ('Q1','scheduling','allocate',B,{'finite','bound'},'conflict',{'M2','M7'}),
    ('Q2','manufacturing','isolate',S,{'testable'},'defect',{'M5','M6'}),
    ('Q3','diagnosis','isolate',S,{'testable'},'ambiguity',{'M5','M6'}),
)

def metrics(found, truth):
    return len(found & truth), len(found), len(truth)

totals = {k:[0,0,0,0] for k in ('B0','B1','B2','P')}
for qid, domain, function, path, caps, residual, truth in queries:
    def gate(ids):
        return {i for i in ids if by_id[i].function == function
                and by_id[i].path == path and by_id[i].requires <= caps}
    D = indexes['domain'][domain]
    L = indexes['path'][path]
    all_ids = set(by_id)
    policies = {'B0':(D,0),'B1':(gate(D),len(D)),
                'B2':(gate(all_ids),len(all_ids)), 'P':(gate(L),len(L))}
    assert policies['B2'][0] == truth
    assert policies['P'][0] == truth
    assert policies['B1'][0] <= truth
    assert all(by_id[i].requires <= caps for i in policies['P'][0])
    assert L == {x.id for x in native if x.path == path}
    for key,(found,cost) in policies.items():
        for j,v in enumerate((*metrics(found,truth),cost)):
            totals[key][j] += v
    print(qid, 'domain',sorted(D),'path',sorted(L),'admitted',sorted(gate(L)))
    if qid == 'Q3':
        assert L-D == {'M5','M6','M8'} and D-L == {'M3'}
        assert 'M8' not in gate(L)
        assert not gate(D)
        # Same steps in a different order are not an exact path match.
        assert not indexes['path'].get(tuple(reversed(path)),set())
assert repr(native) == before
assert totals['B2'] == [6,6,6,24]
assert totals['P'] == [6,6,6,9]
assert totals['B1'] == [2,2,6,4]
assert totals['B0'] == [2,4,6,0]
for k,(tp,n,t,cost) in totals.items():
    print(k, 'precision',tp/n,'recall',tp/t,'gate evaluations',cost)
```

## 8. Executed results and interpretation

| Policy | True positives | Returned | Micro precision | Micro recall | Gate evaluations |
|---|---:|---:|---:|---:|---:|
| B0 domain only | 2 | 4 | 0.50 | 0.3333 | 0 |
| B1 domain + gate | 2 | 2 | 1.00 | 0.3333 | 4 |
| B2 exhaustive + gate | 6 | 6 | 1.00 | 1.00 | 24 |
| P path + gate | 6 | 6 | 1.00 | 1.00 | 9 |

All assertions in the reference fixture passed. P reduces gate evaluations by 62.5% relative to B2 for these three queries. This is an operation count for a deliberately favorable exact-path index, not a measured speedup. B0 has zero gate evaluations because it omits the gate entirely; its retrieval work is not zero. P and B2 are equivalent only with respect to the specified oracle. The fixture does not measure method execution quality, adaptation effort or transfer success.

The function and residual planes provide diagnostic views; they are not additional independent votes in P. The prerequisite plane is represented by the common subset gate. A full multi-plane policy could intersect or union candidate sets under a declared completeness contract. Intersecting every plane would be incorrect here because domain and residual equality are not necessary conditions for the oracle.

## 9. From candidate retrieval to method transfer

A production transfer procedure should proceed through distinct states: DISCOVERED, CONDITIONALLY_ELIGIBLE, ADAPTED, TRIAL_VALIDATED and AUTHORIZED. Failure or insufficient evidence produces REJECTED or DEFERRED. These are example-local transfer workflow labels, not replacements for the plane lifecycle in SPEC-004.

For Q3, a transfer adapter would map software test isolation (M5) or manufacturing defect isolation (M6) into a diagnosis task. It must identify the target's test operator, partitioning rule, observation model, stopping condition, cost and safety constraints. It must check whether the target actually supports the required tests and whether the tests discriminate candidate explanations. A method that is structurally discoverable may be unusable because its assumptions fail.

A bounded METHOD relay can carry a candidate method reference and its supporting descriptors to a target adaptation plane, following SPEC-003. The envelope must retain the source snapshot, root execution, lineage, budget and authority scope. The target may return a trial result or an explicit leftover; it may not silently publish a changed method. All projections from one method description share lineage and must not be counted as independent confirmations.

## 10. Learning how a method is found

A failed retrieval can be localized to a missing method, missing descriptor, incorrect alignment, insufficient routing coverage, failed prerequisite or failed execution. Only some of these justify changing the organizational plane.

Suppose a later independently validated trial demonstrates that M5 is useful for a new class of diagnosis tasks. A method owner may propose a new descriptor, or a plane owner may propose an additional path association. Preserve the original method revision and trial evidence. A changed descriptor is not itself a changed executable method. A new executable adapter requires its own version and validation.

The learning loop is: observe retrieval failure; localize the residual; propose a descriptor or plane delta; probe on development tasks; evaluate on untouched tasks; compare against the incumbent; commit or defer under SPEC-004. Avoid using the same successful trial as both the source of a new descriptor and the independent test of its generalization. Log failed trials as well as successes.

A path plane may itself be a candidate organizational discovery. This example supplies it manually; it does not demonstrate autonomous discovery. A future MET unit could generate candidates such as ordered subsequence, dependency graph, precondition-effect graph or failure-path index. CDE can explore these under finite budgets and retain the incumbent if no candidate produces sufficient validated benefit.

![Learning and evolving organizational planes](../figures/Fig-004-Learning-and-Evolving-Organizational-Planes.png)

*Planned Figure 4. Residual-driven candidate generation and constrained validation of organizational planes.*

## 11. Counterexamples and research boundaries

Exact path equality can miss semantically equivalent paths with different step granularity. Conversely, coarse path equality can admit methods whose operators have incompatible meanings. Prerequisite tags can be incomplete, stale or incorrectly inferred. A residual label can group unrelated causal mechanisms. A frequently reused method can dominate retrieval feedback and suppress less explored alternatives. The fixture intentionally avoids these complexities; none is solved by adding more indexes alone.

Competitive baselines should include conventional multi-field indexing, faceted retrieval, graph-based workflow retrieval, embedding retrieval with reranking, and a hybrid retriever with the same eligibility checks. Compare equal candidate budgets, equivalent correctness targets, index construction and maintenance costs, adaptation cost, held-out task success, abstention quality and latency. Include tasks with no suitable method, ambiguous descriptors, stale versions and misleading surface similarities. Report uncertainty across task families rather than treating the three synthetic queries as a representative sample.

Brain-inspired motivation: humans sometimes retrieve a technique through an analogy rather than a domain label. This motivates multiple access paths and local association growth, but the example does not establish a biological mechanism. Logical in-place method ownership is compatible with distributed or centralized physical implementations.

## 12. Example-level conformance checks

| ID | Check | Status |
|---|---|---|
| ML01 | Native records remain unchanged | Executed |
| ML02 | Path projection matches native ordered tuples | Executed |
| ML03 | Exhaustive gate agrees with declared oracle | Executed |
| ML04 | Path retrieval agrees with declared oracle | Executed |
| ML05 | Domain-gated results are a subset of oracle | Executed |
| ML06 | Admitted methods satisfy declared prerequisites | Executed |
| ML07 | Q3 directional set residual is preserved | Executed |
| ML08 | M8 is withheld for missing monotonicity | Executed |
| ML09 | Reversed path does not match exact index | Executed |
| ML10 | Aggregate counts match expected values | Executed |
| ML11 | Versioned relay and lineage enforcement | Pending kernel integration |
| ML12 | Adapted method succeeds on held-out tasks | Pending |
| ML13 | Learned descriptor improves unseen-task retrieval | Pending |
| ML14 | Lifecycle benefit versus competitive baselines | Pending |

The executed checks concern the embedded fixture only; they do not certify SPEC-001 through SPEC-004. The planned figures and companion documents are forward references in the RP-001 directory structure.

## 13. Relay and next steps

The immediate successor is [EX-005](EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md), which moves from manually supplied alternative organizations toward candidate plane discovery and lifecycle evaluation. The [MET extension](../extensions/EXT-002-MET-and-Organizational-Plane-Discovery.md) should develop the distinction between learning a method, learning its discoverability, and learning how to construct an organization for a method population. Record the evidence status in [CLAIMS-AND-EVIDENCE](../research/CLAIMS-AND-EVIDENCE.md) and the held-out validation plan in [MVP-VALIDATION-ROADMAP](../research/MVP-VALIDATION-ROADMAP.md).

The research opportunity is to preserve executable method identity while allowing the structures that make methods discoverable to evolve. The ultimate criterion is not the number of associations or planes but validated transfer utility under resource and authority constraints.

> Preserve the method. Learn its paths of discovery. Validate transfer before claiming capability.
