# EXT-001 — Shared Triggering and Function Tunnel Relay

**Mountain-Echo Search and Structural Intelligence (MES-SI)**  
**Subtitle:** From Action Readiness to Associative Knowledge Activation  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Exploratory structural relay; engineering and biological hypotheses remain open  
**License:** Apache-2.0

## 1. Purpose and reader orientation

A small sensory cue can initiate a large coordinated response. A familiar sound can also activate several memories before its source has been identified. Can these two phenomena be understood through a reusable computational skeleton?

This extension connects MES-SI with earlier Structural Intelligence research on Trigger CCC, Bi-Source CCC Triggering, Function Tunnel Networks (FTN), and Tunnel Switching. It proposes a relay from action-oriented triggering to knowledge-oriented discovery, without requiring that the mechanisms be identical or that one historically evolved from the other.

The main proposition is that a trigger can become an entrance to a previously accumulated computational structure. The structure behind that entrance may perform an action, prepare an action, activate a memory, produce evidence, offer a method, or initiate further search. The trigger need not reconstruct the entire structure on each invocation.

Read [MES-006](../papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md) for the evolutionary hypothesis and [EX-005](../examples/EX-005-From-Danger-Trigger-to-Search.md) for a small synthetic engineering example. This extension is concerned with the reusable interface between the two research directions.

## 2. The shared computational skeleton

Consider a subject hearing a rustle. Several responses are possible: orient toward the sound, prepare to move, activate memories of wind or animals, and request further sensory evidence. The same initial cue can participate in different computational paths.

```text
External observation + internal subject state
                    |
          Contextual trigger evaluation
                    |
          Shared or individual entrance
                    |
       Previously accumulated structure
          /             |              \
  Action readiness   Memory Echo   Method offer
          \             |              /
       Validation, competition and Residual
                    |
            Proposed structural Delta
```

The common abstraction is **triggered access to accumulated computational capability**. The difference lies in the capability being accessed and the contract governing its output.

| Research direction | Primary role in this relay | Distinct output |
|---|---|---|
| Trigger CCC | Evaluate whether a contextual trigger is warranted | Trigger decision or readiness |
| Bi-Source CCC | Incorporate external evidence and internal subject state | Context-dependent trigger decision |
| Function Tunnel Network | Access an accumulated functional path or structure | Function result or action proposal |
| Tunnel Switching | Select, suspend, or redirect functional activity | Control transition |
| MES-SI | Activate candidate knowledge structures and gather local evidence | Echoes, coverage, ranked candidates and Residuals |

These are proposed functional correspondences, not assertions that earlier implementations already expose identical interfaces. Exact upstream terminology and contracts must be reconciled against their respective source specifications before interoperability is claimed.

## 3. Convergent triggering and divergent activation

Shared triggering and associative search expose complementary directions of structural reuse.

- **Convergent triggering:** multiple cues can address one functional entrance. A rustle, a sudden shadow, or an alarm call may each justify orienting toward a possible threat.
- **Divergent activation:** one cue can address multiple candidate knowledge structures. A rustle may activate memories of wind, an animal, or another person.

Neither direction implies the other. A convergent trigger can be implemented without associative retrieval, and associative retrieval can exist without a shared action trigger. A combined network supports many-to-many relations between cues, entrances, knowledge structures, and functional paths.

![Candidate relay from danger triggering to generalized search](../figures/Fig-008-From-Danger-Triggering-to-Search.png)

*Figure 8. A proposed functional relationship between convergent triggering and divergent associative activation. This is a conceptual diagram, not a reconstruction of biological ancestry.*
*Hypothesized Functional Evolution — Not Established Biological History.*

The useful Delta is not merely fan-in or fan-out. It is the ability to reuse accumulated local structures under different calling and response contracts while preserving context, evidence identity, and resource limits.

## 4. Brain-inspired thinking and DBM

### Brain-inspired observation

Animals can orient or prepare a response before resolving the identity of a stimulus. Humans can recognize familiar objects and melodies from partial observations. These observations motivate a separation between readiness, candidate activation, and completed recognition.

### Brain-inspired design constraint

