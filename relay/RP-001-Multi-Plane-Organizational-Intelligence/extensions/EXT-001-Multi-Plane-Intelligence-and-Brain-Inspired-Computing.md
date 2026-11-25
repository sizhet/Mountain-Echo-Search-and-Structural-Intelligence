# EXT-001 — Multi-Plane Intelligence and Brain-Inspired Computing

*From Local Computation and Shared Triggering to Growing Organizational Intelligence*

**MES-SI Relay Piece RP-001 | Multi-Plane Organizational Intelligence (MPOI)**  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0  
**Status:** Exploratory extension; engineering proposals and biological hypotheses remain open  
**License:** Apache-2.0, inherited from the parent repository

## Abstract

A brain must coordinate recognition, memory, anticipation and action under constraints on time, energy, communication and plasticity. These functional demands motivate a computational question: can a population of persistent native objects support multiple overlapping organizations, each with its own access paths, local algorithms and adaptation rules? This extension uses brain-inspired reasoning and the SI research program's DBM design stance to explore that question without asserting a literal neural implementation of MPOI. It proposes a distinction between native computation, organizational computation and cross-plane coordination; examines shared triggering, selective activation, local evidence accumulation and structural plasticity; and develops falsifiable engineering experiments for organizational discovery, retention and forgetting. The objective is to derive useful design constraints and opportunities, not to infer neuroscience from software analogies.

## 1. Research position: function before implementation

The original Mountain-Echo Search question concerns rapid recognition from partial observations. A familiar voice, a fragment of a melody or a glimpse of an animal may be sufficient to narrow a large set of possibilities. Recognition is not always accurate or fast, and its apparent speed does not identify the underlying mechanism.

MPOI generalizes the engineering question. A persistent population of knowledge objects may participate in multiple computational organizations: sensory similarity, temporal association, context, action relevance, method applicability or unresolved discrepancy. Each organization may make different computations accessible.

The DBM stance used here is a design discipline: begin with desired functions and plausible resource constraints, question habitual implementation assumptions, and explore alternative structures. It is not a biological theory or a requirement to imitate neurons. In particular, it challenges the assumption that all useful computation must begin with a central program retrieving passive records into a common workspace.

Four labels distinguish the roles of statements throughout this extension:

- **Brain-inspired observation:** a functional phenomenon motivating investigation.
- **Design constraint:** an explicit condition imposed on an engineering model.
- **Computational opportunity:** a proposed mechanism whose benefit must be measured.
- **Open biological question:** a question requiring independent neuroscience evidence.

The observations below are qualitative motivations, not a systematic review of neuroscience.

## 2. Three levels of organizational intelligence

![Multi-plane organizational architecture](../figures/Fig-001-Multi-Plane-Organizational-Architecture.png)

*Planned Figure 1: persistent native objects participate in multiple computational organizations with explicit interfaces.*

| Level | Engineering responsibility | Brain-inspired question |
|---|---|---|
| Native Object Intelligence | Persistent identity, local representation, computation and learning | How can accumulated knowledge remain available across changing tasks? |
| Organizational Plane Intelligence | Selective access, grouping, routing, transformations and plane-local computation | How can different cues make different relations accessible? |
| Cross-Plane Intelligence | Evidence alignment, residual localization, coordination and relay | How can partially overlapping processes cooperate without treating their outputs as independent facts? |

These are logical responsibilities, not anatomical divisions. A plane may be distributed across physical devices; several planes may share a physical substrate. Conversely, a single plane may use several physical structures. Native objects need not be literal trees, neurons or indivisible memory locations.

The plane contract remains the eight-component descriptor defined in [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md): view, relations, topology, algorithms, metrics, interfaces, evidence and governance. The brain-inspired extension does not add mandatory biological fields to that contract.

## 3. Persistent native organization and overlapping access

**Brain-inspired observation.** A familiar entity may be recognized from its appearance or voice and recalled through a shared event. Different cues can lead to related knowledge without requiring identical cue representations.

**Design constraint.** Preserve native identity and revision semantics while permitting multiple memberships and derived representations. Do not silently replace a native object with a plane-local projection.

**Computational opportunity.** Build independently evolving associations over compatible components of native objects. A face-oriented plane, voice-oriented plane and context-oriented plane can use different feature schemas, routing structures and comparators. A local response may be returned to the native object or to a bounded query accumulator.

