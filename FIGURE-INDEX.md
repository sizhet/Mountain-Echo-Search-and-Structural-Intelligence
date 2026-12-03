# MES-SI — Figure Index and Placement Guide

**Mountain-Echo Search and Structural Intelligence**  
*From Shared Triggering to Growing Discoverability Intelligence*  
Authors: Sizhe Tan & GPT-Obot | Version: v0.1.0  
Status: canonical figure plan; artwork acceptance pending

## 1. Purpose

The eight figures form a progressive visual explanation of MES-SI: from a familiar mountain-echo metaphor to associative localization, evidence computing, growing discoverability, triple co-evolution and a candidate evolutionary hypothesis. Each figure has a distinct responsibility. A general architecture overview is not a substitute for all eight.

This index is the canonical naming and placement contract, not a certification of the existing image drafts. Figures illustrate proposed mechanisms; the specifications govern implementation and the research ledger governs evidence. Brain-inspired illustrations must not be mistaken for anatomical diagrams or established biological mechanisms.

## 2. Canonical inventory

| ID | Canonical asset (under `figures/`) | Primary document | Status |
|---|---|---|---|
| F01 | `Fig-001-The-Mountain-Echo-Metaphor.png` | MES-001 | Artwork review required |
| F02 | `Fig-002-Vertical-IRs-and-Horizontal-Links.png` | MES-002 | Artwork review required |
| F03 | `Fig-003-Differential-Localization.png` | MES-003 | Artwork review required |
| F04 | `Fig-004-Individual-and-Group-Calling.png` | MES-003 | Artwork review required |
| F05 | `Fig-005-Echo-Accumulation-and-Early-Recognition.png` | MES-002 | Artwork review required |
| F06 | `Fig-006-When-Passive-Pieces-Come-Alive.png` | MES-004 | Artwork review required |
| F07 | `Fig-007-Triple-Co-Evolution.png` | MES-005 | Artwork review required |
| F08 | `Fig-008-From-Danger-Triggering-to-Search.png` | MES-006 | Artwork review required |

Paths below are intended repository paths, not claims that accepted PNG files already exist there. Insert the Markdown snippets only after the corresponding artwork passes review.

## 3. Figure specifications and insertion guidance

### F01 — The Mountain-Echo Metaphor

**Purpose:** introduce one-to-many recognition without requiring prior knowledge of SI.

**Composition:** a caller in a landscape sends perspective-specific calls toward mountains representing associative networks. Selected mountains return distinguishable echoes to candidate knowledge entities. Show an unresponsive region without implying a negative match. Include a small legend mapping caller, call, mountain and echo to query, observation, association and evidence response.

**Primary placement:** [MES-001](papers/MES-001-Why-Can-We-Recognize-So-Quickly.md), end of section 4, “Imagine calling into the mountains,” before the animal example. Secondary: README section 1; START-HERE opening.

**Caption:** A query selectively activates perspective-associated knowledge through calls and echoes. The mountain landscape is a computational metaphor, not a model of acoustic propagation or brain anatomy.

```markdown
![Figure 1 — A caller activates selected mountains and receives evidence-bearing echoes.](figures/Fig-001-The-Mountain-Echo-Metaphor.png)

*Figure 1. A query selectively activates perspective-associated knowledge through calls and echoes. Conceptual metaphor, not a biological mechanism.*
```

**Acceptance:** show selective activation rather than broadcasting to every stored object. Do not suggest that each mountain is necessarily a physical neuron, tree or single object.

### F02 — Vertical IRs and Horizontal Links

**Purpose:** make the core representation and associative localization structure explicit.

**Composition:** three example IR trees (fox, cat, dog) with vertical ownership edges; horizontal associations connect nodes with comparable perspectives, such as ear shape or tail shape. A query observation enters a value neighborhood and activates relevant nodes. Each node retains its owner; evidence is accumulated by candidate and query. Use distinct line styles for ownership and association. Show perspective identity separately from value alignment.

