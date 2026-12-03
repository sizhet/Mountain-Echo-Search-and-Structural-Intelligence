# MES-SI Research Relay

**Mountain-Echo Search and Structural Intelligence**  
*From Shared Triggering to Growing Discoverability Intelligence*

Baseline: v0.1.0 | License: Apache-2.0

## 1. Purpose

This directory is the entry point for incremental research on Mountain-Echo Search and Structural Intelligence (MES-SI). The initial release establishes a specification-first computational framework, not a finished search engine or an established biological model.

A Relay Piece may contribute a small, independently inspectable improvement without requiring agreement with the entire framework. Preserve useful discoveries, failed experiments, counterexamples, unresolved residuals, and the conditions under which a method works.

> Make knowledge easier to find. Let knowledge learn how to be found. Let search intelligence grow with knowledge.

## 2. Start from the baseline

- [Repository introduction](../README.md)
- [Reader guide](../START-HERE.md)
- [Contents](../CONTENTS.md)
- [Relay invitation](../RELAY-INVITATION.md)
- [Future directions](../FUTURE-DIRECTIONS.md)
- [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [Open questions](../research/OPEN-QUESTIONS.md)
- [Validation roadmap](../research/VALIDATION-ROADMAP.md)
- [Structural claims registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md)

## 3. Candidate relay directions

These are invitations, not completed or assigned Relay Pieces. Identifiers should be allocated when a contribution is actually established.

| Direction | First useful contribution | Boundary |
|---|---|---|
| Perspective localization | Compare direct addressing, buckets and differential localization under matched retrieval semantics | Include address discovery and maintenance costs |
| Shared and group calling | Compare individual, parallel individual, group and hierarchical group addressing | Group addressing is not merely parallel execution; membership is not match evidence |
| Local echo accumulation | Compare candidate-local aggregation with optimized inverted-index and sharded baselines | Count communication, deduplication and coordination |
| Early recognition | Test asynchronous evidence, competitor bounds and active waiting | A score threshold alone does not certify a winner |
| Individual discoverability | Learn or revise discovery descriptors using residuals and held-out queries | Separate proposals from validated changes |
| Collective discoverability | Test dynamic, overlapping associations among complementary knowledge pieces | Avoid double-counting correlated evidence |
| Anticipatory preparation | Measure amortized benefit of preparing for future queries | Include construction, maintenance, expiry and opportunity costs |
| Method learning | Learn alignment, calling, localization and evidence-computation methods | Compare against fixed methods and adaptive conventional retrieval |
| Triple co-evolution | Compare isolated and joint changes to knowledge, structure and method | Require ablations, versioning and rollback |
| Brain-inspired triggering | Investigate functional analogues of danger triggering and associative activation | Biological origin remains an independent hypothesis |

See [Future directions](../FUTURE-DIRECTIONS.md) for the detailed research agenda.

## 4. Relay Piece organization paradigm

Each substantial contribution should be self-contained. Use the following suggested layout, omitting directories that are not needed. This is a proposed convention, not a list of existing files.

###Repository organizatio

```text
Mountain-Echo-Search-and-Structural-Intelligence/
├── README.md
...
│
├── relay/        # Incremental Relay Pieces
│   ├── README.md
│   └── RP-001-Multi-Plane-Organizational-Intelligence
│         ├── README.md
│         ├── examples/     # Five synthetic teaching labs
│         ├── specs/        # Four proposed interface contracts
│         ├── extensions/   # Four candidate research relays
│         ├── research/     # Four research governance documents
│         └── figures/      # Four canonical illustrations
│
└── release/      # Release notes and ResearchGate materials
```

The local README identifies the baseline revision, research question, contribution, reading order, dependencies and validation status. Small contributions may use a single Markdown document instead. Do not create empty files merely to satisfy the layout.

Use stable identifiers, descriptive filenames, relative links, and explicit references to affected MES-SI specifications. Keep the baseline intact unless an intentional, reviewed baseline revision is required.

## 5. Minimal relay record

```yaml
relay_id: pending
baseline_version: 0.1.0
baseline_revision: pending
status: proposed
research_question: ""
parent_claims: []
parent_hypotheses: []
affected_specs: []
structural_delta: ""
comparison_baselines: []
evidence_artifacts: []
validation_status: not_run
resource_budget: ""
known_limitations: []
open_residuals: []
next_relay: ""
```

Replace placeholders with actual information. Record authorship and provenance in the contribution itself. A proposal, executable fixture, replicated experiment and biological observation have different evidentiary roles; do not collapse them into one status.

## 6. Spec-first relay workflow

1. **Locate:** identify a bounded residual, claim or opportunity.
2. **Specify:** define the proposed delta, interfaces, invariants and failure conditions.
3. **Compare:** select strong baselines with equivalent task semantics and quality targets.
4. **Probe:** run the smallest discriminating experiment; retain negative results.
5. **Validate:** check conformance, provenance, resource costs and held-out behavior before promoting changes.
6. **Relay:** preserve evidence, limitations, counterexamples and the next actionable question.

Conformance Before Runtime means checking the intended contract before interpreting runtime results. Runtime conformance and empirical performance still require execution and measurement. A successful fixture does not establish general superiority.

## 7. Interfaces with the SI research family

MES-SI offers candidate interfaces rather than mandatory dependencies:

- **SIF:** perspective-triggered associative localization as a candidate localization mechanism.
- **CDE:** constrained exploration and reversible deltas after candidate activation.
- **WE-SIO / OCSRE:** object-native representation and in-place evidence computation.
- **SP-READTI:** competitive recognition, residual localization and active waiting.
- **MET / DGML-IFL:** method discovery, alignment learning, iterative falsification and localization.
- **Shared Triggering / Function Tunnel Network:** functional relay from triggering to selective activation.
- **UIERU:** preservation and transfer of validated structural improvements.

See [shared triggering extension](../extensions/EXT-001-Shared-Triggering-and-Function-Tunnel-Relay.md) and [method learning extension](../extensions/EXT-002-Mountain-Echo-Search-for-Method-Learning.md). These interfaces are research proposals, not claims of implemented interoperability.

## 8. Brain-inspired thinking and DBM

Use brain functions and constraints to expand the computational design space beyond habitual centralized control, passive records, explicit addressing and unnecessary data movement. Explore selective activation, local computation, asynchronous evidence, incremental growth and timely response. Treat these as design opportunities, not proof that the brain implements MES-SI data structures.

Keep the engineering and biological evidence tracks separate. The proposed transition from danger triggering to generalized search is a candidate evolutionary hypothesis, not an established timeline. Alternative origins and mechanisms remain open.

## 9. Acceptance and governance

A useful Relay Piece need not report a positive result. It should make its question, delta, evidence and limits inspectable. Preserve query snapshots, method versions, evidence provenance and reproducible experiment settings where applicable. Distinguish unknown evidence from negative evidence, and proposed growth from committed growth. Record budget exhaustion, failures and unresolved competitors explicitly.

For persistent structural changes, include validation, dependency invalidation, rollback and lifecycle costs. Anticipatory preparation must not be treated as evidence of future events or authorization to execute future actions.

When a relay changes a baseline claim, update the relevant research registry and changelog through a reviewed revision. Preserve the original claim and its falsification history. Keep illustrations aligned with the actual specification and their captions; use the [figure index](../FIGURE-INDEX.md) for baseline figure references.

## 10. Relay registry

No numbered Relay Piece is registered in this initial index. The directions above are open invitations.

| Relay ID | Title | Baseline | Status | Evidence / residual |
|---|---|---|---|---|
| — | Open for contributions | v0.1.0 | Unassigned | See research agenda |

Add a row with a relative link when a Relay Piece is created. Use explicit statuses such as proposed, fixture-tested, experimentally evaluated, falsified, superseded or archived, with supporting evidence.

## 11. Collective Learning

A better association, a cheaper call, a counterexample to early recognition, or a method that learns to be found can each be a meaningful contribution. The objective is not to defend the first MES-SI implementation, but to improve the structures through which knowledge and search intelligence discover and transform one another.

**Let every relay return evidence, expose residuals, and prepare the next useful computation.**
