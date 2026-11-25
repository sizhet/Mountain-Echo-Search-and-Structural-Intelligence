# EX-005 — Discovering and Evolving a New Organizational Plane

**Project:** MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0 (proposed)  
**Status:** Executable synthetic lifecycle fixture; autonomous discovery and full K2 conformance pending  
**License:** Apache-2.0, inherited from MES-SI

## 1. From organizing knowledge to learning its organization

EX-001 demonstrated transformation, EX-002 alternative access structures, EX-003 alternative evidence, and EX-004 method discoverability. This example makes the choice of organizational plane itself a computational problem. A useful plane is not necessarily useful forever. Its value depends on the workload, update frequency, resource constraints and available alternatives.

The research question is whether an observed organizational residual can initiate a bounded search over candidate organizations, with independently validated results determining creation, replacement or retirement. This is a restricted MET–CDE loop, not a claim of autonomous invention. The candidate library and cost policy are deliberately supplied by the experiment designer.

## 2. Research contract

This example emphasizes MPOI-SD-005 and SD-009 and hypotheses H-008 and H-009 in the [core paper](../RP-001-Beyond-Mountain-Echo-Search.md). It also exercises native preservation and algorithmic decoupling.

| Specification | Responsibility |
|---|---|
| [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md) | Native references, snapshots, plane descriptors and execution outputs |
| [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md) | Read-only projections, membership, invalidation and authority |
| [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md) | Cost evidence, comparable residuals, lineage and bounded relay |
| [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md) | DiscoveryOpportunity, PlaneProposal, trial, validation, publication and review |

![Learning and evolving organizational planes](../figures/Fig-004-Learning-and-Evolving-Organizational-Planes.png)

*Planned Figure 4. A residual initiates discovery; validation, not proposal generation, authorizes a new organization.*

## 3. Native scheduling objects and the task contract

Consider 64 pending jobs with immutable identifiers, resource classes A–D and priorities. A query requests the highest-priority eligible job in one class. Ties are resolved by smallest identifier. An empty class returns None. The experiment performs read-only dispatch recommendations, not actual dispatch or resource reservation. Native updates replace a job record in a new logical snapshot.

The native scan is the reference algorithm. Two alternative organizations are considered:

- GROUP: a class-to-members projection, with native priority comparison within the selected class.
- TOP: a class-to-best-job materialized projection, maintained by rebuilding after a native update.

Both are familiar indexing techniques. Their use here is not claimed as novel. The research object is the governed choice and lifecycle of the organization. GROUP and TOP preserve the same native task semantics; neither is allowed to change job priority or eligibility. TOP is a deliberately simple rebuild implementation, not an optimized dynamic priority queue.

## 4. Residual localization and candidate discovery

For repeated class queries, a scan examines 64 records even when only 16 are relevant. The measurable residual is excess record inspection relative to a candidate organization that preserves the same answer. Before proposing a new plane, competing explanations should be considered: wrong eligibility semantics, stale data, inefficient comparator, repeated identical requests suitable for caching, or an unsuitable access structure.

In this fixture, exact scan answers establish a quality oracle and the repeated class predicate supplies the localization clue. A finite rule proposes GROUP and TOP. KEEP_SCAN is always available. The generator does not receive held-out query results. A separate evaluator compares all candidates with the oracle. A candidate with incorrect answers is rejected even if cheaper.

The discovery record should retain the task scope, source snapshot, observed scan cost, competing explanations, candidate generator revision and finite budget. Failed proposals are method-learning evidence, not discarded history.

## 5. Cost model and trial protocol

Use abstract work units (WU), not elapsed time. A record inspection or membership visit costs one WU; one direct lookup costs one WU. Initial construction of either projection costs 64 WU. GROUP maintenance is modeled as two membership operations per changed record (remove and insert); TOP rebuild costs 64 WU per update. A publication or retirement costs four WU. A finite, predeclared probe allowance of 2,000 WU is charged to each structural decision, including comparison with the scan, candidate construction, test updates and governance overhead. The code checks a conservative bound on these modeled probe operations. Native updates common to all policies are excluded. Memory, actual Python overhead and distributed communication are not measured.

The acceptance horizon is 100 queries. Workload A contains no updates, B contains ten updates, C contains 100 updates, and D contains 2,000 updates with no queries. Query class and update identity are deterministic but different from the small probe. The phase forecasts are supplied as scenario inputs; the evaluator does not inspect future answers. Realized costs are subsequently measured on the phase traces. Forecast accuracy in this constructed case is not evidence of real workload prediction.

For each candidate, compare future query and maintenance costs, incremental build costs and publication/retirement costs against keeping the current organization. Sunk costs are not charged again. A common probe cost is included in the decision to change; when no change is selected, the already incurred probe cost is still recorded in the lifecycle ledger. The baseline is both the current feasible policy and the native scan. The decision requires strictly positive net savings over keeping the current policy, after the probe allowance. This conservative threshold is a fixture policy, not a universal optimum.

## 6. Executable fixture

Python 3, standard library only. The code uses immutable job tuples and deterministic tie breaking. It verifies query equivalence, bounded candidate trials, versioned publication, native preservation and retirement fallback. It is a miniature synchronous model, not an implementation of the full specification interfaces.

