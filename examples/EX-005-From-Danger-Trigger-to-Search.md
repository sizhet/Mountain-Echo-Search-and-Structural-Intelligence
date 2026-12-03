# EX-005 --- From Danger Trigger to Search

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)\
**Authors:** Sizhe Tan & GPT-Obot\
**Version:** v0.1.0\
**Status:** Executed synthetic teaching model; structural transfer advantage and biological hypothesis unvalidated.

## 1. Can a trigger become part of a search engine?

Imagine an animal hearing a rustle. It may prepare to move before identifying the source. A shadow may activate the same preparation. Later, accumulated experience may allow the rustle to activate several remembered situations: wind, another animal, or a possible predator. More observations may distinguish these candidates.

The interesting change is not that a protective response becomes a recognition algorithm unchanged. It is that a useful activation structure may acquire another purpose. A shared trigger can become an entrance to information as well as action.

This lab demonstrates that possibility in a small digital agent. All events and actions are synthetic symbols. No biological mechanism or evolutionary history is asserted.

![From danger triggering to search](../figures/Fig-008-From-Danger-Triggering-to-Search.png)

*Figure 8. A proposed functional relationship between convergent triggering and divergent associative activation. This is a conceptual diagram, not a reconstruction of biological ancestry.*
*Hypothesized Functional Evolution — Not Established Biological History.*

## 2. Brain-inspired constraints as a method generator

From the DBM perspective, temporarily set aside the convenience of scanning every memory or moving all stored information to a central processor. Ask instead whether a cue could activate only relevant local structures, whether several cues could share an entrance, and whether preparation could begin before recognition is complete.

These questions motivate four design constraints: bounded activation, local comparison, incomplete evidence and incremental growth. They are exploratory constraints, not universal laws of brain function. A Python dictionary and local object ownership simulate the logical arrangement; neither constitutes physical in-memory computation. The central dispatcher remains visible so that its costs are not hidden.

## 3. Functional growth, not an evolutionary timeline

  -------------------------------------------------------------------------------------------------------------------------------------
  Stage from MES-006           Teaching implementation                             Boundary
  ---------------------------- --------------------------------------------------- ----------------------------------------------------
  E0 Direct trigger            Rustle activates preparation                        Simulated flag only

  E1 Shared trigger            Shadow shares the same action target                Shared logical destination, not physical multicast

  E2 Contextual trigger        Exposed versus sheltered state gates preparation    Simplified subject state

  E3 Associative activation    Rustle also activates event memories                Manually inserted associations

  E4 Generalized MES           Same kernel retrieves event and method candidates   Exact symbolic matching

  E5 Growing discoverability   Candidate routing alias and rollback                Manual proposal; no autonomous learning
  -------------------------------------------------------------------------------------------------------------------------------------

The stages are functional capabilities. They may coexist and need not arise in this order. In the code E0 and E1 are initialized together; E2 is a gate in the dispatcher. E5 is only a demonstration of a reversible structural edit, not a successful learning result.

## 4. Two directions of activation

``` text
rustle ──┐
         ├──> prepare (subject-state gate)
shadow ──┘

rustle ──┬──> predator memory
         └──> wind memory
leaves ─────> wind memory
```

Convergent triggering allows different cues to reuse a response. Divergent activation allows a cue to reach several knowledge bodies. Neither routing nor preparation proves an identity. A rustle can trigger preparation and still leave predator and wind tied. A second cue can resolve the toy ambiguity.

The original trigger remains useful after search is introduced. The kernel does not need to know whether its destination is an action, an event IR or a method IR. The receiver interprets the activation. This is a small functional analogue of Function Tunnel reuse, not evidence of a biological tunnel.

## 5. Synthetic IRs and decision rules

  Candidate        Stored cues
  ---------------- -----------------
  event:predator   rustle, shadow
  event:wind       rustle, leaves
  event:bird       chirp, shadow
  method:queue     jobs, queue
  method:route     stops, distance

Each cue is a simplified Perspective-value token. A local exact match contributes one unit of positive evidence; repeated observations of the same token are deduplicated. No echo means unknown rather than negative evidence. A preparation flag is separate from evidence. Scores are not probabilities. A unique highest score is only a provisional ranking within this toy library; a tie or interrupted search must not be treated as a confirmed identity. Real method applicability requires separate validation.

The state gate is a minimal illustration of Bi-Source CCC: external cues and internal state jointly affect preparation. It does not implement a complete CCC system. A sheltered agent can still retrieve memories. No actual action is executed.

## 6. Runnable reference experiment

Save the following as `ex005.py` and run `python ex005.py` with Python 3. No external dependencies are required. The kernel is retained while new destinations and associations are added. The explicit action branch is a teaching adapter; a later implementation could use registered receiver interfaces.

