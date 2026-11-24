# EX-003 — Individual versus Group Calling

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Synthetic reference lab; executable teaching model; full conformance and physical performance validation pending

## 1. Can we call a whole mountain group?

Imagine that six mountains contain knowledge relevant to a question. We could address each mountain separately, send six calls concurrently, or address a shared entrance through which the mountains receive a call. We might even address a larger group containing several smaller groups.

The question is not whether one of these arrangements must always win. It is whether the organization of calling can itself become a useful, learnable part of search intelligence.

[EX-001](EX-001-Recognizing-an-Animal.md) introduced local evidence accumulation. [EX-002](EX-002-Recognizing-a-Song-from-a-Fragment.md) introduced evidence arriving over time. Here we hold the evidence semantics constant and vary the calling organization.

![Individual and group calling](../figures/Fig-004-Individual-and-Group-Calling.png)

## 2. Brain-inspired thinking: remove a familiar convenience

A conventional program can maintain an explicit list of addresses and iterate over it. From a DBM-inspired perspective, temporarily remove that convenience: suppose the caller knows a shared trigger but does not know every responding knowledge node. Suppose local structures can receive a trigger, compare locally and respond without transferring their entire stored representation.

What alternative structures become possible? Shared entrances, overlapping groups, selective activation and local evidence accumulation are candidates. These are engineering design exercises, not assertions about neural anatomy. The brain may use combinations of mechanisms unlike any of the explicit data structures below.

In-place computation here means that comparison is logically owned by the responding knowledge node. The Python model does not establish physical memory locality or energy savings.

## 3. Separate four dimensions

| Dimension | Question |
|---|---|
| Addressing | Is the target an individual node or a shared entrance? |
| Scheduling | Are activations sequential or concurrent? |
| Propagation | How does a trigger reach members and subgroups? |
| Echo transport | Are evidence records delivered individually or in a shared envelope? |

Parallel individual calling is not group addressing. Group addressing does not imply parallel execution. A shared echo envelope does not imply that its evidence is independent of evidence received elsewhere.

The lab uses E0 lossless echo semantics from [SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md). All complete runs must yield identical evidence and ranking. Group membership is routing information, not proof of a match.

## 4. A small mountain landscape

Use a synthetic query about a tail-like feature. Each node represents a local Perspective observation owned by a candidate IR. Scores are artificial signed integers, not animal probabilities.

| Node | Candidate | Local evidence |
|---|---|---:|
| a | Fox | +3 |
| b | Cat | +1 |
| c | Dog | -1 |
| d | Wolf | +2 |
| e | Fox | +1 |
| f | Dog | +1 |

The two Fox nodes represent distinct evidence identities; the two Dog nodes likewise. The same node reached by multiple paths must contribute only once. A negative contribution is an explicit local comparison result, never inferred from silence.

```text
Flat entrance F --> a b c d e f

Root R --> A --> a b c
       --> B --> c d e f
```

The groups overlap at c. A complete search produces Fox=4, Wolf=2, Cat=1, Dog=0. This ranking is a fixture outcome, not a calibrated recognition decision.

## 5. Four calling plans

1. INDIVIDUAL: six individually addressed calls, executed sequentially.
2. PARALLEL_INDIVIDUAL: the same six calls, potentially scheduled concurrently.
3. GROUP: one call to F, followed by six membership-edge traversals.
4. HIERARCHICAL_GROUP: one call to R, followed by subgroup and membership traversals, including a duplicate route to c.

All plans use the same immutable fixture, matching rule and query identity. The individual plans receive the full target list as an input; the group plans receive an entrance ID. The cost of constructing those inputs is excluded from the toy execution counts and must be included in an end-to-end benchmark.

## 6. Executable reference model

Save the following block as `ex003.py` and run `python ex003.py` with Python 3. No external packages are required. The model is deliberately synchronous. The parallel label represents an alternative scheduling plan, not measured concurrent execution.