**Open biological question.** To what extent do different recognition and recall processes share representations, use distinct representations or dynamically reconstruct them? The software distinction between object and membership does not settle this question.

For an engineering illustration, let objects A, B and C have sensory, contextual and action-related descriptors. A sensory plane may associate A with B; a contextual plane may associate A with C. These relations are not contradictory because they refer to different perspectives. The association itself is not evidence that the objects are identical.

This example also illustrates why a second organizational dimension should not be interpreted as a single additional axis. Overlapping organizations can be graphs, groups, trees, transformations or transient task-specific structures. Their usefulness is determined by their semantics and task performance, not their geometric appearance.

## 4. Shared triggering and selective activation

A cue can be treated as an entrance to an accumulated computational organization rather than as a complete instruction for rebuilding that organization. This connects MPOI to the parent MES-SI [shared-triggering extension](../../../extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md) and its discussion of Function Tunnel Networks, Trigger CCC and Tunnel Switching.

**Brain-inspired observation.** An unexpected sound may prompt orientation, memory retrieval and preparation for action before its source is confidently identified.

**Design constraint.** Separate trigger semantics, candidate routing, local computation, evidence generation and action authority. A trigger may request work; it does not authorize arbitrary actions or establish a conclusion.

**Computational opportunity.** Allow one observation to enter several compatible planes, with bounded fan-out and explicit query identity. A shared group address may activate several members; a differential tree may refine an uncertain value range; a context plane may request a new observation.

**Open biological question.** Are the mechanisms supporting rapid action readiness and associative recall shared, independently evolved, or only functionally analogous? No evolutionary ordering is established here.

```text
Observation + subject state
    -> trigger policy and budget
    -> selected organizational planes
    -> local activation / native invocation
    -> typed responses and coverage
    -> evidence alignment / residual localization
    -> further probe, decision proposal or bounded action request
```

Individual, parallel individual, group and hierarchical calling remain interchangeable implementation candidates under [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md). A logical group call does not imply constant physical work. Some planes, such as a Fourier transform plane, need no calling-and-echo interface at all.

## 5. In-place computation under physical constraints

Logical in-place computation means that native operations execute against the authoritative object or its explicitly identified representation. Physical in-place computation additionally concerns where data, processing and communication actually reside. One does not prove the other.

A brain-inspired engineering design should account for the following costs separately:

| Constraint | Candidate mechanism | Measurement |
|---|---|---|
| Limited communication | Local filtering and aggregation | Bytes transferred, messages, hops |
| Limited activation budget | Selective routing and bounded fan-out | Activated objects, routing work |
| Time pressure | Incremental response collection | Time to first useful answer, tail latency |
| Limited persistent resources | Shared descriptors and sparse memberships | Memory, build and maintenance cost |
| Changing knowledge | Revision-aware incremental updates | Stale outputs, update amplification |
| Uncertain observations | Weak evidence and explicit coverage | Error, abstention, calibration |

For a query q, an accounting model may use a vector of routing work, native work, communication, aggregation, maintenance and governance cost. A scalar total is appropriate only after choosing compatible units or justified weights. Reduced data movement is a hypothesis to test, not a consequence of labeling a computation in-place.

A central index, distributed index, local associative network and hybrid architecture may implement the same logical contract. Compare them under the same quality, coverage and resource conditions. A central implementation can be the best choice for a small workload; a distributed implementation may introduce coordination overhead that outweighs local savings.

## 6. Weak evidence, competition and cross-plane coordination

A useful recognition process may collect partial evidence from different perspectives and revise its candidate ranking as new observations arrive. However, a response from two planes is not necessarily two independent observations.

Consider a synthetic query with a visual cue and a contextual cue. The visual plane proposes A and B; the context plane proposes A and C. A second visual transformation also favors A. If both visual outputs derive from the same image, counting them as independent confirmations can inflate confidence.

Under [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md), the collector retains observation lineage, dependence assessment, scope and uncertainty. Derived evidence may improve computational accessibility without increasing the number of independent observations. Silence remains unknown unless the routing and response contracts justify a stronger conclusion.

The appropriate response to disagreement is not always a weighted average. Possible actions include checking perspective alignment, widening a search, requesting a new sensory observation, inspecting a stale projection or preserving an Explicit Leftover. A cross-plane residual is a localization opportunity, not automatic falsification.

Early recognition requires more than a high score. A bounded decision policy must account for evaluated coverage, unresolved candidates, possible remaining evidence and the cost of waiting. Where valid bounds are unavailable, the output should remain conditional or explicitly partial.