``` python
from collections import defaultdict

class Kernel:
    def __init__(self):
        self.links = defaultdict(set)
    def connect(self, cue, target):
        self.links[cue].add(target)
    def call(self, cue):
        return tuple(sorted(self.links.get(cue, ())))

class Agent:
    def __init__(self):
        self.kernel = Kernel()
        self.memory = {}
        self.descriptors = {}
        self.kernel.connect('rustle', 'action:prepare')
        self.kernel.connect('shadow', 'action:prepare')
    def add(self, name, cues):
        assert name not in self.memory
        self.memory[name] = frozenset(cues)
        self.descriptors[name] = set(cues)
        for cue in cues:
            self.kernel.connect(cue, name)
    def search(self, cues, state='exposed', budget=100):
        scores = defaultdict(int)
        prepared = False
        visits = 0
        for cue in dict.fromkeys(cues):
            for target in self.kernel.call(cue):
                if visits >= budget:
                    return prepared, dict(scores), 'partial', visits
                visits += 1
                if target == 'action:prepare':
                    prepared |= state == 'exposed'
                elif cue in self.memory[target]:
                    scores[target] += 1
        return prepared, dict(scores), 'complete', visits
    def propose_alias(self, name, cue):
        # A routing change only; does not alter matching evidence.
        self.descriptors[name].add(cue)
        self.kernel.connect(cue, name)
    def rollback_alias(self, name, cue):
        assert cue not in self.memory[name]
        self.descriptors[name].remove(cue)
        self.kernel.links[cue].remove(name)

def exhaustive(agent, cues):
    q = set(cues)
    return {k: len(q & v) for k,v in agent.memory.items() if q & v}

a = Agent()
assert a.search(['rustle'])[:3] == (True, {}, 'complete')
assert a.search(['shadow'])[:3] == (True, {}, 'complete')
assert a.search(['rustle'], 'sheltered')[0] is False
for name, cues in [('event:predator', ['rustle','shadow']),
                   ('event:wind', ['rustle','leaves']),
                   ('event:bird', ['chirp','shadow']),
                   ('method:queue', ['jobs','queue']),
                   ('method:route', ['stops','distance'])]:
    a.add(name, cues)
queries = [['rustle'], ['rustle','leaves'], ['shadow','chirp'],
           ['jobs','queue'], ['stops','distance'], ['unknown']]
for q in queries:
    p,s,status,n = a.search(q)
    assert s == exhaustive(a,q) and status == 'complete'
    print(q, p, sorted(s.items()), n)
assert a.search(['rustle'])[1] == {'event:predator':1,'event:wind':1}
assert a.search(['rustle','rustle']) == a.search(['rustle'])
assert a.search(['rustle'], budget=1)[2:] == ('partial',1)
assert a.search(['jobs','queue'])[0] is False
before = a.search(['noise'])
a.propose_alias('event:wind','noise')
after = a.search(['noise'])
assert before[1] == after[1] == {} and after[3] == before[3]+1
a.rollback_alias('event:wind','noise')
assert a.search(['noise']) == before
print('All assertions passed.')
```

## 7. Observed results

The code above was executed during preparation of this document. All embedded assertions passed.

  Query             Preparation (exposed)   Positive scores        Target visits
  ----------------- ----------------------- -------------------- ---------------
  rustle            Yes                     predator 1, wind 1                 3
  rustle, leaves    Yes                     predator 1, wind 2                 4
  shadow, chirp     Yes                     bird 2, predator 1                 4
  jobs, queue       No                      queue 2                            2
  stops, distance   No                      route 2                            2
  unknown           No                      none                               0

All six complete searches agree with the exhaustive reference on positive scores. This is a semantic check, not a speed benchmark. The visit counter includes action destinations and repeated visits across distinct cues. It excludes dictionary lookup, sorting, construction, memory traffic and final decision costs. The budget bounds destination visits, not elapsed time or total work.

The alias experiment is deliberately a negative result: adding `noise` as a routing alias for wind increases visits from zero to one without producing evidence. The original memory does not support that cue. Rollback restores the previous behavior. This illustrates why a discovery signal is not an Echo and why structural growth needs validation. A future learner could propose an actual new observation model, but would need independent evidence before changing match semantics.

## 8. What has and has not transferred?

The same Kernel instance and its original action links survive the addition of event and method retrieval. The same call interface serves all three purposes. This is a constructive example of software-level reuse. It is not evidence that a survival-trained structure is more efficient than a fresh search index: the new links were manually supplied and no learning process was measured. In fact, the kernel is a simple inverted mapping, and an equivalent conventional implementation is entirely possible.

