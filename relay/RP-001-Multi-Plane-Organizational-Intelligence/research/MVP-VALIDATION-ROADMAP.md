# MPOI — MVP Validation Roadmap

**Relay Piece:** RP-001 — Beyond Mountain-Echo Search: Multi-Plane Organizational Intelligence  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 — proposed research roadmap  
**Status:** Reference fixtures available; integrated implementation and acceptance pending  
**License:** Apache-2.0, inherited from the parent repository

## 1. Purpose and resource boundary

The objective is to establish minimum viable intelligence, not to maximize the size of the architecture. Each increment must expose a computational capability, a reproducible observation, and a boundary beyond which its benefit is not established. A single researcher working with AI should be able to stop after any accepted increment and leave a useful relay asset.

The roadmap operationalizes [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md). The four specifications remain normative for their respective proposed profiles. This roadmap is non-normative; its implementation choices and budgets are recommendations, not additional conformance requirements.

Conformance precedes runtime comparison. An implementation that produces a fast but semantically different result is not an optimization of the original task. An implementation that passes a synthetic fixture has not thereby established general performance or autonomous discovery.

## 2. Starting evidence and baseline correction

Seven reference programs are described in EX-001–005 and EXT-003–004. The evidence ledger records their prior execution. Their scope is finite, synthetic, and controlled. They are inputs to T0, not substitutes for an integrated implementation.

| Asset | Capability to preserve | Missing validation |
|---|---|---|
| EX-001 | Fourier representation and reconstruction | Controlled accessibility comparison |
| EX-002 | Equivalent chain, group and tree recognition | Physical costs, updates and coverage at scale |
| EX-003 | Conditional external-evidence comparison and relay | Calibration, dependence and realistic evidence |
| EX-004 | Path-based method retrieval | Held-out execution and transfer |
| EX-005 | Workload-sensitive plane selection | Strong static and adaptive baselines |
| EXT-003 | Discriminating probes | Unknown and interacting causes |
| EXT-004 | Coordinated delta validation | Integrated governance and concurrent publication |

### 2.1 Mandatory negative control: EX-005

Retain the original fixture and its assumptions. The four phases have query/update counts (100,0), (100,10), (100,100), (0,2000). The modeled query/update costs for SCAN, GROUP and TOP are respectively (64,0), (16,2), (1,64) WU. A new indexed organization costs 64 WU to build and 4 WU to transition; the adaptive policy charges a 2,000 WU probe allowance in each phase. The following totals use the original accounting convention, without mandatory final retirement.

| Policy | Modeled total WU |
|---|---:|
| Always SCAN | 19,200 |
| Always GROUP | 9,088 |
| Always TOP | 135,408 |
| Original adaptive TOP → TOP → GROUP → SCAN | 10,780 |

The adaptive policy saves 43.85% against SCAN but costs 18.62% more than GROUP. The latter is a retrospective fixed-policy comparator, not a claim that a deployable policy knew the future. Report both. Add a frozen policy selected on training traces, an online adaptive-index baseline with the same information, and an offline hindsight oracle clearly labeled as such. Record actual probe consumption separately from reserved budget; do not silently replace the original accounting. If retirement is required, charge it consistently to all applicable policies.

The desired result is a correct decision including NO_CHANGE, not a guaranteed adaptive win. Before promoting EV-09, append this correction to the example and evidence ledger with a revision record. This roadmap does not modify either source file.

## 3. Proposed implementation boundary

Use a small Python reference implementation, immutable records, a deterministic in-memory store, and a test runner. Prefer standard-library components; NumPy is optional for the Fourier adapter. Use explicit adapters for native operations and plane algorithms. Avoid a database server, distributed agents, GPU dependency, LLM service, or graphical interface until a measured residual justifies one.

A possible implementation layout, not an assertion that these files exist:

```text
mvp/
  kernel/          # identity, snapshots, execution, evidence
  planes/          # scan, group, tree, transform, external adapter
  relay/           # comparison, residual, envelope, receipt
  evolution/       # proposal, trial, validation, publication
  fixtures/        # deterministic and injected-fault workloads
  tests/           # specification check mapping
  benchmarks/      # matched baselines and workload manifests
  results/         # immutable run records and raw observations
```