**Open biological question.** How are evidence dependence, uncertainty, competition and stopping behavior realized in biological systems? The proposed software contracts are normative engineering mechanisms, not claims about neural confidence representations.

## 7. Plasticity of the organization itself

The central extension is that relationships among native objects can become learning objects in their own right. A system may improve not only what it knows, but how its knowledge becomes discoverable.

Distinguish three changes:

1. **Native learning:** revise a representation, comparator or local method.
2. **Organizational learning:** revise memberships, topology, addressing or plane-local algorithms.
3. **Cross-plane learning:** revise alignment, relay policies or the conditions under which a new plane should be created.

These changes can occur separately or together. For example, repeated failures to retrieve a useful method may arise from incomplete method knowledge, an unsuitable index, or an incorrect applicability gate. Localization should precede structural modification.

The parent MES-SI discoverability levels L0–L5 motivate a progression from passive storage to addressability, responsiveness, adaptation, proactive discovery proposals and anticipatory preparation. These levels describe proposed capabilities, not a biological developmental sequence or a consciousness scale.

An object or plane may propose a new membership or a future access path. It must not silently alter authoritative state. Discovery signals are proposals, not matching evidence. Publication requires validation and authorization.

![Learning and evolving organizational planes](../figures/Fig-004-Learning-and-Evolving-Organizational-Planes.png)

*Planned Figure 4: residual-driven candidate generation, bounded exploration, validation, commitment and monitoring.*

## 8. MET–CDE: learning how to organize computation

The organizational learning loop follows [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md). MET proposes candidate methods and organizational changes; CDE governs exploration and commitment of versioned deltas. The permitted candidate changes include CREATE, REORGANIZE, REPLACE_ALGORITHM, SPLIT, MERGE, REWIRE_RELAY, RETIRE and RESTORE.

A practical loop is:

```text
Observe workload and unresolved residuals
Localize the likely source of limitation
Generate candidate organizational deltas
Probe candidates under a shared finite budget
Compare against current and conventional alternatives
Validate semantics, evidence, cost and authority
Commit an authorized revision or preserve current state
Monitor subsequent performance and retain failure records
```

The search state includes the current plane population, versions, dependencies, remaining budget and path history. Repeated deltas on the same path are disallowed under the CDE policy; loops must terminate. A failed probe remains useful evidence for future method selection, but does not justify publication.

Forgetting is equally important. A plane that no longer serves a workload may be retired while its native objects and required historical provenance remain intact. Restoration requires fresh validation. This is organizational forgetting, not a claim about biological memory erasure.

The [EX-005 scheduling example](../examples/EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md) illustrates selection from a finite candidate library as workload changes. It does not demonstrate autonomous invention of new structures. The next research step is to learn candidate generation and selection policies from accumulated successful and failed paths, with held-out workloads.

## 9. Proposed bottom-up experimental program

All experiments in this extension are proposed; none is reported as executed here. Existing examples provide synthetic fixtures, not evidence for biological mechanisms.

| ID | Experiment | Baseline and measurement | Failure condition |
|---|---|---|---|
| BI-01 | Multi-cue recognition | Exhaustive and optimized multi-index retrieval; accuracy, coverage, work | Missing candidates or no benefit after cost accounting |
| BI-02 | Local response aggregation | Central collection with identical scoring; bytes, latency, accuracy | Communication savings offset by coordination or errors |
| BI-03 | Shared triggering | Individual and batched dispatch; total physical work | Logical calls fall but physical cost does not |
| BI-04 | Correlated evidence | Naive accumulation versus lineage-aware collection; calibration | Duplicate evidence increases confidence without justification |
| BI-05 | Adaptive membership | Frozen and conventional adaptive indexes; held-out recall, maintenance | Improvement disappears on held-out tasks |
| BI-06 | Organizational forgetting | Keep-all and workload-aware eviction; total lifecycle cost | Retirement causes unacceptable quality loss or repeated rebuilding |
| BI-07 | Method-plane transfer | Domain-only, path-based and exhaustive retrieval; validated transfer | Retrieved methods fail applicability or execution tests |
| BI-08 | Anticipatory preparation | Reactive construction and no-preparation baseline; net utility | Preparation costs exceed realized benefit |

Use deterministic fixtures first, followed by randomized workloads with fixed seeds, then held-out distributions. Match resource budgets and output quality requirements. Report build, maintenance and retirement costs, not just successful query costs. Include negative results, abstentions, stale responses and unresolved coverage.