```python
from collections import Counter, deque

NODES = {
    'a': ('Fox', 3), 'b': ('Cat', 1), 'c': ('Dog', -1),
    'd': ('Wolf', 2), 'e': ('Fox', 1), 'f': ('Dog', 1),
}
GROUPS = {
    'F': tuple(NODES), 'R': ('A', 'B'),
    'A': ('a', 'b', 'c'), 'B': ('c', 'd', 'e', 'f'),
}


def run(mode, budget=100, groups=None):
    if budget < 0:
        raise ValueError('negative budget')
    groups = GROUPS if groups is None else groups
    roots = {
        'INDIVIDUAL': tuple(NODES),
        'PARALLEL_INDIVIDUAL': tuple(NODES),
        'GROUP': ('F',), 'HIERARCHICAL_GROUP': ('R',),
    }[mode]
    pending = deque(roots)
    seen_groups, evidence = set(), {}
    scores = Counter()
    counts = dict(calls=len(roots), edges=0, visits=0,
                  comparisons=0, duplicates=0, echoes=0)
    # Budget counts dequeued routing/evaluation events, not wall time.
    while pending and counts['visits'] < budget:
        target = pending.popleft()
        counts['visits'] += 1
        if target in groups:
            if target in seen_groups:
                counts['duplicates'] += 1
                continue
            seen_groups.add(target)
            children = groups[target]
            counts['edges'] += len(children)
            pending.extend(children)
        elif target in NODES:
            if target in evidence:
                counts['duplicates'] += 1
                continue
            # Local comparison, represented by a deterministic fixture.
            owner, value = NODES[target]
            counts['comparisons'] += 1
            evidence[target] = (owner, value)
            scores[owner] += value
            counts['echoes'] += 1
        else:
            raise ValueError('unknown target: ' + target)
    # Scope is known to the test harness, not necessarily the caller.
    complete = not pending and set(evidence) == set(NODES)
    return dict(evidence=evidence, scores=dict(scores),
                ranking=sorted(scores.items(), key=lambda x: (-x[1], x[0])),
                complete=complete, pending=len(pending), **counts)


if __name__ == '__main__':
    modes = ('INDIVIDUAL', 'PARALLEL_INDIVIDUAL',
             'GROUP', 'HIERARCHICAL_GROUP')
    results = [run(m) for m in modes]
    expected = [('Fox', 4), ('Wolf', 2), ('Cat', 1), ('Dog', 0)]
    for r in results:
        assert r['complete'] and r['ranking'] == expected
        assert r['evidence'] == results[0]['evidence']
        assert r['comparisons'] == r['echoes'] == 6
    assert [r['calls'] for r in results] == [6, 6, 1, 1]
    assert [r['edges'] for r in results] == [0, 0, 6, 9]
    assert [r['visits'] for r in results] == [6, 6, 7, 10]
    assert results[3]['duplicates'] == 1
    partial = run('HIERARCHICAL_GROUP', budget=4)
    assert not partial['complete'] and partial['pending'] > 0
    assert partial['visits'] == 4 and partial['comparisons'] == 1
    assert not run('GROUP', budget=0)['complete']
    cyclic = dict(GROUPS, B=GROUPS['B'] + ('R',))
    cycle_result = run('HIERARCHICAL_GROUP', groups=cyclic)
    assert cycle_result['complete'] and cycle_result['ranking'] == expected
    assert cycle_result['duplicates'] == 2
    for m, r in zip(modes, results):
        print(m, {k: r[k] for k in ('calls', 'edges', 'visits',
                                    'comparisons', 'duplicates', 'echoes')})
    print('All fixture assertions passed.')
```

## 7. Interpret the counters

| Plan | Caller calls | Membership edges | Dequeued events | Comparisons | Duplicate visits | Echo records |
|---|---:|---:|---:|---:|---:|---:|
| Individual | 6 | 0 | 6 | 6 | 0 | 6 |
| Parallel individual | 6 | 0 | 6 | 6 | 0 | 6 |
| Flat group | 1 | 6 | 7 | 6 | 0 | 6 |
| Hierarchical group | 1 | 9 | 10 | 6 | 1 | 6 |

Shared addressing compresses six caller-level calls into one. It does not eliminate the six local comparisons. In this fixture the hierarchical plan actually increases routing work. This is a useful negative result for the simplistic claim that fewer calls necessarily mean less computation.

The budget limits dequeued events only. Enqueuing a large membership list can still consume substantial memory and time; a production implementation must bound fan-out, queue memory and edge traversal separately. The fixture has no transport failures, conflicting duplicates or concurrent updates.

## 8. Work versus critical path

Let N be the number of distinct responding nodes, E the number of traversed membership edges, and D the maximum depth of a group hierarchy. Under constant-cost local comparisons, the flat individual plan performs O(N) comparisons. Group propagation adds O(E) routing work, plus group-entry processing. A balanced hierarchy may have logarithmic depth but still linear total work for full activation.

For an idealized unlimited-worker model with unit comparison cost, six sequential comparisons take six units while six independent comparisons can overlap in one unit. A group hierarchy adds propagation dependencies. These are illustrative dependency bounds, not timings. Real scheduling, fan-out limits, synchronization, memory access, network traffic and contention can reverse the apparent advantage.

Measure separately: caller-side addressing, actual transmissions, local computation, critical path, peak queue size, memory, group construction and maintenance, and energy where measurable. Do not add overlapping counters as though they were independent units of physical work.

## 9. Echo organization is a separate experiment

