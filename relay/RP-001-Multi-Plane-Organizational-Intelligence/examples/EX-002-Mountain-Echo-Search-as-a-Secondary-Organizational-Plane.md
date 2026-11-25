# EX-002 — Mountain-Echo Search as a Secondary Organizational Plane

**Project:** MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0 (proposed)  
**Status:** Executed synthetic reference fixture; full kernel conformance and performance validation pending  
**License:** Apache-2.0, inherited from MES-SI

## 1. From transformation to reorganization

[EX-001](EX-001-Fourier-Transform-as-an-Alternative-Computational-Plane.md) showed how a different representation makes signal components accessible. This example keeps the native representation intact and changes the organization of access. A population of native IRs can retain its vertical object structure while a secondary plane organizes corresponding perspectives horizontally. Search becomes a cooperation between the organization that locates candidates and the native operations that evaluate them.

The mountain-echo metaphor is not a prescription for a linked list, broadcast network or neural mechanism. It motivates shared addressing, selective activation, local comparison and evidence collection. The question here is whether these functions survive a replacement of the organizational topology without rewriting native comparison or scoring.

![Multi-plane organizational architecture](../figures/Fig-001-Multi-Plane-Organizational-Architecture.png)

*Planned figure: the native population and its independent organizational planes.*

## 2. Research contract

This lab addresses MPOI-SD-001 through SD-004 and hypotheses H-002 and H-003. It is a small K0 fixture, with evidence lineage requirements motivated by K1. It is not a complete implementation of either profile.

- [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md): native identity, projection, snapshot and typed execution.
- [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md): membership, perspective alignment, invocation and response collection.
- [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md): evidence dependence and comparison.
- [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md): validated topology replacement and lifecycle costs.

The parent [MES-SI calling contract](../../../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) and [variable-granularity contract](../../../specs/SPEC-003-Variable-Granularity-Localization.md) remain authoritative for full MES adapters. The toy below implements only a restricted, synchronous, read-only subset.

## 3. Native objects and shared perspectives

Create 32 immutable synthetic IRs, O00 through O31. Each has two ordinal features called ear and tail, with values in 0 through 7. These are artificial coordinates, not biological measurements or species probabilities. For index i, ear = i mod 8 and tail = (3i + floor(i/8)) mod 8. A query observes ear=2 and tail=6. Each perspective uses the same native comparator:

`similarity(v,q) = 1 - abs(v-q)/7`.

The final score is `(2*ear_similarity + tail_similarity)/3`. The weights are fixed before the experiment. Scores are nonnegative in this restricted fixture; the general MES contract permits signed evidence. No calibration to recognition confidence is claimed.

Same perspective does not mean same value. Ear nodes share a semantic axis, while values on that axis can be grouped or ordered. The native IR owns the feature and comparison semantics. The secondary plane owns routing. A membership reference is not an additional observation.

## 4. Three interchangeable organizations

| Organization | Routing method | Native operation |
|---|---|---|
| Chain | Linear scan of perspective entries | Unchanged |
| Group | Shared value entrances; enumerate qualifying groups | Unchanged |
| Differential tree | Balanced interval hierarchy over ordered value groups; prune disjoint intervals | Unchanged |

The chain is represented by sequential iteration, not a physical linked-list benchmark. Group entrances represent logical shared addresses; the implementation enumerates keys. The tree is a restricted differential localization example using exact ordinal interval bounds, not a general learned differential tree. All three use the same snapshot and candidate predicate: include an object if at least one feature lies within distance one of its query value.

```text
Native IR O00: [ear] [tail]
Native IR O01: [ear] [tail]
       ...
Native IR O31: [ear] [tail]

Ear plane:  chain OR value groups OR interval hierarchy
Tail plane: chain OR value groups OR interval hierarchy
                  |
           candidate union
                  |
        native comparison of both features
                  |
         deduplicated score and ranking
```

The two perspective indexes may be components of one search plane or separate cooperating planes. The fixture chooses the former. Neither choice changes the native comparator.

## 5. Separate routing, activation and evidence

The query calls each perspective once. The routing algorithm returns candidate identities; a union eliminates duplicate candidate activations. Each activated candidate then evaluates both observations through the native comparator. This second phase is essential: a candidate found by its ear feature still needs tail evidence. A group hit is not itself a positive echo.

Echo identity in this restricted snapshot is `(query_id, object_id, observation_index)`. Production identity must also preserve revision, operation, provenance and scope under the parent MES contract. Reaching the same candidate through two routes must not double its evidence. Distinct observations are not necessarily statistically independent merely because their IDs differ.

The model exhausts the declared routing predicate and fully evaluates the activated set. It does not exhaust the entire population. Unseen objects are not assigned zero scores or negative evidence. Candidate-set ranking and population-wide recognition are different claims.

## 6. Executable reference fixture