A useful factorial ablation independently toggles selective routing, local aggregation, adaptive membership and cross-plane relay. This helps distinguish the contribution of organizational structure from ordinary caching, batching or algorithm improvements. Compare with optimized conventional implementations rather than only a deliberately weak exhaustive baseline.

## 10. Biological boundary and alternative explanations

The research must keep at least three explanations open: a biological mechanism may share an abstract computational principle with MPOI; it may achieve similar behavior through a different mechanism; or the analogy may fail under closer examination.

Associative memory, distributed representation, selective attention, recurrent processing and synaptic plasticity are relevant established research areas. Their existence does not establish discrete native objects, explicit perspective IDs, software-like planes or MET–CDE control in brains. Likewise, successful software experiments cannot demonstrate an evolutionary origin for shared triggering or identify a neural implementation.

A later neuroscience-oriented relay should formulate operational predictions, identify appropriate published evidence, and distinguish behavioral observations from anatomical and physiological measurements. It should consider competing models rather than seek only confirming examples. No biological experiment or literature validation is claimed by this extension.

The term intelligence here refers to specified computational capabilities. It does not imply consciousness, subjective experience, agency in the human sense or autonomous goals. Proactive discoverability is a bounded engineering policy.

## 11. Open residuals and Collective Learning invitation

- **BI-R01 — Address formation:** how can useful perspective addresses emerge without a predefined global vocabulary?
- **BI-R02 — Locality:** under what physical architectures does logical in-place computation actually reduce communication and energy?
- **BI-R03 — Granularity:** when should activation operate on an individual, group or hierarchical region?
- **BI-R04 — Coordination:** how can asynchronous partial responses support timely decisions without unjustified certainty?
- **BI-R05 — Plasticity credit:** how should improvements be attributed to native learning, organizational learning or relay changes?
- **BI-R06 — Stability:** how can adaptation avoid oscillation, stale memberships and catastrophic loss of useful access paths?
- **BI-R07 — Biological correspondence:** which functional analogies survive comparison with independent neuroscience evidence?
- **BI-R08 — Discovery:** can a system learn to propose genuinely new organizations beyond a fixed candidate library?

Each residual should be carried forward with its scope, evidence, unresolved assumptions and candidate validation method. Contributors are invited to provide counterexamples, alternative implementations and negative results as well as successful experiments. A failed analogy can still produce a useful engineering constraint; a failed engineering mechanism should not be protected by its biological inspiration.

## 12. Integration and relay

This extension elaborates the brain-inspired discussion in [RP-001](../RP-001-Beyond-Mountain-Echo-Search.md) without modifying the normative contracts of SPEC-001 through SPEC-004. It connects the parent MES-SI work on [growing search intelligence](../../../papers/MES-005-Growing-Search-Intelligence.md) and [danger triggering](../../../papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md) with the MPOI program of independently evolving organizational planes.

Further reading within this Relay Piece:

- [EX-002 — Mountain-Echo Search](../examples/EX-002-Mountain-Echo-Search-as-a-Secondary-Organizational-Plane.md): interchangeable organizational topologies.
- [EX-004 — Method Learning](../examples/EX-004-Method-Learning-across-Organizational-Planes.md): method discoverability across perspectives.
- [EXT-002 — MET and Organizational Plane Discovery](EXT-002-MET-and-Organizational-Plane-Discovery.md): learning candidate organizations.
- [EXT-003 — Cross-Plane Falsification](EXT-003-Cross-Plane-Falsification-and-Residual-Localization.md): evidence and discrepancy governance.
- [EXT-004 — CDE and Plane Evolution](EXT-004-CDE-and-the-Evolution-of-Organizational-Planes.md): constrained structural change.

The last three extension links and figure references are planned repository assets. This text introduces candidate research directions, not additional mandatory conformance requirements.

## Conclusion

Brain-inspired computing is valuable here because it invites us to reconsider the organization of computation under persistent knowledge, limited resources and changing tasks. The research opportunity is not merely to make passive objects responsive. It is to make the relationships among objects, and the computational organizations formed by those relationships, independently discoverable, testable and evolvable.

> Learn from functional constraints, not imagined biological implementations.  
> Preserve native knowledge while liberating its organizational possibilities.  
> Let useful computational organizations grow, compete, cooperate and retire under validation.
