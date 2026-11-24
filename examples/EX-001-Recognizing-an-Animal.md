# EX-001 — Recognizing an Animal

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed reference lab; hand-calculated fixture; teaching snippet smoke-tested; full kernel conformance pending

## 1. A familiar experience

Imagine seeing an animal for a moment. You notice pointed ears, a bushy tail and a slender body. A fox comes to mind. You do not consciously inspect every animal you have ever encountered.

How might a computational system organize accumulated knowledge so that relevant memories can respond to a few observations? This example explores one possible answer: Mountain-Echo Search (MES).

The example is deliberately small. Its purpose is to make the computational skeleton visible, not to establish a new record in animal recognition or explain the biological brain.

![The Mountain-Echo metaphor](../figures/Fig-001-The-Mountain-Echo-Metaphor.png)

## 2. What this lab demonstrates

- A vertical information representation (IR) preserves the context of each known animal.
- Horizontal links connect comparable perspectives across different IRs.
- A query calls relevant perspectives; local knowledge nodes compare their values with the observations and return echoes.
- Evidence accumulates at the logical owner of each candidate.
- Recognition can remain ambiguous or incomplete; silence is not opposition.
- A new animal can be inserted without rebuilding every existing IR.

The lab uses the K0 reference profile of [SPEC-001](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md). No neural network, MET, CDE or advanced localization plugin is required. The animal features and comparator scores are fictional teaching fixtures, not zoological measurements.

## 3. Build a tiny landscape of knowledge

Assume a sensory front end has already converted an observation into three comparable perspectives. Real perception, feature extraction and perspective discovery are outside this lab.

| IR ID | Ear shape | Tail shape | Body shape |
|---|---|---|---|
| fox | pointed | bushy | slender |
| cat | pointed | narrow | compact |
| dog | semi-pointed | curved | sturdy |

These are simplified prototype records, not definitions of species. Actual animals vary substantially. Each IR can contain provenance, relationships and other observations, but K0 uses one comparable node per perspective per candidate.

```text
Fox IR             Cat IR             Dog IR
  ear: pointed       ear: pointed       ear: semi-pointed
  tail: bushy        tail: narrow        tail: curved
  body: slender      body: compact       body: sturdy
```

Now add horizontal associations:

```text
Ear entrance  --> fox.ear  <--> cat.ear  <--> dog.ear
Tail entrance --> fox.tail <--> cat.tail <--> dog.tail
Body entrance --> fox.body <--> cat.body <--> dog.body
```

The arrows illustrate logical membership, not a required physical chain. A dictionary of member lists is enough for K0. A shared perspective means that values are comparable, not that they are equal.

![Vertical IRs and horizontal links](../figures/Fig-002-Vertical-IRs-and-Horizontal-Links.png)

### Brain-inspired design exercise

Suppose we cannot cheaply move all stored knowledge to a central processor. Can we send a small observation to the relevant local structures and let them compute their own evidence? This constraint motivates the echo interface. A conventional computer can emulate this logical organization even when its memory and processor are physically separate. It does not follow that brains use these exact records or links.

## 4. Make the call

The query contains three observations, each with weight and reliability equal to 1:

| Observation ID | Perspective | Value |
|---|---|---|
| o1 | ear | pointed |
| o2 | tail | bushy |
| o3 | body | slender |

The caller first addresses the ear entrance. Every member in the declared K0 scope evaluates its local value against `pointed`. The caller does not need to inspect each complete animal IR. In this reference profile, however, every member of the addressed perspective is visited; there is no claim of sparse value-based activation yet.

Use the following fixed comparator fixture, consistent with the worked example in SPEC-001:

| Perspective | Query value | Stored value | Evidence |
|---|---|---|---:|
| ear | pointed | pointed | 1.0 |
| ear | pointed | semi-pointed | 0.5 |
| tail | bushy | bushy | 1.0 |
| tail | bushy | narrow | 0.2 |
| tail | bushy | curved | 0.4 |
| body | slender | slender | 0.8 |
| body | slender | compact | 0.5 |
| body | slender | sturdy | 0.3 |