**Primary placement:** [MES-002](papers/MES-002-The-Mountain-Echo-Search-Skeleton.md), end of section 3, “Two intersecting structures.” Secondary: SPEC-001; README section 3; EX-001.

**Caption:** Vertical IR structures preserve knowledge ownership and internal relations, while horizontal perspective associations support selective cross-IR localization. Logical associations do not prescribe a physical network topology.

```markdown
![Figure 2 — Vertical knowledge trees intersect horizontal perspective associations.](figures/Fig-002-Vertical-IRs-and-Horizontal-Links.png)

*Figure 2. Vertical IR structures preserve ownership; horizontal perspective associations support selective cross-IR localization.*
```

**Acceptance:** avoid equating same perspective with same value; do not require a linear chain or claim that a separate inverted index is inherently inferior.

### F03 — Differential Localization

**Purpose:** show optional per-perspective localization and variable calling granularity.

**Composition:** a perspective entrance leads to a coarse partition, overlapping or branching value neighborhoods, and finer nodes. A control plane chooses COARSE, REFINE, WIDEN, BRANCH, SWITCH or STOP. Mark an optional MET alignment plugin and residual feedback. Distinguish a heuristic exclusion from a certified bound; show a widening route to recover missed candidates.

**Primary placement:** [MES-003](papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md), end of section 7, “Granularity is a decision, not a constant.” Secondary: SPEC-003; EXT-002.

**Caption:** Optional differential structures support adaptive coarse-to-fine localization. Refinement and widening are controlled by evidence, resource budgets and applicable guarantees; a learned alignment is not automatically an exact match.

```markdown
![Figure 3 — Adaptive localization with coarse and fine entrances, refinement and widening.](figures/Fig-003-Differential-Localization.png)

*Figure 3. Optional differential structures support adaptive localization under evidence, budget and guarantee constraints.*
```

**Acceptance:** coarse and fine stages are choices, not mandatory sequential stages; local alignment need not finish before global recognition. Avoid unqualified accuracy or complexity claims.

### F04 — Individual and Group Calling

**Purpose:** distinguish addressing, scheduling and echo policies.

**Composition:** four comparable panels with the same six target nodes: individual calls, parallel individual calls, a shared group address, and hierarchical group addresses. Use a separate strip for individual, filtered, grouped and hybrid echoes. Indicate internal propagation, deduplication and budget limits. If showing counts, label them as the EX-003 synthetic fixture: caller calls 6/6/1/1; internal propagation events 0/0/6/9; comparisons 6 in every complete mode. These are not latency measurements.

**Primary placement:** [MES-003](papers/MES-003-Calling-Echoing-Grouping-and-Granularity.md), after section 3, “Echoing is an independent design dimension.” Secondary: SPEC-002; EX-003; EXT-003.

**Caption:** Individual, parallel-individual, group and hierarchical calling are alternative addressing and scheduling organizations. Group addressing can compress caller operations without necessarily reducing total propagation or comparison work.

```markdown
![Figure 4 — Four calling organizations and independently selectable echo policies.](figures/Fig-004-Individual-and-Group-Calling.png)

*Figure 4. Calling organization and echo policy are independent design dimensions; fewer caller operations do not guarantee less total work.*
```

**Acceptance:** parallel execution is a scheduling property; group calling is an addressing property. Do not claim the brain uses any particular mode.

### F05 — Echo Accumulation and Early Recognition

**Purpose:** show local evidence accumulation and the decision boundary between recognition and active waiting.

**Composition:** asynchronous echoes from perspective nodes enter candidate-local accumulators keyed by query and observation. Distinguish positive, negative, unknown and conflicting evidence; display score and coverage separately. A competition controller chooses refine, wait, stop or abstain. Include unseen candidates and outstanding evidence in the stopping boundary. A result contains provenance, decision status and residuals.

