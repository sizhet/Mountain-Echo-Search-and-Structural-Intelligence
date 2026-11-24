# EX-002 — Recognizing a Song from a Fragment

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Proposed reference lab; synthetic fixture; Python teaching implementation smoke-tested; full conformance and performance validation pending

## 1. A familiar experience

A few notes of a familiar song can be enough to bring the entire song to mind. Sometimes recognition occurs before the next note arrives. Sometimes two songs seem equally plausible, and one more note resolves the ambiguity. Sometimes the tune is played in a different key, yet remains recognizable.

How can accumulated musical knowledge participate in its own discovery? Mountain-Echo Search (MES) offers a computational experiment: let observations call relevant musical structures, let those structures respond locally, and let evidence accumulate at the candidate song and alignment to which it belongs.

This is not a claim that the brain implements the algorithm below. Nor is it an audio fingerprinting benchmark. It is a small, reproducible bridge from everyday recognition to an engineering question.

![The Mountain-Echo metaphor](../figures/Fig-001-The-Mountain-Echo-Metaphor.png)

## 2. What changes from animal recognition?

[EX-001](EX-001-Recognizing-an-Animal.md) uses several perspectives of an object. A musical fragment adds a particularly useful constraint: evidence arrives over time, and the relationships among observations matter.

A note that matches somewhere in a song is not sufficient evidence that the whole fragment matches. The notes must be compatible with a common alignment. A song may also contain several occurrences of the same motif.

| Animal example | Musical example |
|---|---|
| Ear, tail, body | Pitch interval, rhythm, contour, motif |
| Candidate animal IR | Candidate song IR |
| Local feature match | Local interval or motif match |
| Candidate accumulator | Candidate-and-alignment accumulator |
| Additional perspective | Additional observation or sequence relation |

The minimal lab uses exact signed pitch intervals only. Rhythm, audio perception, approximate matching and learned alignment are explicitly deferred. All melodies are synthetic teaching sequences; no recording or existing song is required.

## 3. Build a tiny musical landscape

Assume a front end supplies monophonic pitches as MIDI note numbers, in temporal order. A signed interval is the difference between two consecutive pitches in semitones. For example, 60 to 62 produces +2, while 65 to 64 produces -1.

| Song ID | Synthetic pitches | Signed intervals |
|---|---|---|
| A | 60, 62, 65, 64, 67, 65 | +2, +3, -1, +3, -2 |
| B | 60, 62, 65, 67, 69, 70 | +2, +3, +2, +2, +1 |
| C | 60, 63, 65, 64, 66, 68 | +3, +2, -1, +2, +2 |

A vertical song IR may contain notes, interval nodes, temporal relationships, rhythm and larger motifs. The first implementation stores only the ordered interval sequence and its owner ID. Each occurrence has a distinct position even when the same interval repeats.

```text
Song A IR: A.0(+2) -> A.1(+3) -> A.2(-1) -> A.3(+3) -> A.4(-2)
Song B IR: B.0(+2) -> B.1(+3) -> B.2(+2) -> B.3(+2) -> B.4(+1)
Song C IR: C.0(+3) -> C.1(+2) -> C.2(-1) -> C.3(+2) -> C.4(+2)

Horizontal interval-value entrances:
  +2 -> A.0, B.0, B.2, B.3, C.1, C.3, C.4
  +3 -> A.1, A.3, B.1, C.0
  -1 -> A.2, C.2
```

The perspective is signed pitch interval; +2 and +3 are values within that perspective, not separate semantic perspectives. The entrances implement exact value localization. A posting list is sufficient for this reference profile; chains, groups and differential structures remain optional.

![Vertical IRs and horizontal links](../figures/Fig-002-Vertical-IRs-and-Horizontal-Links.png)

### Brain-inspired design exercise

Imagine that moving all remembered songs to a central comparison engine is expensive. Could a small incoming interval activate only relevant stored occurrences? Could the receiving structures accumulate their own alignment evidence? Could the next observation refine an existing competition instead of starting it again?