Keep native state authority separate from projection and plane state. A plane may propose a change but cannot silently mutate native objects. Freeze snapshots during execution. Version algorithms, metrics, evidence, policies and membership. Reuse the records in SPEC-001–004 instead of inventing a parallel contract.

## 4. Staged implementation and acceptance

| Stage | Minimum deliverable | Exit gate | Hypotheses |
|---|---|---|---|
| T0 | Reproduction harness and corrected cost ledger | Reference assertions reproduced or discrepancies recorded | Preparation |
| T1 / K0 | Static kernel and two alternative organizations | Applicable SPEC-001/002 checks pass | H-001–003 prerequisites |
| T2 / K0 | Matched static benchmarks | Scoped results and full cost ledger | H-001–004 |
| T3 / K1 | Aligned residual and bounded relay | Applicable SPEC-003 checks pass; fault tests | H-005–006 |
| T4 / K2 | Finite proposal and governed evolution | Applicable SPEC-004 checks pass; negative controls | H-007–009 |
| T5 | Held-out domain and replication package | Reuse and transfer results, including failures | H-010 and transfer |

A gate has three distinct outcomes: PASS, FAIL, or BLOCKED. A blocked stage must identify the missing dependency, budget or evidence. A failed benefit hypothesis does not necessarily invalidate a conformant kernel. It does prevent promotion of the corresponding benefit claim.

### 4.1 T0 — reproducibility first

Extract the reference programs without altering their semantics. Record source revision or content hash, interpreter and dependency versions, command, stdout, stderr and exit status. Preserve original assertions and add independent oracle checks where feasible. Verify EX-005 arithmetic separately from its policy code. If a reference program fails, archive the failure and propose a repair in a separate revision.

Deliver a manifest linking EV-05–EV-11 to run artifacts. No new architecture is required. Exit when every reference program has a reproducible outcome and discrepancies have an explicit disposition; do not mark a failing program as reproduced successfully merely because it ran.

### 4.2 T1 — K0 static kernel

Start with the MES recognition fixture: immutable object references, typed perspectives, a native comparator, and a fixed snapshot. Implement exhaustive scan as the oracle, then group and differential-tree routing as alternative planes. Keep comparator, observation set, weights and candidate semantics fixed. Add a Fourier adapter as a distinct representation case after the first fixture passes.

Implement registration, resolution, projection, execution and evidence emission as specified. Exercise membership resolution and native invocation, including unsupported capabilities. Test duplicate identifiers, stale projections, invalid revisions, budget exhaustion, partial coverage and missing evidence. A group address is a routing mechanism, not a proof of match. Unknown and silence are not negative evidence.

Exit with deterministic exact-result agreement for exact tasks, declared approximation and coverage for approximate tasks, no unauthorized writes, and explicit leftovers on partial execution. Track SPEC-001 and SPEC-002 separately. Do not claim the complete K0 profile until every mandatory applicable check is implemented and passes.

### 4.3 T2 — static controlled benchmarks

Compare against optimized conventional inverted indexing, scan and an appropriate metric or tree index, not merely a deliberately weak loop. For Fourier tasks compare against a conventional FFT-based implementation with the same information. A known transform is not itself evidence of architectural novelty.

Vary population size, perspective count, selectivity, skew, update rate and query repetition. Use a small pilot grid (e.g. 32, 256, 2,048 objects) before expanding. Record native comparisons, membership visits, routing operations, build and update work, peak memory, elapsed time and coverage. Measure wall time independently from abstract work units. Use repeated runs and report environment, variability and warm-up policy.

Test replacement of one routing algorithm while holding native contracts constant. Measure changed adapters, regression failures and maintenance work. If the conventional index matches or exceeds MPOI, retain the result and localize any remaining benefit to governance, reuse or another measured dimension. Do not change the task after observing the result.

### 4.4 T3 — K1 cross-plane intelligence

Add typed evidence, comparison decisions, residuals and relay envelopes using SPEC-003. First inject a stale membership fault in the MES fixture. Compare passive discrepancy reporting with bounded active probes. Include unknown and combined causes, not only the four pre-enumerated explanations in EXT-003.