**Primary placement:** [MES-002](papers/MES-002-The-Mountain-Echo-Search-Skeleton.md), after section 6, “A minimal computational contract.” Secondary: MES-003 section 9; SPEC-001; SPEC-003; EX-002.

**Caption:** Candidate-local accumulators integrate deduplicated evidence while recognition competes with further exploration. Early stopping requires an appropriate decision policy and, for exact results, valid bounds on remaining and unseen competitors.

```markdown
![Figure 5 — Candidate-local evidence accumulation, competition and bounded stopping.](figures/Fig-005-Echo-Accumulation-and-Early-Recognition.png)

*Figure 5. Local evidence accumulation supports competition, active waiting and bounded stopping without treating missing evidence as negative evidence.*
```

**Acceptance:** do not depict a central accumulator as the only implementation; do not equate first response with correct recognition. Asynchronous execution is optional beyond the synchronous K0 reference profile.

### F06 — When Passive Pieces Come Alive

**Purpose:** explain growing discoverability and bidirectional discovery through the chess-piece metaphor.

**Composition:** six conceptual levels: L0 Passive, L1 Addressable, L2 Responsive, L3 Adaptive, L4 Proactive, L5 Anticipatory. Show both algorithm-to-knowledge calls and knowledge-to-algorithm discovery signals. Add a small collective grouping example and a governance boundary for validation, budgets and expiry.

**Primary placement:** [MES-004](papers/MES-004-When-Passive-Pieces-Come-Alive.md), end of section 3, “Six levels of computational participation.” Secondary: README section 5; SPEC-004; EX-004; EXT-003.

**Caption:** Knowledge entities may progress from passive storage toward responsive, adaptive, proactive and anticipatory participation. These are conceptual capabilities, not consciousness claims or a mandatory developmental sequence.

```markdown
![Figure 6 — Six conceptual levels of discoverability and bidirectional discovery.](figures/Fig-006-When-Passive-Pieces-Come-Alive.png)

*Figure 6. Knowledge can participate in improving its own discoverability, subject to explicit validation and resource constraints.*
```

**Acceptance:** a discovery signal is an offer, not evidence or authorization to execute a method. Active knowledge is a computational role, not an assertion of sentience.

### F07 — Triple Co-Evolution

**Purpose:** present the central growing-search research hypothesis.

**Composition:** three distinct vertices: Knowledge (K), Search Structure (S), Search Method (M). Directed feedback connects each to the others through experience, evidence, residuals and validated deltas. Include a small preparation loop: propose, evaluate, commit or reject, review future use, retire if unhelpful. MET may propose method changes; CDE may govern constrained deltas. Show the validation gate before persistent updates.

**Primary placement:** [MES-005](papers/MES-005-Growing-Search-Intelligence.md), end of section 2, “Three kinds of growth.” Secondary: README section 6; EXT-002; EXT-004; SPEC-004.

**Caption:** Knowledge, search structures and search methods may co-evolve through evidence and residual-driven updates. Anticipatory preparation is evaluated against future realized utility and its full lifecycle cost.

```markdown
![Figure 7 — Knowledge, search structure and search method co-evolution.](figures/Fig-007-Triple-Co-Evolution.png)

*Figure 7. Three growth dimensions interact through evidence, residuals and validated structural deltas.*
```

**Acceptance:** show rejection and retirement, not inevitable improvement. No future observation is available as present evidence. Cross-framework integrations are candidate interfaces.

### F08 — From Danger Triggering to Search

**Purpose:** preserve the brain-inspired evolutionary question while separating functional analogy from historical evidence.

**Composition:** convergent triggering (multiple cues to a shared readiness state) alongside divergent activation (one cue to multiple candidate memories or actions). Below, a dashed hypothetical functional ladder: direct danger trigger, shared trigger, contextual network, associative memory activation, generalized MES, growing discoverability. Include alternative explanations: common ancestry, independent emergence and later integration, functional analogy without common mechanism. Label the entire ladder “Hypothesis — not an established evolutionary timeline.”