Repeat each plan with individual delivery and with lossless group envelopes. An envelope containing six evidence records may reduce message headers, but it still carries six records. Count envelopes, records and serialized bytes separately. Overlapping envelopes must be deduplicated by evidence identity, not envelope identity.

An optional E1 summary can reduce payload further only under an explicit aggregation contract. For example, summing the two subgroup scores without accounting for shared node c would count its negative contribution twice. Such a summary is not equivalent to E0. Reject it, preserve sufficient provenance, or label it approximate with an appropriate error bound.

![Echo accumulation](../figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

## 10. Early recognition and incomplete coverage

If a budget expires after the first positive Fox echo, Fox may lead the observed candidates. This does not establish that Fox leads the unvisited candidates. An incomplete run must retain its unresolved scope. Missing echoes are unknown, not negative evidence.

An advanced implementation may stop early when a valid bound on all remaining contributions proves the required decision, or return an explicitly provisional result under a declared risk policy. Otherwise it should refine, widen, or wait. See [SPEC-003](../specs/SPEC-003-Variable-Granularity-Localization.md).

## 11. From fixed groups to growing groups

The fixed fixture isolates addressing from learning. A later experiment can allow knowledge nodes to propose shared entrances based on recurring co-activation. Groups may overlap, split, merge or disappear. A frequently co-called set may be worth a shared entrance; a large low-selectivity group may waste activation resources.

Use a chronological workload: learn groups on training queries, validate changes on a separate stream, and measure on held-out queries. Compare against a static group system and an adaptive conventional index with comparable tuning resources. Charge construction, maintenance, rollback and memory costs. Keep a versioned snapshot for each query.

This is a small entry point into Collective Discoverability Intelligence: knowledge can learn how to be found together. The group proposal is not evidence of a match, and a proposed structural change is not automatically authorized. See [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md).

## 12. Validation roadmap

| Test | Expected observation | Status |
|---|---|---|
| T01 Complete individual vs group | Identical evidence and ranking | Fixture assertion |
| T02 Parallel plan | Identical logical scope | Fixture assertion; no concurrency |
| T03 Overlapping membership | No duplicate contribution | Fixture assertion |
| T04 Cyclic references | Bounded termination | Fixture assertion |
| T05 Budget interruption | Incomplete result | Fixture assertion |
| T06 Zero budget | No complete recognition | Fixture assertion |
| T07 E0 envelope replay | Idempotent merge | Proposed |
| T08 Conflicting duplicate | Explicit conflict | Proposed |
| T09 Actual parallel execution | Same complete evidence under reordered delivery | Proposed |
| T10 Dynamic membership | Snapshot isolation | Proposed |
| T11 Large fan-out | Bounded queue and propagation | Proposed |
| T12 Learned grouping | Held-out net benefit or explicit rejection | Proposed |

These tests address parts of CE01–CE05 and CE09 of SPEC-002, not the complete conformance suite. In particular, the parallel plan does not test concurrent execution.

## 13. A fair benchmark beyond the toy model

Compare exhaustive evaluation, an optimized inverted index with posting-list merge, batched individual addressing, parallel individual addressing, flat shared entrances and hierarchical shared entrances. Use identical candidate scope, scoring and quality targets for exact runs; report recall and error for selective or approximate runs. Include the cost of target-list creation and group lookup. Allow each baseline reasonable batching, caching and parallelism.

Vary N, selectivity, overlap, hierarchy depth, update rate, query skew, worker count and network latency. Report repeated-run P50/P95/P99 latency, throughput, total work, bytes transferred, peak memory and amortized maintenance cost. For a hardware experiment, also report actual energy and memory traffic. Use fixed seeds and publish workload generators, configurations and raw results.

A useful outcome could be a boundary map: shared calling wins in some workloads, loses in others, and an adaptive method selects between them. A negative result is a valuable Relay contribution.

## 14. Explicit leftovers and Collective Learning invitation

The reference model does not implement physical in-place computing, asynchronous cancellation, semantic aggregation, learned alignment or adaptive group maintenance. It does not establish that biological brains use group addressing or that danger-trigger circuits are ancestral to generalized search. The latter is a separate hypothesis in [MES-006](../papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md).

A software engineer can implement actual concurrent dispatch. A database researcher can compare shared entrances against optimized posting lists. A hardware researcher can investigate shared trigger circuitry and local accumulation. A neuroscientist can examine whether relevant biological activation patterns provide functional analogues. Each contribution can stand independently; none requires accepting the entire SI framework.

The next lab, [EX-004](EX-004-A-Method-That-Learns-to-Be-Found.md), asks how a method knowledge body can improve its own discoverability.

**Let the caller learn how to call. Let the mountains learn how to respond together. Measure the cost of both.**