Save the following block as `ex002.py` and run `python ex002.py` with Python 3. No third-party packages are required. The code builds its indexes inside each execution for clarity; construction is excluded from the reported query counters. No concurrency, physical locality or wall-clock speedup is measured.

```python
from collections import defaultdict
from hashlib import sha256
from json import dumps

# Immutable native IRs: (identity, ear, tail), artificial ordinal features.
objects = tuple((f'O{i:02}', i % 8, (3*i + i//8) % 8) for i in range(32))
query = (2, 6)
weights = (2, 1)
radius = 1

def fingerprint():
    return sha256(dumps(objects).encode()).hexdigest()

def native_compare(value, observed):
    return 1 - abs(value-observed)/7

def execute(mode):
    by_id = {o[0]: o for o in objects}
    groups = [defaultdict(list), defaultdict(list)]
    for oid, *values in objects:
        for p, v in enumerate(values):
            groups[p][v].append(oid)
    keys = [sorted(g) for g in groups]
    counters = dict(addresses=0, routing_tests=0, member_visits=0,
                    native_comparisons=0)
    candidates = set()
    for p, q in enumerate(query):
        counters['addresses'] += 1
        if mode == 'chain':
            for oid, *values in objects:
                counters['member_visits'] += 1
                counters['routing_tests'] += 1
                if abs(values[p]-q) <= radius:
                    candidates.add(oid)
        else:
            if mode == 'group':
                selected = []
                for k in keys[p]:
                    counters['routing_tests'] += 1
                    if abs(k-q) <= radius:
                        selected.append(k)
            elif mode == 'tree':
                # Explicit balanced interval tree over sorted value keys.
                selected = []
                def visit(lo, hi):
                    if lo >= hi:
                        return
                    counters['routing_tests'] += 1
                    if keys[p][hi-1] < q-radius or keys[p][lo] > q+radius:
                        return
                    if hi-lo == 1:
                        selected.append(keys[p][lo]); return
                    mid = (lo+hi)//2
                    visit(lo, mid); visit(mid, hi)
                visit(0, len(keys[p]))
            else:
                raise ValueError(mode)
            for k in selected:
                for oid in groups[p][k]:
                    counters['member_visits'] += 1
                    candidates.add(oid)
    scores = {}
    echoes = set()
    for oid in sorted(candidates):
        score = 0
        for p, q in enumerate(query):
            eid = ('Q1', oid, p)
            assert eid not in echoes
            echoes.add(eid)
            counters['native_comparisons'] += 1
            score += weights[p]*native_compare(by_id[oid][p+1], q)
        scores[oid] = score/sum(weights)
    ranking = sorted(scores, key=lambda oid: (-scores[oid], oid))
    return candidates, scores, ranking, counters

before = fingerprint()
results = {m: execute(m) for m in ('chain','group','tree')}
expected = {o[0] for o in objects if any(abs(o[p+1]-query[p]) <= radius for p in range(2))}
for m, (ids, scores, rank, counts) in results.items():
    assert ids == expected
    assert scores == results['chain'][1]
    assert rank == results['chain'][2]
    assert counts['native_comparisons'] == 2*len(ids)
    print(m, len(ids), rank[:3], counts)
assert fingerprint() == before
full = {o[0]: sum(w*native_compare(v,q) for w,v,q in zip(weights,o[1:],query))/sum(weights) for o in objects}
assert max(full.values()) == max(results['chain'][1].values())
print('unseen',len(objects)-len(expected),'top score',max(full.values()))
```

## 7. Recorded execution results

The reference block was executed successfully during preparation of this document. All embedded assertions passed.

| Metric | Chain | Group | Differential tree |
|---|---:|---:|---:|
| Logical perspective calls | 2 | 2 | 2 |
| Routing tests | 64 | 16 | 18 |
| Membership visits | 64 | 24 | 24 |
| Unique activated candidates | 20 | 20 | 20 |
| Native comparisons | 40 | 40 | 40 |
| Unseen objects | 12 | 12 | 12 |
| First three ranked IDs | O02, O10, O25 | O02, O10, O25 | O02, O10, O25 |

All three candidate sets, score dictionaries and ordered rankings are identical. The native fingerprint is unchanged. The best activated score is 1.0 and agrees with the maximum from an exhaustive native scoring oracle. The oracle is an additional validation computation, not included in the query counters.

The group implementation performs fewer routing tests than the tree on this small domain. This is a useful counterexample to a universal claim that hierarchical organization is always superior. Tree traversal includes internal interval tests; group routing uses direct enumeration of only eight keys per perspective. Routing tests and membership visits are distinct counters, potentially overlapping operations; they should not be summed as a calibrated runtime estimate.

## 8. Coverage and early recognition

For this particular comparator, an object outside both radius-one neighborhoods has each integer feature distance at least two. Its score is therefore at most 5/7. The best activated score of 1.0 exceeds that bound. This analytically certifies the maximum for this fixture, not a general MES early-stop rule. The code also checks the maximum using exhaustive scoring.