The useful research question is whether prior structure, under comparable experience and resource constraints, can reduce the cost of acquiring new functions. Reuse of source code alone does not answer that question.

## 9. Next experiment: isolate the value of structural transfer

Follow the candidate systems in [MES-006](../papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md):

  ----------------------------------------------------------------------------------------------------------
  System                              Design
  ----------------------------------- ----------------------------------------------------------------------
  B0                                  Exhaustive matching with identical representation and scoring

  B1                                  Optimized inverted index with equivalent stopping policy

  B2                                  Fresh MES initialized for the new task

  B3                                  MES retaining previously learned trigger topology

  B4                                  Same prior experience and training budget, without retained topology
  ----------------------------------------------------------------------------------------------------------

Generate synthetic streams with reproducible seeds, latent event identities, ambiguous cues, missing observations, noise and changing cue distributions. Separate survival-task training, transfer-task adaptation and held-out evaluation. Reveal labels only through explicit training feedback. Keep raw prior experience equally available to B3 and B4, and charge topology construction and maintenance costs. Match quality targets and total resource budgets; report both transfer-stage and lifetime costs. Compare B3 with B2 and B4 to distinguish topology reuse from experience reuse. Compare B3 with B1 to determine whether a specialized MES organization offers any additional engineering benefit.

Measure preparation false alarms and misses, time to preparation, retrieval recall and precision, abstention rate, work to reach a fixed quality threshold, memory, communication and update costs. Record P50/P95/P99 latency only in actual timed implementations. Ablate contextual gating, shared entrances, local accumulation and adaptive routing separately. Test negative transfer when the new task has unrelated or conflicting cue structure. A null result or increased cost is a useful Relay contribution.

## 10. Validation checklist

  -------------------------------------------------------------------------------------------------------------------------------
  ID                      Test                                                                            Status
  ----------------------- ------------------------------------------------------------------------------- -----------------------
  DT01                    Two cues share preparation                                                      Passed in toy code

  DT02                    Subject state gates preparation                                                 Passed

  DT03                    Original trigger survives memory insertion                                      Passed

  DT04                    Ambiguous cue preserves both candidates                                         Passed

  DT05                    Additional cue refines ranking                                                  Passed

  DT06                    Method retrieval uses same kernel without preparation                           Passed

  DT07                    Complete positive scores equal exhaustive reference                             Passed on six queries

  DT08                    Duplicate cue does not inflate evidence                                         Passed

  DT09                    Budget interruption reports partial status                                      Passed

  DT10                    Unsupported routing alias adds cost, not evidence; rollback restores behavior   Passed

  DT11                    Retained learned topology improves transfer under matched budgets               Proposed

  DT12                    Negative transfer, noisy cues and distribution shift                            Proposed
  -------------------------------------------------------------------------------------------------------------------------------

These checks do not establish full SPEC conformance. Query snapshots, explicit provenance, negative and conflicting evidence, asynchronous cancellation, group propagation, calibrated stopping, and transactional growth are not implemented here.

## 11. Biological questions and competing explanations

Four explanations remain open: danger triggering generalized into associative search; both capabilities share an earlier ancestor; they evolved separately and were later integrated; or their resemblance is only functional. Other pressures such as foraging, navigation and social interaction deserve equal consideration. Comparative behavioral, neural and evolutionary evidence is needed to discriminate these accounts. A successful software experiment cannot establish biological ancestry, and a failed software experiment cannot rule it out.

## 12. Collective Learning invitation

A programmer can replace the dictionary with an event-driven graph and measure propagation. A method-learning researcher can learn discovery descriptors and compare against fixed routing. A hardware researcher can explore physical shared triggering and local accumulation. A neuroscientist can independently examine whether the proposed functional distinctions correspond to observable mechanisms. No participant needs to accept the entire SI framework to contribute a falsifiable result.

The next useful Delta may be very small: a better gate, a failed transfer case, a fair baseline, or a demonstration that an existing mechanism already provides the same capability.

**Let a trigger activate what matters now. Let experience expand what it can discover next. Validate the value of the transfer.**

## Related documents

-   [MES-006 --- From Danger Triggering to Generalized Search](../papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md)
-   [MES-005 --- Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
-   [SPEC-001 --- Minimal Mountain-Echo Kernel](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md)
-   [SPEC-002 --- Calling-Echo and Grouping Interfaces](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md)
-   [SPEC-004 --- In-Place Growth and Discoverability](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md)
-   [EX-004 --- A Method That Learns to Be Found](EX-004-A-Method-That-Learns-to-Be-Found.md)
-   [EXT-001 --- Shared Triggering and Function Tunnel Relay](../extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md) 
-   [Validation Roadmap](../research/VALIDATION-ROADMAP.md) 