Then use EX-003 as a synthetic external-evidence adapter. Require explicit metric, horizon, units, conditioning and dependence assessment before numerical comparison. Test NOT_COMPARABLE and CONDITIONALLY_COMPARABLE cases. The same observations must be available to the direct-orchestration baseline. A market-implied estimate is not a verified default probability; a conditional guarantee calculation is not causal proof.

Test duplicate delivery, replay, incompatible payload, stale snapshots, cycle rejection, exhausted budget, missing receipt and partial downstream execution. Relay may propose deltas but cannot authorize publication. Exit with reproducible provenance, bounded execution, idempotent effects where required, and correct refusal of invalid comparisons. Evaluate localization accuracy, false exclusion, unresolved causes, probe cost and downstream result agreement.

### 4.5 T4 — K2 discovery and constrained evolution

Begin with a deterministic finite proposal library, not an autonomous agent. Use EX-005 and EXT-004. Candidate operators include CREATE, REORGANIZE, REPLACE_ALGORITHM, SPLIT, MERGE, REWIRE_RELAY, RETIRE and RESTORE, implemented incrementally according to SPEC-004. NO_CHANGE is a policy decision, not an additional normative delta kind.

Implement isolated trials, expected state revision, shared root budget, validation reports and authorized publication. Check all six governance gates: descriptor/authority, semantics, evidence integrity, resource feasibility, comparative utility and dependency/recovery. Failed trials consume budget and retain evidence. Recovery creates a new revision; it does not erase history.

Test coordinated bundles whose intermediate states cannot be published, path-sensitive state folding, scoped NoSubtree pruning, repeated-delta rejection and finite termination. A failed individual delta is not sufficient evidence to prune every descendant. Start with synchronous revision checks; label real concurrent atomic publication as unverified until tested with competing writers and failure injection.

For MET, separate three milestones: selecting a supplied plane, composing supplied operators, and proposing a structure outside the initial candidate library. Only the first is needed for the initial K2 pilot. Use held-out workloads, fixed candidate budgets, random or heuristic proposal baselines, and a frozen policy. Measure proposal quality, cost, rejection rate and realized benefit after maintenance. Require no-change and retirement tests. If learned proposals do not improve over heuristics, retain the simpler policy.

### 4.6 T5 — transfer and independent relay

Freeze the accepted kernel and test a held-out domain, for example resource-conflict scheduling if recognition and signal analysis were used during development. Predeclare the task and acceptance conditions. Record which contracts remain unchanged, which adapters are needed, and which semantic requirements cannot be represented without revision.

Compare with a competent domain-specific implementation. Evaluate correctness, adapter effort, reused tests, total cost and failure cases. Method retrieval success alone is insufficient: execute transferred methods and evaluate task outcomes under their prerequisites. Release the reproduction package for independent review; an invitation is not evidence of completed independent replication.

## 5. Conformance and traceability

| Specification | Proposed checks | Main stage |
|---|---:|---|
| SPEC-001 — Organizational Plane Kernel | 24 | T1 |
| SPEC-002 — Native Object and Plane Interfaces | 26 | T1 |
| SPEC-003 — Cross-Plane Evidence, Residual and Relay | 30 | T3 |
| SPEC-004 — Plane Discovery and Constrained Evolution | 32 | T4 |
| Total | 112 | Pending integrated verification |

Use the original check identifiers in a machine-readable manifest. For each check record applicable profile, requirement reference, test path, expected outcome, observed outcome, run reference and status. NOT_RUN, BLOCKED and NOT_APPLICABLE are distinct from PASS; non-applicability requires a reason consistent with the profile. A reference fixture assertion must not be counted as a specification check without explicit mapping and sufficient coverage. Re-run earlier mandatory checks after every interface or lifecycle change.

## 6. Measurement and decision discipline

Use the hypothesis registry's proposed thresholds as pilot planning targets, not guaranteed outcomes. Freeze confirmatory thresholds and sampling plans before evaluating held-out data. Pair comparisons on identical tasks, information, quality constraints and budgets. Separate training, tuning and evaluation traces. Report effect sizes and uncertainty; do not interpret a small pilot as proof of a general effect.

