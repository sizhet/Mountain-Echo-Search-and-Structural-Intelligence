# EX-004 --- A Method That Learns to Be Found

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)\
**Authors:** Sizhe Tan & GPT-Obot\
**Version:** v0.1.0\
**Status:** Executed synthetic teaching model; autonomous method learning and full conformance pending

## 1. What if a method could raise its hand?

Imagine a library of scheduling methods. A new task arrives: arrange several jobs in a queue. The conventional approach is to ask a search engine or a planner to find an appropriate method. Now imagine that each method has a small, locally maintained description of the situations in which it may help. When a relevant situation appears, the method can offer itself for consideration.

After experience, it can improve that description. A method that was previously overlooked may learn a new trigger. A method that repeatedly interrupts unsuitable tasks may learn when to remain silent.

This is the transition from a passive chess piece to a computational participant. It is not consciousness, nor does it require a method to execute itself without permission. It is a concrete change in the organization of discovery.

![When passive pieces come alive](../figures/Fig-006-When-Passive-Pieces-Come-Alive.png)

## 2. Brain-inspired thinking

From the DBM perspective, temporarily remove the assumption that a central algorithm knows the address and applicability of every method. Could accumulated experience maintain its own trigger associations? Could a local structure compare a new context against its own applicability boundary, without exporting its entire representation?

These questions suggest selective activation, shared triggering, local comparison and incremental structural growth. They are design constraints for exploration, not established descriptions of biological memory. The Python implementation below provides logical ownership of comparison, not physical in-memory computing. It deliberately uses a central loop to emulate dispatch; a later implementation could replace this loop with event subscriptions or shared trigger entrances.

## 3. Method IR and discoverability

A method IR may contain its purpose, inputs, preconditions, action structure, expected effects, failure conditions and validation history. Its DiscoveryDescriptor is a separate, versioned description of how to find it. The method's actual behavior and the descriptor need not evolve at the same rate.

  ---------------------------------------------------------------------------------------------
  Component                           Example
  ----------------------------------- ---------------------------------------------------------
  Method IR                           Shortest-job-first scheduling

  Trigger Perspective                 Scheduling, queue

  Applicability boundary              Independent jobs under the lab's simplified assumptions

  DiscoverySignal                     Offer this method for consideration

  Echo                                Local eligibility check against the task

  Residual                            Missed useful method or irrelevant offer

  Growth Delta                        Add a trigger or suppress an unsuitable context
  ---------------------------------------------------------------------------------------------

The method is a candidate, not a solution. An offer is not an Echo; an eligibility Echo is not evidence of successful execution. A real scheduler must separately check objective, processing times, release times, resource constraints, precedence and execution results.

## 4. A small scheduling library

Consider two methods: shortest-job-first and ready-set priority. For this lab only, the former is eligible for nonempty independent jobs, and the latter for nonempty jobs with precedence. These are artificial eligibility policies, not general optimality claims. Ready-set priority would still need a feasible graph and a correct implementation.

Initially the first method responds only to the tag `scheduling`. Two experiences expose residuals:

  Task                         Initial offer   Eligibility   Residual
  ---------------------------- --------------- ------------- ----------------------
  Independent queue            No              Yes           Missed discovery
  Scheduling with precedence   Yes             No            Unhelpful activation

A candidate descriptor adds `queue` as a trigger and suppresses offers in precedence contexts. The executable method remains unchanged. This is a small example of learning how to be found rather than learning how to solve the task itself.

The missed discovery is revealed by an offline eligibility oracle. A deployed system cannot assume it knows all missed methods; occasional bounded exploration, feedback or an exhaustive audit on small samples may be needed.

## 5. Bidirectional discovery loop

``` text
Task context -> Perspective calling -> candidate offers
                                     -> local eligibility Echo
                                     -> independent selection/validation
                                     -> outcome and discovery residuals
                                     -> candidate descriptor Delta
                                     -> sandbox validation -> publish or reject
```

In the reverse direction, a method can offer itself when an authorized context event arrives. The planner does not need to explicitly request that method by name. Both directions may share the same trigger network. The reference lab emulates a subscription with a Boolean permission; production subscriptions require context scope, expiry, policy version, budget and consumer identity as specified in SPEC-004.

Silence is not a negative Echo. A suppressed method may still be relevant if its descriptor is wrong. A partial search must not claim that all alternatives have been evaluated. Discovery signals must never increase a method's score simply because it advertises more often.

## 6. Executable reference model