The 0.8 for an identical body label is an intentional fixture choice, representing a less discriminative comparator response. These numbers are not probabilities. In this toy comparator, any unspecified pair returns UNKNOWN rather than a fabricated score. An extended fixture may explicitly define negative or neutral evidence.

## 5. Listen to the echoes

An illustrative fox tail echo is:

```json
{
  "echo_id": "e-fox-o2",
  "query_id": "q1",
  "call_id": "c2",
  "candidate_id": "fox",
  "observation_id": "o2",
  "source_node_id": "fox.tail",
  "evidence": 1.0,
  "status": "EVALUATED",
  "provenance": {"node_revision": 1, "comparator_version": "fixture-v1"}
}
```

The echo is a local comparison result, not a declaration that the whole animal matches. Its logical owner is the fox IR. Evidence for the same observation must not be counted again simply because another path delivers the same echo.

## 6. Accumulate evidence in place

For candidate i, the score is the sum of evaluated evidence multiplied by observation weight and reliability. The accumulator belongs logically to `(query_id, candidate_id)`, and records evidence by observation ID.

| Stage | Fox | Cat | Dog | Interpretation |
|---|---:|---:|---:|---|
| Ear call | 1.0 | 1.0 | 0.5 | Fox and cat tie |
| Tail call | 2.0 | 1.2 | 0.9 | Fox leads provisionally |
| Body call | 2.8 | 1.7 | 1.2 | Complete fixture ranking |

After the ear call, each candidate has evaluated coverage 1/3. After the tail call, coverage is 2/3. After the body call, coverage is 3/3. Weighted coverage is identical here because all weights and reliabilities are one.

The fox is the top-ranked candidate in the declared fixture. This is not a calibrated probability or proof of the observed animal's identity.