A brain-inspired computational design should consider local state, limited data movement, asynchronous activity, selective activation, and incremental structural growth. These are design constraints and sources of alternative engineering ideas, not a claim that every neural process is local or that the brain literally implements MES data records.

### Computational opportunity

Conventional programming habits often encourage a centralized controller to fetch data, enumerate alternatives, and invoke passive functions. The DBM-oriented perspective used here invites an alternative: accumulated knowledge and functional structures may participate in computation at their own logical locations, responding to contextual triggers and retaining local evidence or readiness state.

Logical in-place computation does not guarantee physical locality. A software object with a local accumulator can still incur substantial memory traffic. Physical claims require measurement of communication, placement, memory access and scheduling costs.

### Open biological question

Whether shared survival triggers, associative memory and generalized recognition share an evolutionary precursor remains unresolved. The engineering model is useful even if their biological histories differ.

## 5. A proposed relay interface

The following records are extension-level proposals, not replacements for SPEC-001 through SPEC-004.

| Record | Minimum fields | Purpose |
|---|---|---|
| TriggerContext | context_id, subject_id, observations, internal_state_ref, snapshot_id, budget_ref, policy_version | Bind external and internal conditions |
| TriggerDecision | decision_id, context_id, entrance_id, readiness, reasons, provenance | Record why an entrance may be activated |
| RelayEntrance | entrance_id, target_kind, target_ref, scope, revision, authorization_ref | Address a functional or knowledge structure |
| RelayResponse | response_id, decision_id, kind, payload_ref, status, provenance, resource_usage | Preserve typed response semantics |
| RelayResidual | residual_id, context_id, kind, affected_scope, evidence_refs | Identify a possible improvement |

Suggested response kinds are `READINESS`, `ACTION_PROPOSAL`, `DISCOVERY_SIGNAL`, `ECHO_REF`, and `CONTROL_TRANSITION`. They are deliberately distinct. A readiness decision is not a recognition result; a discovery signal is not matching evidence; an action proposal is not authorization to execute an action.

A `DISCOVERY_SIGNAL` can propose a candidate entrance. An `ECHO_REF` must refer to an Echo produced under the comparison and provenance contracts of [SPEC-001](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md). Group propagation and completion follow [SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md). Localization plans and any claimed bounds follow [SPEC-003](../specs/SPEC-003-Variable-Granularity-Localization.md). Persistent changes follow [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md).

```text
relay(context, entrance):
    decision = evaluate_trigger(context, entrance)
    if not decision.permitted:
        return typed_nonactivation(decision)
    reserve_budget(context.budget_ref)
    if entrance.target_kind == KNOWLEDGE:
        return invoke_mes_with_snapshot_and_scope(context, entrance)
    if entrance.target_kind == FUNCTION:
        return invoke_authorized_function_interface(context, entrance)
    return explicit_unsupported_target(decision)
```

This is illustrative pseudocode. Authorization, budget reservation, cancellation, failure and snapshot consistency must be implemented explicitly. A trigger cannot bypass the target's own constraints.

## 6. Bi-source context and subject-dependent calling

A candidate trigger policy may be written as

```text
TriggerDecision = Policy(external observations, internal subject state,
                         task, available resources, validated history)
```

A subject searching for food and a subject avoiding a threat may react differently to the same sound. In engineering, an agent's task, deadline, available energy or uncertainty can influence which entrance it calls and at what granularity.

The policy should distinguish routing priority from evidence strength. A high-priority search for a threat does not make a weak observation stronger. Subject-specific utility may alter action thresholds without altering the underlying observation record. This distinction is important when several subjects share knowledge structures but have different objectives.

## 7. Action readiness before recognition

The useful computational ordering is not necessarily perception, full recognition, planning, then action. An agent may prepare a reversible response while gathering more evidence.

For example, a synthetic agent can enter an orienting state on a weak cue, activate multiple candidate event memories, and then refine its interpretation with a second observation. The preparation state is not proof that any particular candidate is correct.

| Stage | Output | Constraint |
|---|---|---|
| Trigger | Possible relevance | Preserve uncertainty |
| Readiness | Reversible preparation | Bound cost and duration |
| Search | Candidate Echoes | Preserve coverage and provenance |
| Recognition | Decision with scope and uncertainty | Respect unseen competitors and stopping policy |
| Action | Authorized commitment | Apply separate safety and utility constraints |