Python 3.10+; standard library only. Copy the following block into `method_discovery_lab.py` and run `python method_discovery_lab.py`. The model separates training observations, validation fixtures and a held-out synthetic test. The candidate rule is human-authored, not automatically learned by MET. It tests the feedback contract rather than an autonomous learning algorithm.

``` python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Task:
    name: str
    tags: frozenset
    precedence: bool
    size: int

@dataclass(frozen=True)
class Descriptor:
    revision: int = 0
    triggers: frozenset = frozenset({'scheduling'})
    suppress_precedence: bool = False

class Method:
    def __init__(self, name, descriptor, applicable):
        self.name, self.descriptor, self.applicable = name, descriptor, applicable
    def offer(self, task, descriptor=None):
        d = descriptor or self.descriptor
        return bool(d.triggers & task.tags) and not (
            d.suppress_precedence and task.precedence)
    def echo(self, task):
        return self.applicable(task)

small = Method('shortest-job-first', Descriptor(),
               lambda t: not t.precedence and t.size > 0)
# Synthetic eligibility policies, not claims of scheduling optimality.
ready = Method('ready-set-priority', Descriptor(triggers=frozenset({'precedence'})),
               lambda t: t.precedence and t.size > 0)

def search(task, methods, budget, subscription=True):
    offers, echoes = [], []
    if not subscription:
        return offers, echoes, 'disabled'
    for m in methods:
        if m.offer(task):
            offers.append(m.name)
            if len(echoes) == budget:
                return offers, echoes, 'partial'
            echoes.append((m.name, m.echo(task)))
    return offers, echoes, 'complete'

def evaluate(method, descriptor, tasks):
    tp = fp = fn = tn = 0
    for t in tasks:
        offer, valid = method.offer(t, descriptor), method.echo(t)
        tp += offer and valid
        fp += offer and not valid
        fn += not offer and valid
        tn += not offer and not valid
    return tp, fp, fn, tn

train = [Task('miss', frozenset({'queue'}), False, 8),
         Task('noise', frozenset({'scheduling','precedence'}), True, 8)]
validation = [Task('v1', frozenset({'queue'}), False, 4),
              Task('v2', frozenset({'scheduling'}), False, 9),
              Task('v3', frozenset({'scheduling','precedence'}), True, 5),
              Task('v4', frozenset({'queue','precedence'}), True, 6)]
test = [Task('t1', frozenset({'queue'}), False, 12),
        Task('t2', frozenset({'scheduling'}), False, 3),
        Task('t3', frozenset({'scheduling','precedence'}), True, 7),
        Task('t4', frozenset({'queue','precedence'}), True, 11),
        Task('t5', frozenset({'dispatch'}), False, 2)]
old = small.descriptor
assert evaluate(small, old, train) == (0,1,1,0)
# A human-authored candidate rule, prompted by two residuals.
proposal = replace(old, revision=1, triggers=old.triggers | {'queue'},
                   suppress_precedence=True)
a, b = evaluate(small, old, validation), evaluate(small, proposal, validation)
assert b[1] < a[1] and b[2] < a[2]
small.descriptor = proposal
print('validation before/after:', a, b)
print('test before/after:', evaluate(small, old, test), evaluate(small, proposal, test))
assert evaluate(small, proposal, test) == (2,0,1,2)
assert search(test[0], [small,ready], 2)[1] == [('shortest-job-first', True)]
assert search(test[2], [small,ready], 2)[1] == [('ready-set-priority', True)]
assert search(test[0], [small,ready], 0)[2] == 'partial'
assert search(test[0], [small,ready], 2, False)[2] == 'disabled'
small.descriptor = old
assert not small.offer(test[0])
print('All assertions passed.')
```

## 7. Observed results

The tuple order is true offers, false offers, missed eligible methods, correct silence (TP, FP, FN, TN).

  Split                     Before         After
  ------------------------- -------------- --------------
  Validation (4 tasks)      (1, 1, 1, 1)   (2, 0, 0, 2)
  Held-out test (5 tasks)   (1, 1, 2, 1)   (2, 0, 1, 2)

All embedded assertions passed in the reference run. On the held-out fixture, discovery recall rises from 1/3 to 2/3 and precision from 1/2 to 2/2. The remaining `dispatch` task is a missed discovery. This is intentionally retained as an Explicit Leftover. A successful local Delta does not establish that the descriptor is complete.

The fixtures are designed examples, not independent statistical evidence of generalization. No scheduling objective, runtime speedup, biological mechanism or actual method execution has been validated.