These questions, motivated by DBM and brain functions, expand the design space. The Python implementation below emulates logical ownership on a conventional computer; it does not establish physical in-memory computation or a biological mechanism.

## 4. Calling and echoing across time

Consider a fragment played in a higher key: 72, 74, 77, 76. Its intervals are +2, +3, -1. The query calls the corresponding interval-value entrances as observations become available.

An echo contains the query observation position `t`, song ID, stored interval position `j`, and a positive exact-match indication. Its proposed alignment start is `s = j - t`.

The accumulator key is `(query_id, song_id, s)`. In the teaching implementation a fresh dictionary per search supplies query isolation. Evidence for different starts must not be combined. Repeated delivery of the same observation to the same alignment must not increase its score.

For a query with m intervals, define the score of an alignment as the number of distinct query positions supported by matching echoes. An exact fragment match requires score = m and a valid contiguous window within the song. A score is not a probability.

| Observed pitches | Interval evidence | Complete matching songs | Decision |
|---|---|---|---|
| 72 | none | not evaluated | Insufficient |
| 72, 74 | +2 | A, B, C | Ambiguous |
| 72, 74, 77 | +2, +3 | A, B | Active Waiting |
| 72, 74, 77, 76 | +2, +3, -1 | A | Unique in current fixture |

For the three-interval query, C contains all three interval values, but not in the required order at a common start. Counting only song-level hits would produce a false match. A sequence relation is therefore a first-class part of recognition, not a cosmetic addition.

The same mechanism permits recognition from the middle of a song. The fragment 77, 76, 79 yields -1, +3 and matches A at interval position 2. The absolute pitch is irrelevant under this representation.

## 5. Recognition before the song finishes