This separation creates a useful relay to asynchronous competition and Active Waiting. It also permits independent cancellation of search or preparation where appropriate. Cancellation of one branch must not silently imply that all other branches completed.

## 8. Function tunnels as candidate computational assets

A function tunnel may be represented as an accumulated functional path, graph, or reusable control structure. MES can treat a descriptor of that tunnel as a searchable knowledge asset without assuming a particular internal implementation.

A method descriptor may contain its task class, input constraints, expected effects, cost envelope, validation history, known failure modes, and available entrances. Calling a descriptor may produce an applicability Echo or a candidate offer. Executing the tunnel is a separate operation.

This creates a bidirectional relay:

1. FTN supplies reusable functional assets that MES can discover.
2. MES supplies context-sensitive candidate localization for choosing among tunnels.
3. Tunnel Switching can use validated search results to propose a control transition.
4. Execution feedback produces Residuals that can improve both tunnel descriptors and future search.

The same function can be indexed by multiple Perspectives, and multiple functions may share a trigger entrance. Neither relationship requires a fixed physical topology. A shared entrance may reduce caller-side addressing work while increasing internal propagation or maintenance costs.

## 9. Switching, competition and cancellation

A trigger network with many active entrances requires control. A switching policy may suspend low-value branches, prioritize time-sensitive evidence, or redirect a call toward a finer localization entrance. However, switching must preserve the meaning of partial results.

A proposed policy compares expected marginal value of further computation against remaining budget and the cost of delaying other activity. This value is a decision heuristic unless independently calibrated. It must not be presented as a certified recognition bound.

Required invariants include query-scoped deduplication, bounded propagation, explicit terminal status, and fencing of late responses after finalization. An interrupted path is not an exhausted path. Silence from a cancelled branch is not negative evidence. Persistent structural updates must not retroactively change the meaning of a completed query.

## 10. Structural growth and intelligence spillover

The following are candidate functional transformations:

| Existing capability | Proposed Delta | Newly accessible capability |
|---|---|---|
| Direct trigger | Shared entrance | Reuse across several cues |
| Shared entrance | Subject-state policy | Context-sensitive readiness |
| Functional activation | Typed memory response | Associative candidate discovery |
| Memory activation | Multi-Perspective Echo aggregation | Generalized recognition |
| Recognition | Searchable function descriptors | Method and strategy discovery |
| Static discovery | Validated descriptor and routing Deltas | Growing discoverability |

A Delta is not necessarily beneficial. Adding a broad entrance may increase false activations. A new group may create redundant traffic. A learned descriptor may overfit prior tasks. A persistent update therefore requires scoped validation, provenance, a versioned commit, and a rollback path.

The intended intelligence spillover is the reuse of a computational capability in a new domain with measurable benefit, not merely the reuse of terminology. A system that can activate a function is not automatically a system that can recognize an object or learn a method.

## 11. A low-cost comparative lab

Extend EX-005 with a synthetic environment containing danger cues, benign events, and non-survival tasks. Use the same observation encoding, candidate library, comparator, action policy, and resource accounting across variants wherever applicable.

| Variant | Configuration |
|---|---|
| B0 | Independent direct rules and exhaustive retrieval |
| B1 | Optimized inverted index with equivalent evidence aggregation |
| B2 | Shared trigger network without subject-state conditioning |
| B3 | Shared trigger network with contextual routing |
| B4 | B3 plus validated descriptor and association growth |
| B5 | B4 initialized from a prior survival-task training phase |

For transfer tests compare B5 against B4 trained from scratch under matched total and target-domain budgets. Include a shuffled or irrelevant pretraining control, and account for the cost of the prior training phase. Use disjoint training, validation and held-out test tasks. Freeze the comparator when isolating routing changes.

Measure recognition recall and precision, decision latency, readiness latency, false readiness rate, missed relevant events, logical calls, physical or simulated message counts, node comparisons, update cost, memory footprint, and total learning cost. Report uncertainty across seeds and task distributions. Do not infer wall-clock parallel speedup from a synchronous event simulator.