## 8. From local improvement to future preparation

Suppose queue-related tasks frequently arrive after a planning event. A method could prepare a bounded trigger association before the next task arrives. It could also join a group of methods applicable to queue management. The group might share a trigger while each member retains its own eligibility check.

This is a candidate form of anticipatory structural intelligence. Preparation is a reversible investment, not evidence that a future task has occurred. Measure the preparation cost, actual reuse, false activations, memory and expiry. If the association is rarely useful, retire it.

![Knowledge, search structure and method co-evolution](../figures/Fig-007-Triple-Co-Evolution.png)

Three independent changes become possible: the scheduling method improves (K), its trigger links and groups improve (S), and the policy that selects or generates discovery Deltas improves (M). The reference lab changes only a descriptor, a small part of S. It does not demonstrate full triple co-evolution.

## 9. Validation roadmap

  ------------------------------------------------------------------------------------------------------
  Test                    Expected behavior                                      Status
  ----------------------- ------------------------------------------------------ -----------------------
  D01                     Initial residuals exposed by audit                     Executed

  D02                     Candidate reduces both error types on validation       Executed

  D03                     Held-out residual remains visible                      Executed

  D04                     Eligible queue method offers and echoes                Executed

  D05                     Precedence context selects alternate candidate         Executed

  D06                     Budget exhaustion reports partial                      Executed

  D07                     Disabled subscription prevents offers                  Executed

  D08                     Descriptor rollback restores prior behavior            Executed

  D09                     Overlapping groups preserve evidence identity          Proposed

  D10                     Expired or unauthorized signals rejected               Proposed

  D11                     Learned trigger proposals survive distribution shift   Proposed

  D12                     Anticipatory preparation yields net utility            Proposed
  ------------------------------------------------------------------------------------------------------

The budget in the code counts eligibility comparisons only. It does not bound the cost of scanning descriptors or collecting offers. A production system must account for those costs separately, enforce end-to-end budgets, deduplicate signals, and maintain snapshot consistency. The example is a teaching subset of GR1 and an illustration of GR2, not a full conformance implementation.

## 10. Baselines and experimental controls

Compare exhaustive eligibility checking, static keyword retrieval, an optimized inverted index with the same adaptive descriptor rules, and MES with local responses. Add a learned retrieval baseline where appropriate. Hold method inventory, task information, eligibility rules, training exposure and validation budgets constant. Separate the benefit of better descriptors from the benefit of event-driven dispatch or local computation.

Measure discovery precision and recall, top-k useful methods, missed opportunities, false activation cost, time to first validated candidate, total work, communication, update cost, memory and rollback frequency. For actual scheduling, also measure feasibility and objective quality. Use chronological or grouped splits and repeated workloads; prevent validation feedback from leaking into held-out tests. Include a no-growth ablation, trigger-only growth, suppression-only growth and combined growth.

## 11. Relay to Method Learning

MET can supply candidate generation and evaluation methods for discovering new triggers, adapting alignment and deciding when to split or merge groups. CDE can supply constrained, reversible Delta exploration. Scoring Tree can organize multiple evidence channels. None is required for this reference model.

A Method Transfer Unit may carry not only a solution procedure but also applicability boundaries, trigger associations and evidence of transfer. A method path, rather than just a method name, may become a searchable IR. This opens a further question: can the system learn the methods by which it discovers methods? The current lab provides a minimal place to start, not an answer.

## 12. Collective Learning invitation

A retrieval engineer can replace the central scan with an optimized index. An Agent engineer can implement authorized subscriptions and local responders. A method-learning researcher can replace the human-authored proposal with a learned policy and compare its generalization. A brain scientist can investigate whether selective memory activation provides a useful functional analogy. Each contribution can be independently validated without accepting the whole SI framework.

**Let a method learn when to raise its hand, when to remain silent, and how to prepare for a future opportunity without claiming that the opportunity has already arrived.**

## Related documents

-   [MES-004 --- When Passive Pieces Come Alive](../papers/MES-004-When-Passive-Pieces-Come-Alive.md)
-   [MES-005 --- Growing Search Intelligence](../papers/MES-005-Growing-Search-Intelligence.md)
-   [SPEC-004 --- In-Place Growth and Discoverability](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md)
-   [EX-003 --- Individual versus Group Calling](EX-003-Individual-versus-Group-Calling.md)
-   [EXT-002 --- Mountain-Echo Search for Method Learning](../extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md) (planned)