Maintain a cost vector for build, query, update, probe, relay, validation, switching, retirement, memory and communication. Aggregate only compatible units under declared weights. For resource-constrained trials, report both consumed and reserved budget. Include failed probes and rejected proposals. Compare against the strongest applicable baseline as well as the simplest oracle.

For an adaptive policy report regret against the best fixed policy in hindsight, alongside an online baseline with equal information. The hindsight comparator is diagnostic, not a deployable competitor. Report quality and coverage separately from cost. A cheaper partial answer must not be scored as an equivalent exact answer.

## 7. Resource allocation and stopping policy

The following is a proposed effort envelope in focused researcher sessions, not a schedule commitment or estimate of full implementation effort.

| Increment | Initial session cap | Stop or extend decision |
|---|---:|---|
| T0 | 1–2 | Resolve reproduction discrepancies first |
| T1 | 3–5 | Extend only for essential contract failures |
| T2 | 2–3 | Retain negative results; avoid scale without signal |
| T3 | 3–5 | Require a useful residual/relay fixture |
| T4 | 4–6 | Start with finite selection; defer autonomous generation |
| T5 | 2–3 | One held-out domain before broader expansion |

These caps govern initial pilots only; full conformance may require substantially more work. At each cap, publish a checkpoint and choose STOP, REPAIR, EXTEND or RELAY. A failed hypothesis can be a successful research deliverable. Stop when no affordable discriminating probe remains, when a baseline dominates within the tested scope, or when a missing capability requires a separate specialist contribution. Preserve the remaining budget and unresolved questions.

## 8. Run record and evidence promotion

A proposed non-normative `MVPValidationRecord`:

```text
MVPValidationRecord(
    run_id, stage, profile, source_revision, environment_ref,
    specification_check_refs, claim_refs, hypothesis_refs,
    residual_refs, workload_ref, split_ref, seed_refs,
    baseline_refs, policy_ref, snapshot_refs,
    budget_reserved, budget_consumed, raw_artifact_refs,
    correctness_results, coverage_results, cost_vector,
    uncertainty, counterexample_refs, gate_decision,
    decision_rationale, explicit_leftovers, next_relay
)
```

Archive raw results before summarizing them. Preserve evidence lineage and dependence. Promote claims only within the scope of the corresponding experiment; record contradictory results without overwriting earlier evidence. Update the evidence ledger and residual registry with revision history. No performance, biological or autonomous-discovery claim is promoted merely by adopting this roadmap.

## 9. Relay packages and handoff

| Package | First useful deliverable | Related residuals |
|---|---|---|
| RP-A | Identity, snapshot and interface test manifest | OR-001–004 |
| RP-B | Matched routing and coverage benchmark | OR-005–007 |
| RP-C | Alignment, probe and relay fault suite | OR-008–013 |
| RP-D | Held-out method and proposal comparison | OR-014–015, OR-021 |
| RP-E | Lifecycle ledger and coordinated delta suite | OR-016–020 |
| RP-F | Domain adapter and reproducibility package | OR-022–024 |

Each handoff should contain the smallest runnable example, expected contract, baseline, observed failure or gain, cost, reproduction instructions and explicit leftovers. Brain-inspired investigations remain a separate track; no neural implementation is required to validate the computational kernel. Biological correspondence requires independent empirical evidence.

## 10. Immediate next action and navigation

The recommended first engineering action is T0 followed by a single K0 recognition slice. Correct the EX-005 baseline ledger before using it as evidence for adaptive superiority. Defer K1 and K2 infrastructure until the static contract is demonstrably useful. Do not begin by implementing every plane type or every possible delta.

- [Core Relay Piece](../RP-001-Beyond-Mountain-Echo-Search.md)
- [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md)
- [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md)
- [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md)
- [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md)
- [EX-005](../examples/EX-005-Discovering-and-Evolving-a-New-Organizational-Plane.md)
- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)

**Closing principle:** Build the smallest structure that can expose a meaningful intelligence delta. Validate it against the strongest affordable alternative. Preserve the evidence, the counterexample, and the path that makes the next relay possible.