**Primary placement:** [MES-006](papers/MES-006-From-Danger-Triggering-to-Generalized-Search.md), end of section 6, “A functional evolutionary ladder — not a historical timeline.” Secondary: EXT-001; EX-005; README section 7.

**Caption:** Shared danger triggering and generalized associative search may share functional motifs. The illustrated progression is a candidate evolutionary hypothesis, not a demonstrated historical sequence; alternative explanations remain open.

```markdown
![Figure 8 — Convergent danger triggering, divergent activation and a hypothetical functional progression.](figures/Fig-008-From-Danger-Triggering-to-Search.png)

*Figure 8. A proposed functional relationship between convergent triggering and divergent associative activation. This is a conceptual diagram, not a reconstruction of biological ancestry.*
*Hypothesized Functional Evolution — Not Established Biological History.*
```

**Acceptance:** distinguish readiness from identity recognition; do not imply danger is the only evolutionary driver. No dates, anatomical pathways or phylogenetic claims without independent evidence.

## 4. Root and release placement

For root files, remove the `../` prefix from the image path. For example:

```markdown
![MES-SI triple co-evolution](figures/Fig-007-Triple-Co-Evolution.png)
```

For papers, specs, examples, extensions, research and release Markdown files, use `../figures/`. For the ResearchGate PDF, embed the accepted artwork rather than relying on relative links. Recommended overview sequence: F01, F02, F06, F07, F08, with F03–F05 as technical detail when space permits. Preserve existing Mermaid diagrams where they convey complementary logic.

## 5. Research traceability

| Figure | Structural claims | Primary verification entry |
|---|---|---|
| F01 | SC-001, SC-002 | EX-001; TH-001 |
| F02 | SC-001–003 | SPEC-001; EX-001 |
| F03 | SC-005, SC-007 | SPEC-003; TH-005, TH-006 |
| F04 | SC-004, SC-011 | SPEC-002; EX-003; TH-008 |
| F05 | SC-003, SC-006 | SPEC-001, SPEC-003; TH-002, TH-003 |
| F06 | SC-008–012 | SPEC-004; EX-004; TH-007–009 |
| F07 | SC-012, SC-013 | EXT-002, EXT-004; TH-009, TH-010 |
| F08 | SC-014–016 | EX-005; TH-011, TH-013–016 |

See [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) and [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md). These links identify verification targets, not completed validations.

## 6. Artwork acceptance and release checklist

- [ ] Exactly eight canonical PNG assets, one per distinct figure responsibility.
- [ ] Correct expansion: Mountain-Echo Search and Structural Intelligence (MES-SI).
- [ ] English labels readable at normal GitHub viewing size; consistent typography, colors and legends.
- [ ] Ownership, association, call, echo, evidence and growth flows distinguishable without relying on color alone.
- [ ] No unsupported performance, novelty, consciousness or biological claims.
- [ ] Each PNG strictly below 300,000 bytes (repository size target); inspect legibility after compression.
- [ ] Exact case-sensitive filenames and working relative links in the assembled repository.
- [ ] Captions and meaningful alt text retained; provenance and any AI-assisted artwork recorded.
- [ ] PDF figures readable at final page size.

Existing generated drafts include overlapping architecture and co-evolution illustrations and inconsistent acronym expansions. They are candidate artwork, not a verified eight-figure set. Review and reuse only matching drafts; redraw missing or misleading topics. Do not rename an unrelated image simply to fill a numbered slot. This document does not modify, compress or certify any image files.

## 7. Collective Learning and figure evolution

Figures are relayable research objects. A contributor may propose a corrected diagram, a stronger counterexample, a clearer representation of a specification, or a new visualization of measured evidence. Record the figure ID, revision, changed semantics, supporting source and remaining residual. Keep stable filenames for compatible revisions; update captions and cross-references if semantics change.

> Make the structure visible. Make its boundaries explicit. Make the evidence traceable. Make the next Relay possible.