![Echo accumulation and early recognition](../figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

### Could we stop earlier?

Not merely because fox leads after two calls. Under the general signed evidence range [-1, 1], fox could finish as low as 1.0 and cat as high as 2.2. Even a positive-only bound of [0, 1] would permit cat to reach 2.2 while fox remains at 2.0. The lead is not certified. K0 completes the configured calls. An optional early-stopping plugin must account for remaining evidence and unseen competitors, or disclose its heuristic error risk.

## 7. Minimal Python teaching implementation

The following Python 3 example uses only the standard library. It illustrates a subset of K0, with immutable-by-convention snapshots during each synchronous search. It is not a complete SPEC-001 implementation: concurrent insertion, transport, provenance conflict resolution and full input validation are left to the next engineering step.

```python
from collections import defaultdict

P = ('ear', 'tail', 'body')
knowledge = {
    'fox': dict(zip(P, ('pointed', 'bushy', 'slender'))),
    'cat': dict(zip(P, ('pointed', 'narrow', 'compact'))),
    'dog': dict(zip(P, ('semi-pointed', 'curved', 'sturdy'))),
}
fixture = {
    ('ear', 'pointed', 'pointed'): 1.0,
    ('ear', 'pointed', 'semi-pointed'): 0.5,
    ('tail', 'bushy', 'bushy'): 1.0,
    ('tail', 'bushy', 'narrow'): 0.2,
    ('tail', 'bushy', 'curved'): 0.4,
    ('body', 'slender', 'slender'): 0.8,
    ('body', 'slender', 'compact'): 0.5,
    ('body', 'slender', 'sturdy'): 0.3,
}
index = defaultdict(list)
for owner, ir in knowledge.items():
    for p in ir:
        index[p].append(owner)

query = [('o1', 'ear', 'pointed'),
         ('o2', 'tail', 'bushy'),
         ('o3', 'body', 'slender')]

def search(observations, budget=100):
    # Each invocation owns its state; no concurrent writes in this demo.
    acc = defaultdict(dict)
    visits = 0
    interrupted = False
    for oid, p, value in observations:
        for owner in index.get(p, []):
            if visits >= budget:
                interrupted = True
                break
            visits += 1
            score = fixture.get((p, value, knowledge[owner][p]))
            if score is not None:
                # Same observation and identical score are idempotent.
                if oid in acc[owner] and acc[owner][oid] != score:
                    raise ValueError('Conflicting evidence')
                acc[owner][oid] = score
        if interrupted:
            break
    ranking = sorted(((owner, round(sum(ev.values()), 8))
                      for owner, ev in acc.items()),
                     key=lambda item: (-item[1], item[0]))
    coverage = {owner: len(acc.get(owner, {})) / len(observations)
                if observations else None for owner in knowledge}
    residuals = [(owner, oid) for owner in knowledge
                 for oid, _, _ in observations
                 if oid not in acc.get(owner, {})]
    if not ranking:
        status = 'NO_EVIDENCE'
    elif interrupted:
        status = 'PARTIAL_RANKING'
    elif len(ranking) > 1 and ranking[0][1] == ranking[1][1]:
        status = 'AMBIGUOUS'
    else:
        status = 'COMPLETE_RANKING'
    return dict(ranking=ranking, coverage=coverage, visits=visits,
                status=status, residuals=residuals,
                stop_reason=('EMPTY_QUERY' if not observations else
                             'BUDGET' if interrupted else 'EXHAUSTED'))

full = search(query)
assert full['ranking'] == [('fox', 2.8), ('cat', 1.7), ('dog', 1.2)]
assert full['visits'] == 9
assert search(query[:1])['status'] == 'AMBIGUOUS'
assert search(query, budget=6)['status'] == 'PARTIAL_RANKING'
assert search([])['status'] == 'NO_EVIDENCE'
print(full)
```

Expected output: fox 2.8, cat 1.7, dog 1.2; nine visits; coverage 1.0 for each candidate; no residuals; COMPLETE_RANKING. The code rounds for stable display in this fixture only; production ranking should use a documented numerical tolerance. Missing comparisons and unvisited nodes share a residual list in this teaching subset; a conforming implementation must distinguish their reasons and preserve provenance.

## 8. Let the landscape grow

Add a fictional wolf prototype with pointed ears, a bushy tail and a sturdy body. No new comparator entries are required for this particular fixture.

```python
# Between queries only; production insertion must be atomic.
knowledge['wolf'] = dict(zip(P, ('pointed', 'bushy', 'sturdy')))
for p in P:
    index[p].append('wolf')
assert search(query)['ranking'] == [
    ('fox', 2.8), ('wolf', 2.3), ('cat', 1.7), ('dog', 1.2)]
assert search(query)['visits'] == 12
```

Three association memberships are appended. Existing IRs need not be reconstructed. The old completed result remains a historical result for its original snapshot. A production implementation must publish the new IR and its associations atomically, as specified in SPEC-001 and SPEC-004.

The new competitor also changes the decision landscape. The top-two margin falls from 1.1 to 0.5. A future system might learn to request another discriminative perspective, such as a relational body feature. That proposal needs new observations and validation; it must not invent evidence merely to restore the previous margin.

## 9. Experiments and expected outcomes

| ID | Intervention | Expected outcome |
|---|---|---|
| A01 | Full three-perspective query | Ranking 2.8, 1.7, 1.2; nine visits |
| A02 | Ear-only query | Fox and cat tied; AMBIGUOUS |
| A03 | Budget of six visits | Partial ranking; body observations unresolved |
| A04 | Replay identical fox tail echo at merge | Fox score unchanged; duplicate recorded |
| A05 | Replay incompatible fox tail echo | Conflict surfaced; no double counting |
| A06 | Unknown comparator pair | No numeric evidence; explicit unknown reason |
| A07 | Insert wolf between queries | New ranking 2.8, 2.3, 1.7, 1.2; twelve visits |
| A08 | Two independent queries | No cross-query accumulator contamination |
| A09 | Empty query | NO_EVIDENCE; EMPTY_QUERY |
| A10 | Insert during an active query | Original snapshot unchanged (full kernel test) |

A04–A06 and A10 require instrumentation or extensions beyond the minimal snippet to test the full specification. The table states expected behavior, not measured conformance results. The embedded Python snippets were smoke-tested together; their included assertions passed. This is not a full conformance run.

## 10. From a toy to a meaningful search benchmark

A tiny complete fixture cannot demonstrate a search speed advantage. Here K0 performs the same nine comparisons as exhaustive search. Its perspective map is closely related to an inverted index. That is a useful starting point, not a weakness to conceal.

Generate synthetic IR collections with a fixed random seed, for example 100, 1,000 and 10,000 candidates, varying the number of stored and queried perspectives, feature frequencies, missing observations and correlated features. Use the same data, comparators and ranking policy for each baseline:

| Baseline | Organization |
|---|---|
| B1 | Exhaustive candidate-by-candidate comparison |
| B2 | Differential or nearest-neighbor localization with declared approximation |
| B3 | Optimized inverted index and score merge |
| B4 | MES with candidate-associated accumulators |
| B5 (optional) | MES with value neighborhoods, group calls or learned granularity |

Separate exact-equivalence tests from approximate retrieval tests. For the latter, compare recall@k against exhaustive ranking and report quality at matched work or latency budgets. For all systems report total comparisons, node/edge visits, echo deliveries, duplicate processing, memory, insertion work and latency distributions. For distributed implementations additionally measure bytes moved and synchronization overhead. Include index construction and update costs, not only query time. Repeat trials with controlled seeds and report hardware, software and configuration.

A useful negative result would be that local accumulators cost more than an optimized central merge on a single CPU. That would identify a deployment boundary rather than invalidate the research question. Conversely, lower caller-side work alone is not proof of lower total work.

## 11. Optional next iterations

- **Value neighborhoods:** call a pointed-ear neighborhood instead of every ear node; preserve coverage and account for excluded competitors.
- **Shared triggering:** compare individual addressing with group entrances, measuring both routing and physical fan-out.
- **Variable granularity:** stop at a useful intermediate differential node or refine when residuals require it.
- **Structural verification:** add relations among body parts to distinguish objects with similar isolated features.
- **Growing discoverability:** let a validated residual propose a new association or trigger condition, with a budget and rollback path.

These are independent experimental deltas. Do not introduce all of them at once. See [SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md), [SPEC-003](../specs/SPEC-003-Variable-Granularity-Localization.md) and [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md).

## 12. Explicit leftovers and Collective Learning

This lab assumes that perspective identity, values and comparators already exist. It does not solve the bootstrap problem of learning them, raw visual perception, biological memory encoding, correlated evidence calibration or open-world recognition. A real animal may match none of the stored prototypes. A real system needs an explicit rejection or unknown-object policy beyond ranking.

The DBM-inspired exercise is valuable because it invites us to ask what could happen locally, what needs to travel, and what could grow with experience. It does not establish that a brain implements the illustrated mechanism. Engineering and biological validation remain separate research tasks.

A contributor can implement the full K0 contract, publish the fixture results, or change just one dimension of the experiment. Record the code revision, seed, data, baseline, expected and actual results, costs and remaining residuals. Both successful and unsuccessful experiments are useful Relay contributions.

**Let relevant knowledge respond. Let evidence accumulate where it belongs. Let new experience improve the next search.**

## Related documents

- [MES-001 — Why Can We Recognize So Quickly?](../papers/MES-001-Why-Can-We-Recognize-So-Quickly.md)
- [MES-002 — The Mountain-Echo Search Skeleton](../papers/MES-002-The-Mountain-Echo-Search-Skeleton.md)
- [MES-005 — Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
- [SPEC-001 — Minimal Mountain-Echo Kernel](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md)
- [Next lab: Recognizing a Song from a Fragment](EX-002-Recognizing-a-Song-from-a-Fragment.md)