```python
from dataclasses import dataclass, replace

N = 64
CLASSES = 'ABCD'
POLICIES = ('SCAN', 'GROUP', 'TOP')
PROBE = 2000
SWITCH = 4

@dataclass(frozen=True)
class Job:
    id: int
    cls: str
    priority: int

initial = tuple(Job(i, CLASSES[i % 4], (17*i) % 101)
                for i in range(N))

def best(jobs):
    return min(jobs, key=lambda j: (-j.priority, j.id),
               default=None)

def build(policy, jobs):
    if policy == 'SCAN':
        return None
    groups = {c: tuple(j for j in jobs if j.cls == c)
              for c in CLASSES}
    if policy == 'GROUP':
        return groups
    return {c: best(groups[c]) for c in CLASSES}

def query(policy, jobs, projection, cls):
    if policy == 'SCAN':
        return best(j for j in jobs if j.cls == cls), len(jobs)
    if policy == 'GROUP':
        return best(projection[cls]), len(projection[cls])
    return projection[cls], 1

def update(policy, jobs, projection, idx):
    old = jobs[idx]
    new = replace(old, priority=(old.priority + 19) % 101)
    changed = jobs[:idx] + (new,) + jobs[idx+1:]
    if policy == 'GROUP':
        projection = dict(projection)
        projection[old.cls] = tuple(
            new if j.id == idx else j for j in projection[old.cls])
        cost = 2  # modeled logical membership operations
    elif policy == 'TOP':
        projection = build(policy, changed)
        cost = N
    else:
        cost = 0
    return changed, projection, cost

def trial(policy, jobs):
    original = jobs
    p = build(policy, jobs)
    work = N if policy != 'SCAN' else 0
    for i, c in enumerate(CLASSES):
        actual, w = query(policy, jobs, p, c)
        expected, oracle_w = query('SCAN', jobs, None, c)
        assert actual == expected
        work += w + oracle_w
        jobs, p, w = update(policy, jobs, p, i)
        work += w
    assert tuple(j.id for j in original) == tuple(j.id for j in jobs)
    return work

# One shared oracle evaluation per candidate is conservatively charged.
# Trial work includes all three candidates, plus a governance reserve.
assert sum(trial(p, initial) for p in POLICIES) + 20 <= PROBE

def projected(policy, current, q, u):
    per_query = {'SCAN': 64, 'GROUP': 16, 'TOP': 1}[policy]
    per_update = {'SCAN': 0, 'GROUP': 2, 'TOP': 64}[policy]
    transition = 0 if policy == current else SWITCH + (
        N if policy != 'SCAN' else 0)
    return q*per_query + u*per_update + transition

def choose(current, jobs, q, u):
    assert sum(trial(p, jobs) for p in POLICIES) + 20 <= PROBE
    costs = {p: projected(p, current, q, u) for p in POLICIES}
    candidate = min(POLICIES, key=lambda p: costs[p])
    if costs[current] - costs[candidate] <= PROBE:
        return current, costs
    return candidate, costs

def execute(policy, jobs, projection, q, u, phase):
    work = 0
    if q == 0:
        for i in range(u):
            jobs, projection, w = update(policy, jobs, projection,
                                         i % N)
            work += w
        return jobs, projection, work
    for i in range(q):
        if (i+1)*u//q > i*u//q:
            jobs, projection, w = update(
                policy, jobs, projection, (11*i+phase) % N)
            work += w
        c = CLASSES[(3*i+phase) % 4]
        actual, w = query(policy, jobs, projection, c)
        expected, _ = query('SCAN', jobs, None, c)
        assert actual == expected
        work += w
    return jobs, projection, work

jobs, current, projection, revision = initial, 'SCAN', None, 0
ledger = []
for phase, (q, u) in enumerate(((100, 0), (100, 10),
                                  (100, 100), (0, 2000)), 1):
    before = jobs
    selected, costs = choose(current, jobs, q, u)
    assert jobs == before
    transition = 0
    if selected != current:
        expected_revision = revision
        candidate_projection = build(selected, jobs)
        assert revision == expected_revision  # synchronous CAS model
        transition = SWITCH + (N if selected != 'SCAN' else 0)
        current, projection = selected, candidate_projection
        revision += 1
    jobs, projection, work = execute(current, jobs, projection,
                                     q, u, phase)
    assert work + transition == costs[current]
    ledger.append((phase, current, work, transition, PROBE, revision))

print('phase, policy, operation, transition, probe, revision')
for row in ledger:
    print(*row, sep=', ')
print('total', sum(r[2]+r[3]+r[4] for r in ledger))
assert initial == tuple(Job(i, CLASSES[i % 4], (17*i) % 101)
                        for i in range(N))
assert [r[1] for r in ledger] == ['TOP', 'TOP', 'GROUP', 'SCAN']
assert revision == 3
# Verify retirement fallback against a fresh group projection.
assert all(query('SCAN', jobs, None, c)[0] ==
           query('GROUP', jobs, build('GROUP', jobs), c)[0] for c in CLASSES)
```