![Echo accumulation and early recognition](../figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

A listener need not wait until the entire song has played. Likewise, an engineering system may identify a unique candidate from a partial observation, provided the decision is scoped to the current catalog and matching semantics.

There are two different kinds of incompleteness:

- The sensory stream is incomplete: more notes may arrive later.
- Search processing is incomplete: some relevant echoes have not yet been processed.

A unique result after exhaustive processing of the current prefix is not the same as a unique result after a budget interruption. The latter must remain incomplete unless a valid bound proves the decision. Silence is not negative evidence; a missing echo may mean an unprocessed call, an unavailable node or a value mismatch. Only completed exact routing permits exclusion under this lab's declared semantics.

Active Waiting is useful when several candidates remain compatible. A later note may supply the decisive residual. In a richer system, rhythm or a distinctive motif could be requested or prioritized instead. Early decisions should remain revisable if new observations contradict them.

The current implementation replays the prefix on each invocation for clarity. A streaming implementation can retain the alignment accumulators and append new evidence, while updating valid-window constraints and tracking query/catalog versions. It must produce the same result as replay under the same snapshot. No streaming speedup is claimed here.

## 6. Minimal executable Python example

Save the following as `song_lab.py` and run `python song_lab.py` with Python 3. No third-party packages are required. The dictionary of entrances is deliberately conventional: MES semantics do not require exotic hardware. The exact-match routing is equivalent to positional inverted-index retrieval for this fixture.

```python
from collections import defaultdict

SONGS = {'A': [60,62,65,64,67,65], 'B': [60,62,65,67,69,70], 'C': [60,63,65,64,66,68]}

def intervals(notes):
    return tuple(b-a for a,b in zip(notes,notes[1:]))

class Landscape:
    def __init__(self):
        self.songs = {}
        self.links = defaultdict(list)
    def insert(self, name, notes):
        if name in self.songs or len(notes)<2:
            raise ValueError('duplicate or short song')
        seq = intervals(notes)
        self.songs[name] = seq
        for j, value in enumerate(seq):
            self.links[value].append((name,j))
    def search(self, notes, budget=None):
        q = intervals(notes)
        if not q:
            return {'status':'insufficient','hits':{},'visits':0}
        scores = defaultdict(set)
        visits = 0
        for t, value in enumerate(q):
            for name,j in self.links.get(value, ()):
                if budget is not None and visits >= budget:
                    return {'status':'incomplete','hits':{},'visits':visits}
                visits += 1
                start = j-t
                if 0 <= start <= len(self.songs[name])-len(q):
                    scores[name,start].add(t)
        hits = defaultdict(list)
        for (name,start), evidence in scores.items():
            if len(evidence)==len(q):
                hits[name].append(start)
        hits = {name:sorted(starts) for name,starts in sorted(hits.items())}
        status = 'unique' if len(hits)==1 else 'ambiguous' if hits else 'no_match'
        return {'status':status,'hits':hits,'visits':visits}

if __name__ == '__main__':
    land=Landscape()
    for name,notes in SONGS.items(): land.insert(name,notes)
    assert land.search([72])['status']=='insufficient'
    assert land.search([72,74,77])['hits']=={'A':[0],'B':[0]}
    assert land.search([72,74,77,76])['hits']=={'A':[0]}
    assert land.search([77,76,79])['hits']=={'A':[2]}
    assert land.search([72,74,77,76],budget=1)['status']=='incomplete'
    assert land.search([72,84])['status']=='no_match'
    land.insert('D',[50,52,55,54,58,60])
    assert land.search([72,74,77,76])['hits']=={'A':[0],'D':[0]}
    assert land.search([72,74,77,76,79])['hits']=={'A':[0]}
    print('8 assertions passed')
```

Expected output (observed in the smoke test):

```text
8 assertions passed
```

The test checks insufficient observations, ambiguity, unique recognition, internal-fragment alignment, budget interruption, no match, insertion-induced ambiguity and subsequent disambiguation. The code uses synchronous calls and exact equality, and counts visited posting entries. It does not implement full Echo provenance, concurrent snapshot isolation, cancellation, signed evidence, or the complete K0 conformance suite. Its `unique` status means one song ID matches, not necessarily one occurrence or a correct real-world identity.

## 7. Let the landscape grow

Add song D with pitches 50, 52, 55, 54, 58, 60. Its intervals are +2, +3, -1, +4, +2. Only D's interval occurrences need to be appended to the corresponding entrance lists in this small implementation. Existing song sequences are unchanged.

The previously unique fragment +2, +3, -1 now matches both A and D. The next +3 observation distinguishes A from D in this fixture. A new memory can therefore change the interpretation of old evidence. Discoverability growth and decision confidence must be evaluated together.

A production system should version the catalog, invalidate stale cached uniqueness claims, and define how in-flight queries see changes. It may learn that the composite motif (+2,+3,-1,+3) is useful for discrimination, creating a new horizontal entrance if measured benefit justifies its maintenance cost. Such a proposal is a structural Delta, not evidence that the next query will contain that motif.

This connects the lab to [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md): knowledge, search structure and search method can grow together. The minimal insertion example does not itself implement autonomous growth or rollback.

## 8. Optional extensions: more musical perspectives

| Perspective or plugin | Opportunity | Important boundary |
|---|---|---|
| Relative pitch intervals | Transposition invariance | Not invariant to altered notes or octave errors |
| Rhythm ratios | Uniform tempo scaling | Requires reliable onset timing; not arbitrary expressive timing |
| Contour | Coarse rising/falling patterns | Many melodies share contours |
| Composite motifs | More selective calling | Increased index memory and update cost |
| Differential localization | Approximate interval neighborhoods | Candidate recall and pruning must be measured |
| MET alignment | Learn useful comparison and alignment methods | Validate on held-out songs and transformations |
| Group calling | Shared entrances for related motifs | Count physical fan-out and duplicate echoes |

For rhythm, one possible representation is the ratio of adjacent positive inter-onset durations. Multiplying all durations by a common factor preserves these ratios. Real performances require tolerance, treatment of missing or extra notes, and possibly dynamic time warping or edit-distance alignment. Those methods are baselines as well as potential plugins, not capabilities demonstrated by the exact fixture.

A coarse contour call may activate a broad group, followed by interval or rhythm refinement. Conversely, a highly discriminative motif may permit a direct call. The caller need not complete every local alignment before a global decision becomes possible, but any early decision needs a justified stopping rule. See [SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) and [SPEC-003](../specs/SPEC-003-Variable-Granularity-Localization.md).

## 9. Validation roadmap

Start with deterministic synthetic melodies and a fixed random seed for larger generated catalogs. Record the generator, catalog revision, query transformations, ground truth and resource budgets. Keep exact and approximate tasks separate. For real recordings, use appropriately licensed datasets and document the sensory front end separately.

| Test | Expected outcome or measurement | Status |
|---|---|---|
| M01 Single note | Insufficient interval evidence | Smoke-tested |
| M02 Shared prefix | Preserve ambiguity | Smoke-tested |
| M03 Transposed fragment | Same exact interval match | Smoke-tested |
| M04 Internal fragment | Correct nonzero start | Smoke-tested |
| M05 Interrupted search | No unsupported unique decision | Smoke-tested |
| M06 Out-of-catalog interval | No match after complete routing | Smoke-tested |
| M07 Incremental insertion | New competitor becomes discoverable | Smoke-tested |
| M08 Additional note | Resolve new ambiguity | Smoke-tested |
| M09 Repeated motif / duplicate delivery | Preserve distinct starts; deduplicate evidence | Proposed |
| M10 Streaming versus prefix replay | Identical results at each prefix | Proposed |
| M11 Tempo, noise, missing notes | Measure quality under declared approximate semantics | Proposed |
| M12 Grouping and learned granularity | Measure recall, cost and maintenance trade-offs | Proposed |

### Fair baselines

Compare exhaustive contiguous-window matching, a positional inverted index with optimized intersection, a suffix/trie or n-gram index for exact matching, and suitable approximate sequence retrieval for noisy queries. Compare MES with candidate-local accumulators and, separately, optional asynchronous/grouped variants. An optimized positional inverted index may implement essentially the same exact computation as this lab; equivalence is an informative result, not a failure.

Use the same representation, catalog, query set, output semantics and quality target. Report preprocessing and insertion costs, memory, posting visits, candidate-alignment states, communication bytes, total work and P50/P95/P99 latency. For streaming, report time or number of observations to a correct decision, premature decision rate, abstention and revision rate. Include common-interval adversarial cases where many songs respond. Do not confuse a single logical call with constant physical work.

If the MES organization yields no advantage on conventional hardware, report that result. A separate event-driven or near-memory experiment may test whether physical placement changes the cost trade-off. Biological relevance requires independent evidence.

## 10. Explicit leftovers and Collective Learning

The following are independent research opportunities rather than prerequisites for understanding the example:

- Can a sensory front end learn stable musical perspectives under noise and polyphony?
- Can a knowledge network learn which motifs should become shared triggers, without excessive memory growth?
- Can asynchronous local accumulators safely stop earlier than a centralized implementation at equal recognition quality?
- Can a method-learning plugin choose between contour, interval, rhythm and structural alignment based on residuals?
- Which biological observations support or contradict the functional analogy of selective activation and incremental recognition?

The lab does not establish that MES is a novel music retrieval algorithm, that it outperforms existing systems, or that the brain stores positional interval lists. Its contribution is an accessible, testable illustration of a growing knowledge landscape in which observations trigger relevant structures and evidence accumulates in the context of its owner.

A reader need not accept the entire SI framework to contribute. Implement one baseline, add one counterexample, measure one communication cost, or test one alternative alignment. A well-documented negative result is a useful Relay.

**Let the next note call the relevant memories. Let the memories respond in context. Let recognition grow as evidence arrives.**

## Related documents

- [MES-002 — The Mountain-Echo Search Skeleton](../papers/MES-002-The-Mountain-Echo-Search-Skeleton.md)
- [MES-003 — Calling, Echoing, Grouping, and Granularity](../papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md)
- [MES-005 — Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
- [SPEC-001 — Minimal Mountain-Echo Kernel](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md)
- [EX-003 — Individual versus Group Calling](EX-003-Individual-versus-Group-Calling.md) (planned)
- [Validation Roadmap](../research/VALIDATION-ROADMAP.md) (planned)