The activated ranking is not a complete population ranking. For general top-k certification, compare the kth candidate's lower bound against all remaining upper bounds, including unseen candidates, and account for ties. For noisy observations, learned routing or uncertain mappings, the simple bound may fail. Unknown coverage must remain unknown. Timeout, cancellation and budget exhaustion cannot be reported as exhaustive completion.

## 9. Cost and lifecycle interpretation

Let N be the population size, D the number of perspectives, K the number of distinct keys per perspective, and A the number of activated objects. Linear routing examines O(DN) entries. Enumerated groups examine O(DK) keys plus qualifying memberships. A balanced ordered hierarchy can support range reporting with O(log K + L) visited nodes per perspective under suitable implementation and distribution assumptions, where L is the number of reported keys; membership expansion still costs work. Native scoring costs O(AD) in this fixture.

These are logical operation models, not measured physical costs. Group and tree construction, memory, cache behavior, synchronization, message fan-out and updates must be included in a real benchmark. A shared address is not an O(1) guarantee for activating all members. In a changing population, stale membership can invalidate completeness. Versioned projection and snapshot fencing are required before publishing replacement indexes.

A lifecycle comparison should measure build and validation cost, query work, update frequency, storage, communication, and the cost of missed candidates. A flat group may be preferable for small stable domains; a hierarchy may become useful when the value domain grows or when range localization is selective. An optimized conventional inverted index or sorted range index is an essential baseline, not an opponent to exclude by definition.

## 10. Counterexamples and failure probes

| Probe | Expected behavior |
|---|---|
| All objects have the same feature value | Group compression does not remove member activation work |
| Query outside supported schema | Reject or explicitly align; do not silently compare |
| Duplicate route to a candidate | Deduplicate observation evidence |
| Missing tail observation | Declare missing scope; do not fabricate a negative score |
| Stale membership after native revision | Fence or rebuild; do not claim current completeness |
| Approximate tree prunes a valid group | Report reduced coverage; reject exact-equivalence claim |
| Changed comparator or weights | New task contract; no topology-only equivalence claim |
| Budget expires before all echoes arrive | Return partial status and unresolved coverage |

These are proposed extension tests, not executed results. In particular, the fixture uses complete observations and immutable objects; it does not simulate missing data or concurrent revisions.

## 11. Brain-inspired design and DBM

Temporarily remove the assumption that a central caller knows every candidate address. A shared perspective entrance might propagate a trigger to local structures, which compare their own stored values and respond. This motivates distributed logical ownership and selective activation. The reference program intentionally uses ordinary Python containers to test semantics before exploring physical implementations.

No claim is made that the brain uses these explicit chains, groups or interval trees. The biological question remains open: how do shared triggers, associative organization, local processing and resource constraints interact in recognition? Physical locality and energy advantages require separate evidence. The engineering opportunity is to decouple organizational discovery from the native representation and to test multiple implementations under equivalent semantics.

## 12. Conformance and next experiments

| ID | Check | Status |
|---|---|---|
| E2-01 | All three candidate sets equal the independently enumerated predicate | Executed, passed |
| E2-02 | Score dictionaries equal across topologies | Executed, passed |
| E2-03 | Deterministic rankings equal across topologies | Executed, passed |
| E2-04 | Exactly two native comparisons per activated candidate | Executed, passed |
| E2-05 | No duplicate echo identity within execution | Executed, passed |
| E2-06 | Native fingerprint preserved | Executed, passed |
| E2-07 | Maximum agrees with exhaustive oracle | Executed, passed |
| E2-08 | Unseen upper bound under stated comparator | Analytic, fixture-specific |
| E2-09 | Missing observations and partial completion | Pending |
| E2-10 | Revision fencing and authorized replacement | Pending |
| E2-11 | Independent optimized baseline and lifecycle benchmark | Pending |
| E2-12 | Full SPEC-001 through SPEC-004 adapter conformance | Pending |

Next, vary N, K, selectivity, skew, overlap and update rate. Compare exact candidate recall, ranking quality, memory, latency and end-to-end costs under identical task semantics. Separate a frozen topology from adaptive topology selection. Use held-out query distributions to evaluate whether MET can learn a useful organization policy; use SPEC-004 to govern proposals, validation and rollback. Do not count the same observation twice when relaying results to another plane.

## 13. Relay conclusion

The experiment establishes a narrow constructive result: three different routing organizations can produce identical candidate and scoring semantics while preserving native objects, and their logical routing costs can differ. It does not establish superiority over established indexes, biological plausibility or a universal speedup.

The organizational plane is a replaceable computational object. Its value depends on the task, evidence semantics and resource constraints. The next example, [EX-003 — CDS and Cross-Plane Credit Risk Revelation](EX-003-CDS-and-Cross-Plane-Credit-Risk-Revelation.md), introduces an external evidence source rather than merely reorganizing existing observations.

> Preserve native computation. Change the organization of access. Validate equivalence before claiming efficiency.