Ablations should remove shared entrances, internal state, local aggregation, descriptor growth, and prior training separately. If a centralized index achieves equal quality at lower total cost, report that result. If shared triggering helps only under specific locality or communication assumptions, record those assumptions as applicability boundaries.

## 12. Testable hypotheses and falsification

| ID | Hypothesis | Evidence against it |
|---|---|---|
| FT-H01 | Shared entrances reduce caller-side addressing work for repeated overlapping cue sets. | Equivalent or greater caller work under matched coverage. |
| FT-H02 | Contextual routing reduces irrelevant activation at matched recall. | Reduced recall or no reduction in activation cost. |
| FT-H03 | Reversible readiness can improve response latency without unacceptable false readiness cost. | No latency benefit or excessive false preparation. |
| FT-H04 | A typed trigger interface can support both functional activation and knowledge discovery without semantic conflation. | Repeated interface exceptions or evidence/authorization violations. |
| FT-H05 | Prior survival-task structure reduces target-domain search learning cost. | No advantage over scratch or shuffled controls at matched budgets. |
| FT-H06 | Residual-driven growth improves held-out discovery utility. | Overfitting, maintenance cost exceeding gains, or degraded coverage. |

These hypotheses are proposed, not measured results. EX-005 demonstrates a small constructed functional reuse example; it does not establish FT-H05 or superiority over optimized retrieval.

## 13. Biological hypotheses: preserve competing explanations

The survival-driven structural evolution hypothesis is one candidate explanation for the relationship between shared danger triggering and associative search. Alternatives must remain open:

- Danger-triggering mechanisms generalized into associative search.
- Both capabilities derive from a common earlier mechanism.
- The capabilities developed partly independently and were later integrated.
- The resemblance is functional rather than mechanistic or evolutionary.

Foraging, navigation, social interaction and reproduction may also provide selection pressures for associative discovery. Distinguishing these explanations requires comparative behavioral, neural and evolutionary evidence. A working software relay cannot establish ancestry. No systematic neuroscience literature review is claimed in this extension.

## 14. Collective Learning and relay invitations

Search researchers can compare shared trigger addressing with posting lists, multicast, event subscriptions and dynamic indexes. Distributed systems researchers can test locality, backpressure, deduplication and cancellation. Method-learning researchers can investigate how functional assets learn to be found. Neuroscience and animal-behavior researchers can refine or reject the proposed biological correspondences.

A useful contribution need not adopt the entire MES-SI framework. A reproducible counterexample, a better comparator, a bounded propagation method, or a corrected mapping to an upstream specification is a valid Relay Piece.

Record each contribution with its task, baseline, assumptions, evidence, resource usage, negative results, and remaining Residuals. Keep engineering evidence separate from biological evidence.

## 15. Explicit leftovers

- Reconcile exact upstream Trigger CCC, Bi-Source CCC, FTN and Tunnel Switching contracts and versioned citations.
- Determine whether shared entrance discovery can itself be learned without excessive indexing cost.
- Establish when switching improves total utility rather than merely reducing observed work.
- Validate transfer from learned survival-task structures, not only manually reused kernels.
- Measure physical in-place computation and communication costs on suitable architectures.
- Investigate competing biological hypotheses using independent empirical evidence.

## 16. Related reading

- [MES-003 — Calling, Echoing, Grouping and Granularity](../papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md)
- [MES-006 — From Danger Triggering to Generalized Search](../papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md)
- [EX-003 — Individual versus Group Calling](../examples/EX-003-Individual-versus-Group-Calling.md)
- [EX-005 — From Danger Trigger to Search](../examples/EX-005-From-Danger-Trigger-to-Search.md)
- [EXT-002 — Mountain-Echo Search for Method Learning](EXT-002-Mountain-Echo-Search-for-Method-Learning.md) (companion extension)
- [Research validation roadmap](../research/VALIDATION-ROADMAP.md) (repository research plan)

## 17. Closing proposition

> Let a trigger open a structure, not dictate its conclusion. Let accumulated structures acquire new uses. Let validated Residuals govern the relay.

Shared triggering is a possible reusable entrance to intelligence. Function tunnels are possible accumulated computational assets. Mountain-Echo Search is a possible way to discover and activate such assets. Their integration is a research direction whose value must be established through explicit interfaces, controlled experiments and continuing Collective Learning.
