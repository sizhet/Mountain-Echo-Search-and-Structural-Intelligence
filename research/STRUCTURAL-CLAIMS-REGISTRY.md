# Structural Claims Registry — MES-SI

**Project:** Mountain-Echo Search and Structural Intelligence (MES-SI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Candidate structural registry; specification-first research, limited fixture evidence

## 1. Purpose and reading contract

A Relay Piece should make its own intellectual components discoverable. A researcher should be able to locate a structural proposal, understand its responsibilities, replace its implementation, test its boundary and return a useful delta without adopting the entire framework.

This registry applies that principle to MES-SI itself. It indexes computational structures rather than merely listing conclusions. Each `SC-xxx` identifier denotes a candidate structural unit or composition. It is not a new empirical claim ID. The canonical claim and evidence identifiers remain in [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md); experimental hypotheses remain in [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md). A structure may support several claims, and a claim may require several structures.

A registered structure is not necessarily novel, implemented, biologically established or beneficial. The registry is an addressable map for Collective Learning, not a patent claim or a priority assertion.

## 2. Registry conventions

- **Responsibility:** what the structure is intended to compute.
- **Boundary:** what it must not infer or promise.
- **Evidence:** D (defined), A (conditional analytical result), F (reported synthetic fixture support), H (open engineering hypothesis), B (open biological hypothesis), O (unresolved). These are the existing ledger categories, not a linear confidence scale.
- **Validation:** references to existing TH and OQ identifiers; a minimal probe is a proposal unless explicitly identified as a reported fixture.
- **Relay:** a candidate interface to another structure or research direction, not a verified cross-repository API.

An F label applies only to the named fixture-supported behavior. It never automatically extends to the complete structure. The source ledger E01–E13 provides provenance and limitations. The four SPEC files remain authoritative for their respective proposed contracts; this registry does not override them.

## 3. Registry overview

| ID | Structural unit | Canonical claims | Primary evidence |
|---|---|---|---|
| SC-001 | Vertical IR and horizontal associations | CE-001, 007 | D/F: E01, E05 |
| SC-002 | Perspective-triggered associative localization | CE-002, 011 | D/F/H: E01, E05 |
| SC-003 | Local Echo and candidate accumulator | CE-003, 012 | A/F/H: E01, E07, E09 |
| SC-004 | Calling and Echo implementation neutrality | CE-004, 005 | D/A/F: E02, E07 |
| SC-005 | Variable-granularity localization | CE-015 | D/H: E03 |
| SC-006 | Competitive recognition and stopping | CE-006, 013 | A/H: E03 |
| SC-007 | Composite and sequential perspectives | CE-016 | F/H: E06 |
| SC-008 | In-place incremental growth | CE-007, 014 | F/H: E04–E06 |
| SC-009 | Individual discoverability learning | CE-008, 009, 017 | D/F/H: E04, E08 |
| SC-010 | Bidirectional discovery | CE-008, 017 | D/F/H: E04, E08 |
| SC-011 | Collective discoverability | CE-018 | D/H: E04, E12 |
| SC-012 | Anticipatory structural preparation | CE-019 | D/H: E04, E13 |
| SC-013 | Triple co-evolution and recursive method learning | CE-020 | H: E11 |
| SC-014 | Shared trigger and function-tunnel relay | CE-010, 021 | F/H: E09, E10 |
| SC-015 | Domain-neutral kernel and adapters | CE-022 | H: E05, E06, E08 |
| SC-016 | Brain-inspired functional and evolutionary model | CE-023–026 | B: MES-006 |

## 4. Foundational computational structures

### SC-001 — Vertical IR and horizontal associations

**Responsibility.** Preserve the ownership and internal relationships of a knowledge body while connecting comparable nodes across bodies. Vertical structure supplies context; horizontal structure supplies access. Neither is required to be a literal physical tree or chain.

**Boundary.** Sharing a perspective does not imply sharing a value. Association membership is routing information, not evidence of identity. Perspective identity discovery remains unresolved.

**Contract.** KnowledgeIR, PerspectiveNode, Perspective and Association in [SPEC-001](../specs/SPEC-001-Minimal-Mountain-Echo-Kernel.md). A node must retain owner, perspective and provenance through insertion and traversal.

**Evidence and probe.** EX-001 demonstrates explicit representation and insertion in a small fixture. Test heterogeneous IRs, deletion and association integrity; compare with a conventional feature index. OQ-001–003, OQ-010. Relay: WE-SIO, OCSRE, SIF.

### SC-002 — Perspective-triggered associative localization

**Responsibility.** Transform an observation into bounded activation of potentially relevant nodes. Calling should avoid unnecessary work when useful selectivity exists, without requiring the caller to enumerate all members of a group.

**Boundary.** An entrance is not a free oracle. Charge perspective identification, address resolution, traversal and comparison. A dense perspective can activate nearly the entire corpus. Unvisited candidates are not proven irrelevant.

**Contract.** Observation, Query, Call and localization interfaces in SPEC-001 and SPEC-003.

**Evidence and probe.** EX-001 demonstrates explicit routing, not scalable sparse retrieval. TH-001; OQ-001, OQ-002, OQ-009. Sweep corpus size and feature frequency against B0 and B1. Relay: SIF Localization, differential trees and Scoring Tree.

### SC-003 — Local Echo and candidate accumulator

**Responsibility.** Compute a comparison in the context of its owning knowledge body and accumulate candidate-specific evidence. Preserve observation identity, provenance, reliability and coverage.

**Boundary.** Logical locality does not establish physical locality. The mathematical merge still exists. Unknown, unavailable, unvisited and conflicting contributions must not silently become negative evidence. Deduplication must not suppress genuinely independent observations.

**Contract.** Echo, Accumulator and Result in SPEC-001. Under the K0 additive contract, equal unique contributions imply equal scores up to numerical precision. Distributed implementations must preserve that contract or explicitly declare a different one.

**Evidence and probe.** E07 and E09 report bounded score equivalence. TH-002; OQ-004, OQ-005, OQ-024. Compare centralized and sharded aggregation at identical placement, including bytes moved, synchronization and tail latency. Relay: WE-SIO, OCSRE, Scoring Tree, BM-ODWEI.

### SC-004 — Calling and Echo implementation neutrality

**Responsibility.** Separate logical addressing, scheduling, propagation and response packaging. Individual, parallel individual, group and hierarchical group calling may coexist with individual or aggregated responses.

**Boundary.** A shared entrance does not eliminate internal work. Group membership is not a match; overlapping paths must not duplicate evidence. Completion describes the declared traversal, not necessarily the full corpus.

**Contract.** [SPEC-002](../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md), including bounded propagation, completion and cancellation fencing.

**Evidence and probe.** EX-003 reports equal evidence for four simulated modes; hierarchical propagation increases events in that fixture. Test actual concurrency, retries, overlap and cycle termination. OQ-006; TH-002, TH-008. Relay: Shared Triggering, Function Tunnel Network.

## 5. Adaptive search and recognition structures

### SC-005 — Variable-granularity localization

**Responsibility.** Choose coarse, refined, widened or alternative entrances under a budget. Differential trees, buckets, overlapping neighborhoods and learned alignment are replaceable plugins.

**Boundary.** A heuristic distance or pruning decision is not an exact certificate. Perspective identity, value localization and structural alignment are separate problems. A learned comparator requires versioned semantics and validation.

**Contract.** [SPEC-003](../specs/SPEC-003-Variable-Granularity-Localization.md), including LocalizationPlan, BoundCertificate and RefinementRequest.

**Evidence and probe.** Proposed design; no adaptive frontier benchmark. TH-005; OQ-007. Compare fixed and adaptive neighborhoods at matched recall, charging refinement and policy learning. Relay: MET, CDE, SBDI framework–plugin evolution.

### SC-006 — Competitive recognition and stopping

**Responsibility.** Permit provisional recognition, certified stopping or active waiting as evidence arrives. Select the next useful observation rather than requiring all local alignments to finish first.

**Boundary.** A leading score is not sufficient for an exact winner. For a unique certified winner its lower bound must exceed every relevant competing upper bound, including unseen candidates. Ties, budget exhaustion and delayed evidence must remain explicit.

**Contract.** SPEC-001 Result and SPEC-003 bound/refinement semantics.

**Evidence and probe.** Conditional analytical stopping rule, not demonstrated asynchronous speedup. TH-003; OQ-008. Inject delayed decisive negative evidence and compare time to valid answer at matched error and abstention. Relay: SP-READTI, AQSI, CEVI.

### SC-007 — Composite and sequential perspectives

**Responsibility.** Represent relations, order, temporal alignment and structural combinations that cannot be captured by isolated feature matches.

**Boundary.** Correlated features are not automatically independent evidence. A sequence match requires a consistent position or alignment. Frontend quality must be separated from routing quality.

**Evidence and probe.** EX-002 reports exact synthetic relative-interval and fragment checks; it does not validate noisy audio recognition. TH-006; OQ-003, OQ-004. Construct feature-collision pairs and compare isolated versus composite perspectives, including representation cost. Relay: Musical Structural Intelligence, SPO-SI, MET alignment.

## 6. Growing knowledge and discoverability structures

### SC-008 — In-place incremental growth

**Responsibility.** Attach new knowledge, revise associations and maintain the ability to search while the knowledge base evolves. Separate proposed deltas from committed revisions.

**Boundary.** Incremental does not mean costless or always local in hardware. Queries require consistent snapshots; invalidated bounds must be retired or recomputed. Deletion, rollback and maintenance are part of lifecycle cost.

**Contract.** [SPEC-004](../specs/SPEC-004-In-Place-Growth-and-Discoverability.md), GR0–GR2, and SPEC-001 snapshot semantics.

**Evidence and probe.** EX-001 and EX-002 report insertion changing candidate competition. TH-004; OQ-010, OQ-015. Compare incremental maintenance with strong adaptive indexing under insert/delete/drift workloads. Relay: CDE, WE-SIO, OCSRE.

### SC-009 — Individual discoverability learning

**Responsibility.** Allow a knowledge body to improve the conditions under which it is found, without necessarily modifying its represented knowledge or solver. Learn from missed discoveries, irrelevant offers and successful uses.

**Boundary.** A descriptor is not a truth certificate. Training feedback must not leak into held-out evaluation. More activation is not inherently better.

**Contract.** SPEC-004 discovery descriptors, growth proposals and validation lifecycle.

**Evidence and probe.** EX-004 reports improvement on five synthetic held-out tasks after a human-designed descriptor change, with a remaining miss. TH-007; OQ-011, OQ-013. Compare frozen and adaptive descriptors with chronological splits and identical feedback budgets. Relay: MET, DGML-IFL.

### SC-010 — Bidirectional discovery

**Responsibility.** Support both caller-initiated search and knowledge-initiated offers within an authorized task context. A knowledge body may signal relevance, then perform a local applicability check.

**Boundary.** An offer is not an Echo, and an Echo is not execution authority. Subscription scope, response budgets, provenance and silence must be governed. Proactive behavior does not imply consciousness.

**Evidence and probe.** SPEC-004 and EX-004 provide candidate semantics and a small event simulation. TH-007; OQ-013. Flood the system with irrelevant offers, test budget and permission enforcement, and compare against an equally adaptive pull-only baseline. Relay: MET, SBDI, multi-center CCC.

### SC-011 — Collective discoverability

**Responsibility.** Learn which knowledge bodies should be found together for similarity, complementarity, competition, dependency, contextual readiness or resource locality. Permit overlapping membership, splitting, merging and withdrawal.

**Boundary.** Co-activation does not establish causal dependence or independent corroboration. Grouping is not restricted to similarity clustering. Maintenance and duplicate suppression are charged.

**Evidence and probe.** Candidate policy in [EXT-003](../extensions/EXT-003-From-Individual-to-Collective-Discoverability.md); no learned-group benchmark. TH-008; OQ-012. Compare fixed, learned and absent groups under workload shift. Relay: MET, CDE, shared triggers, strategic competition.

### SC-012 — Anticipatory structural preparation

**Responsibility.** Improve future addressability, alignment, collective discovery, evidence computation, method retrieval or execution readiness before a specific future query requires it.

**Boundary.** Preparation is not evidence that a predicted event occurred. Include construction, validation, storage, unused preparation, expiry and maintenance costs. Compare against adaptive indexing, caching and prefetching.

**Evidence and probe.** [EXT-004](../extensions/EXT-004-Search-Structures-That-Prepare-for-the-Future.md) provides a candidate lifecycle and cost model. TH-009; OQ-014, OQ-015. Freeze preparation before a chronological test window and evaluate net value including workload shifts. Relay: MET, CDE, Function Tunnel readiness.

### SC-013 — Triple co-evolution and recursive method learning

**Responsibility.** Treat knowledge (K), search structure (S) and search method (M) as separately versioned but interacting growth objects. MET may learn better alignment, calling, grouping, stopping and preparation methods; MES may retrieve the methods and path slices used by MET.

**Boundary.** A policy cannot validate itself solely by its own ranking. Separate training, proposal, evaluation and commit. Bound recursive method search by budget and termination conditions. No autonomous MET learning has been demonstrated here.

**Evidence and probe.** [EXT-002](../extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md) proposes the architecture. TH-010; OQ-016, OQ-017. Ablate K, S and M updates individually and jointly, using equal optimization budgets. Relay: MET RP-001/002/003, CDE, DGML-IFL.

## 7. Transfer and biological research structures

### SC-014 — Shared trigger and function-tunnel relay

**Responsibility.** Reuse a bounded trigger kernel for action readiness and associative activation. Combine convergent triggering with divergent activation, optionally conditioned on subject state.

**Boundary.** Triggering opens computation; it does not establish its conclusion or authorize action. Reusing a hand-designed kernel does not establish learned transfer. Biological ancestry is a separate question.

**Evidence and probe.** EX-005 reports artificial-agent kernel reuse and rollback of an unhelpful association. TH-011; OQ-018. Compare learned transfer with scratch and matched-capacity controls, including negative transfer. Relay: Trigger CCC, Bi-Source CCC, FTN, Tunnel Switching, ISGFTR. See [EXT-001](../extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md).

### SC-015 — Domain-neutral kernel and adapters

**Responsibility.** Reuse call, echo, accumulation, coverage and growth interfaces across object, musical, scene and method IRs, while allowing domain-specific comparators and representations.

**Boundary.** Shared terminology is not evidence of portability. Measure adapter code, semantic exceptions, representation costs and required kernel modifications.

**Evidence and probe.** The examples motivate transfer but are not independent implementations of one conforming kernel. TH-012; OQ-019. Build two independent adapters against a frozen interface and record every necessary exception. Relay: SIF, UIERU, OCSRE, MET.

### SC-016 — Brain-inspired functional and evolutionary model

**Responsibility.** Use rapid recognition, selective activation, local plasticity and timely action preparation to motivate alternative computational constraints. Investigate whether shared danger triggers and associative retrieval have a functional or evolutionary relationship.

**Boundary.** This is not a neural implementation specification. The E0–E5 functional sequence in MES-006 is not a dated evolutionary lineage. Danger triggering, common ancestry, independent origins with later integration and functional analogy are competing explanations; foraging and navigation are alternative selection pressures.

**Evidence and probe.** CE-023–026, TH-013–016, OQ-020–023 remain biological hypotheses. Begin with specialist literature review and operational predictions that distinguish competing models. No neural or comparative biological dataset is supplied. Relay: SCI-CON and independent neuroscience research.

## 8. Composition and replacement boundaries

The minimal search path uses SC-001, SC-002 and SC-003 with explicit perspective IDs and synchronous execution. SC-004 governs optional calling organization; SC-005–007 improve localization and recognition. SC-008–013 add persistent adaptation. SC-014–016 investigate transfer and inspiration, not prerequisites for a working search kernel.

An optimized inverted index may implement SC-002; a sharded scorer may implement SC-003; an actor runtime may implement SC-004. Such substitutions are welcome if the semantic contract is preserved. See [BASELINES-AND-RELATED-WORK](BASELINES-AND-RELATED-WORK.md). Do not require a novel implementation merely to preserve a metaphor.

DBM-inspired design asks whether accumulated structures can compute locally, avoid unnecessary movement and grow under finite resources. These are questions to test, not a requirement to imitate an assumed neural topology. Measure physical locality independently from logical ownership.

## 9. Registry maintenance and evidence admission

```yaml
structure_id: SC-013
registry_revision: v0.1.0
responsibility: recursive discovery-method learning
claim_refs: [CE-020]
hypothesis_refs: [TH-010]
open_question_refs: [OQ-016, OQ-017]
evidence_refs: [E11]
evidence_status: [H]
implementation_revision: null
validation_record: null
proposed_delta: null
remaining_residuals: [autonomous learning not demonstrated]
relay_status: proposed
```

Keep identifiers stable. Split a structure by assigning new IDs and retaining a supersession mapping; never silently reuse an ID. Record failed experiments and narrowed scopes alongside positive evidence. A definition may remain useful even when a benefit hypothesis is rejected. Admit new evidence through the ledger rather than promoting a registry entry on the basis of a plausible narrative. A changed contract requires versioning, conformance checks and an explicit migration or fallback plan.

## 10. Collective Learning and next steps

Use [VALIDATION-ROADMAP](VALIDATION-ROADMAP.md) to select the smallest discriminating experiment and [OPEN-QUESTIONS](OPEN-QUESTIONS.md) to locate unresolved boundaries. A relay submission should identify the SC, CE and TH IDs affected, the replaced or extended interface, the comparator, resource costs, reproducible evidence and remaining residuals. Cross-project mappings in this registry are conceptual proposals; verify the original specifications before claiming interoperability.

The registry introduces sixteen structural addresses, not sixteen newly established discoveries. It has not executed new benchmarks or independently replicated the reported fixtures. Its purpose is to reduce the cost of locating, evaluating and improving research components.

> Let each structure become discoverable. Let its contract make it replaceable. Let its evidence make it testable. Let its residual make the next Relay possible.
