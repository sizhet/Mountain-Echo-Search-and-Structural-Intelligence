# SPEC-001 — Organizational Plane Kernel

**Project:** MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0 (proposed)  
**Status:** Specification-first research contract; implementation and conformance pending  
**License:** Apache-2.0, inherited from MES-SI

## 1. Purpose and scope

This specification operationalizes the organizational-plane abstraction introduced in [RP-001](../RP-001-Beyond-Mountain-Echo-Search.md). It defines a minimal kernel in which a population of native objects can participate in multiple independently organized computational planes without surrendering authoritative identity or native computational semantics.

The kernel is not a universal search algorithm. It is a contract for registering, representing, executing and observing heterogeneous computational organizations. Fourier analysis, perspective-triggered associative search and external credit-market evidence are motivating cases, not equivalent mathematical operations.

The primary design principle is **Semantic Coupling, Algorithmic Decoupling**. The first engineering milestone is **Conformance Before Runtime Optimization**.

MUST, SHOULD and MAY denote required, recommended and optional behavior within a declared conformance profile. This is a proposed specification, not a certification of an existing implementation.

### 1.1 Responsibilities and exclusions

SPEC-001 owns plane identity, descriptors, execution contracts, snapshots, typed outputs and resource accounting. SPEC-002 owns detailed native-object projection, registration, activation and lifecycle interfaces. SPEC-003 owns semantic comparison, evidence alignment, residual formation and relay. SPEC-004 owns discovery, validation, publication, replacement and retirement of organizational structures.

Autonomous plane discovery, distributed consensus, neural simulation, real financial prediction and superior performance are not prerequisites for the minimal kernel. A single-process reference implementation is acceptable.

## 2. Organizational model

![Multi-plane organizational architecture](../figures/Fig-001-Multi-Plane-Organizational-Architecture.png)

*Figure 1. Planned conceptual illustration: native objects, heterogeneous organizational planes, and explicit interfaces. Logical organization does not imply physical placement.*

Let O be a versioned native-object population and P0 its native organization. Additional planes P1 ... Pn may organize subsets, overlapping subsets, components, derived entities or external observations associated with O. P0 is a conceptual designation, not a reserved implementation identifier.

A plane is represented by the eight-component descriptor:

$$P_i=\langle V_i,R_i,T_i,A_i,M_i,I_i,E_i,G_i\rangle.$$

| Component | Required declaration | Examples |
|---|---|---|
| V — View | Scope, membership and projection semantics | Object references, frequency coefficients, issuer mapping |
| R — Relations | Relation schemas or explicit absence | Same-perspective association, guarantee dependency |
| T — Topology | Logical organization and access semantics | Chain, group, tree, graph, coefficient array |
| A — Algorithms | Versioned operations and preconditions | DFT, neighborhood traversal, scenario calculation |
| M — Metrics | Output meaning, units and uncertainty semantics | Amplitude, match score, conditional probability |
| I — Interfaces | Supported operations and boundary contracts | Project, execute, call, echo, relay |
| E — Evidence | Source and derivation policies | Native observations, derived coefficients, market observations |
| G — Governance | Revision, authority, budget and lifecycle policies | Snapshot binding, validation, retirement |

Every component MUST be declared. A component without applicable functionality MUST explicitly declare NOT_APPLICABLE and a reason; this is not permission to omit identity, execution semantics, provenance or governance. An empty relation set is distinct from an unknown relation set.

A plane is a logical organization, not necessarily a geometric dimension, a separate database, an orthogonal basis or a physical layer. Its implementation MAY share storage or execution infrastructure with other planes.

### 2.1 Plane origins

| Origin | Definition | Boundary |
|---|---|---|
| DERIVED | Reorganization or transformation of existing observations | Does not create independent observations |
| EXTERNAL_EVIDENCE | Incorporates observations from another source | External does not imply statistically independent |
| HYBRID | Combines derived and external information | Lineage of both must remain traceable |

Origin describes information provenance, not topology. An invertible transform may improve computational accessibility without adding information; a lossy transform MUST declare information loss relevant to the task. An external evidence plane MAY increase available evidence, but the incremental value is a hypothesis requiring validation.

### 2.2 Native preservation and authority

A native object has a stable identity and versioned authoritative state. Plane membership, derived state and cached projections MUST NOT silently overwrite native state. A plane MAY emit a proposed native delta, but only the authorized native update mechanism can commit it. Legitimate native updates are not prohibited by preservation.

An object may belong to zero, one or many planes. A derived entity may refer to many objects, and a native object may project into many derived entities. Neither one-to-one membership nor full population coverage is assumed.

## 3. Minimal records

The following language-neutral records define semantic fields, not a required serialization or storage layout. IDs are opaque, stable within their namespace; revisions identify immutable published versions. A Ref resolves to exactly one version or returns an explicit resolution failure.

```text
ObjectRef(object_id, revision)
PlaneRef(plane_id, revision)
AlgorithmRef(algorithm_id, revision)
MetricRef(metric_id, revision)
EvidenceRef(evidence_id, revision)

NativeObjectDescriptor(object_ref, schema_ref, authority_ref,
                       native_operations, state_locator)

PlaneDescriptor(plane_ref, origin, view, relations, topology,
                algorithms, metrics, interfaces, evidence_policy,
                governance, lifecycle_status)

Projection(projection_id, plane_ref, source_refs, mapping_version,
           scope, representation_ref, loss_declaration,
           dependency_refs, freshness_status)

Snapshot(snapshot_id, object_refs, plane_refs, algorithm_refs,
         metric_refs, evidence_refs, external_cutoffs)

ExecutionRequest(execution_id, plane_ref, operation_id, snapshot_id,
                 inputs, scope, budget, policy_version)

PlaneOutput(output_id, execution_id, plane_ref, algorithm_ref,
            snapshot_id, metric_ref, value, uncertainty, time_scope,
            scope, provenance, coverage, status)

ExecutionResult(execution_id, status, outputs, resource_usage,
                stop_reason, leftovers, proposed_deltas)
```

Source references MAY identify components within native objects or external observations; component identity and schema MUST be resolvable. The state locator is implementation-specific and MUST respect authority boundaries.

### 3.1 View and relation descriptors

A view declares source schemas, scope selection, projection mapping and whether membership is materialized, virtual or mixed. It declares whether the mapping is exact, lossy or of unknown fidelity relative to its stated semantics. A projection records the actual source versions used, not merely the latest source identity.

A relation declares relation type, endpoint types, directionality, cardinality constraints, and applicable validity interval. Symmetry, transitivity and equivalence MUST NOT be inferred from membership alone. Same-perspective membership does not imply equal values.

Topology declares the logical access structure and its supported operations. Physical location, replication, scheduling and communication are separate implementation choices. Replacing topology does not automatically preserve semantics; replacement must be tested against the declared contract.

### 3.2 Algorithm and metric descriptors

```text
AlgorithmDescriptor(algorithm_ref, operation_id, input_schema,
                    output_schema, preconditions, guarantee,
                    determinism, required_capabilities, cost_model_ref)
MetricDescriptor(metric_ref, quantity_kind, unit, domain,
                 direction, conditioning, aggregation_rule,
                 uncertainty_schema, comparison_requirements)
```

Guarantee is EXACT, APPROXIMATE or UNKNOWN with respect to a declared task and scope. It is distinct from execution completion. Determinism declares deterministic, seeded stochastic or nondeterministic behavior; stochastic runs SHOULD retain seeds or equivalent replay metadata when feasible.

Metric direction describes preference or interpretation, not universal desirability. A higher revenue and a higher default-risk estimate have different semantics. A common numeric type does not establish comparability. A metric may be categorical, vector-valued or structured; no universal scalar score is required.

### 3.3 Evidence and uncertainty

Each output MUST identify the observations and derivation steps supporting it, either directly or via resolvable provenance records. A minimal provenance record includes source identity, source revision, observation time, derivation algorithm, parent evidence references and declared assumptions. External observation time and ingestion time SHOULD be distinguished.

Uncertainty MUST declare its meaning: for example a bound, distribution, confidence interval, heuristic confidence, exact-under-model assertion, or UNKNOWN. These forms MUST NOT be silently converted into one another. UNKNOWN is not zero uncertainty. Missing, unavailable, conflicting and not-applicable information remain distinguishable.

## 4. Capabilities and conformance profiles

| Capability | Meaning | Required in K0? |
|---|---|---|
| PROJECT | Construct or resolve a scoped representation | Yes |
| EXECUTE | Run a declared plane operation | Yes |
| OBSERVE | Return typed output and provenance | Yes |
| RELATE | Enumerate or evaluate declared relations | If applicable |
| LOCALIZE | Locate candidates or neighborhoods | No |
| CALL_ECHO | Trigger native computations and collect responses | No |
| INVERT | Reconstruct source under declared conditions | No |
| EXTERNAL_INGEST | Bind external evidence to a snapshot | If external evidence is used |
| RELAY | Exchange typed payloads across planes | K1 |
| EVOLVE | Propose and validate organizational changes | K2 |

K0 is a static, synchronous kernel with versioned native references, at least two additional plane descriptors, projection and execution, typed outputs and bounded resource accounting. A minimal fixture may use a derived associative plane and a transform plane over a shared native population containing appropriate component types. A plane need not implement both algorithms.

K1 adds cross-plane alignment, evidence and bounded relay under SPEC-002/003. K2 adds governed structural evolution under SPEC-004. Higher profiles inherit applicable lower-profile requirements. Profile names are local to MPOI and do not replace MES-SI K0 or its other profiles.

Unsupported operations MUST return UNSUPPORTED_CAPABILITY without fabricating an output or silently substituting a different algorithm.

## 5. Logical interfaces

```text
register_object(descriptor, authority_context) -> ObjectRef | Error
register_plane(descriptor, validation_context) -> PlaneRef | Error
resolve_object(object_ref, snapshot_id) -> ObjectView | Error
resolve_plane(plane_ref, snapshot_id) -> PlaneDescriptor | Error
project_object(plane_ref, source_refs, scope, snapshot_id, budget)
    -> Projection | Error
execute_plane(request) -> ExecutionResult
emit_evidence(output, provenance) -> EvidenceRef | Error
```

Registration of a plane in K0 is an explicitly authorized setup operation with descriptor validation. Dynamic publication of a candidate is delegated to SPEC-004. Registration MUST reject duplicate identity/revision pairs with conflicting content. Repeating an identical registration MAY be idempotent. An implementation MUST declare its behavior.

The following companion interfaces are reserved for subsequent specifications, not mandatory K0 implementations:

```text
align_perspective(...)       # SPEC-002
compare_plane_outputs(...)   # SPEC-003
relay_delta(...)             # SPEC-003
propose_plane(...)           # SPEC-004
validate_plane(...)          # SPEC-004
commit_plane(...)            # SPEC-004
retire_plane(...)            # SPEC-004
```

Interfaces are logical operations. A local function call, actor message, database operation or distributed service may implement them. No central controller or network transport is mandated.

## 6. Execution semantics

### 6.1 Reference sequence

```text
execute_plane(request):
    resolve immutable snapshot and plane revision
    verify operation, schemas, scope and authority
    verify algorithm and metric revisions
    resolve or construct compatible projections within budget
    run declared algorithm with bounded resource accounting
    validate outputs against metric and provenance contracts
    return outputs, coverage, resource usage and explicit leftovers
```

The kernel MUST NOT silently switch to a newer object, algorithm, metric or plane revision during execution. A request whose required snapshot cannot be resolved MUST fail explicitly. Projection freshness is evaluated against the requested snapshot, not wall-clock recency alone. A historical projection can be valid for a historical snapshot.

A stale projection MUST be refreshed, rejected, or used only under an explicit policy that marks the resulting output stale and records the mismatch. Exact guarantees MUST NOT be asserted when the mismatch invalidates them.

### 6.2 Outcomes

| Execution status | Meaning |
|---|---|
| COMPLETED | Declared operation completed within scope |
| PARTIAL | Valid partial output exists; unresolved scope is explicit |
| BUDGET_EXHAUSTED | Resource limit prevented completion |
| CANCELLED | Execution terminated by authorized cancellation |
| FAILED | Contract, computation or dependency failure |

Output status is separately VALID, CONDITIONAL, STALE or INVALID. A failed execution may retain explicitly valid partial observations, but MUST NOT be interpreted as successful completion. COMPLETED does not mean exact, globally exhaustive or correct beyond the declared model. An approximate algorithm can complete normally.

Coverage identifies evaluated scope, excluded scope and unresolved scope where known. Unknown coverage is explicit. Absence of a candidate or echo is not negative evidence unless the declared semantics establish that conclusion.

### 6.3 Resource limits

A budget specifies supported limits for operations, elapsed time, memory, data movement or other resources. K0 MUST enforce at least a finite work-unit budget and declare its unit. Unsupported hard limits MUST be rejected rather than silently ignored. Resource usage MUST distinguish measured, estimated and unavailable quantities. Work units of different algorithms are not automatically comparable.

Execution MUST terminate or return an explicit bounded failure under the declared reference profile. Partial results MUST preserve their scope and stop reason. A budget is not a guarantee of accuracy.

## 7. State ownership and lifecycle

Published descriptors and snapshots are immutable. A new revision changes the reference, not the meaning of an existing reference. A plane may maintain mutable execution-local state, but that state MUST NOT silently mutate a published snapshot.

The proposed lifecycle is DRAFT -> VALIDATED -> ACTIVE -> RETIRED, with REJECTED available for unsuccessful proposals. K0 may load prevalidated ACTIVE descriptors at setup; it does not claim to implement the validation workflow of SPEC-004. Retired revisions cannot receive new active requests unless an explicit historical replay policy permits them. Retention and deletion policies MUST preserve either resolvable provenance or an explicit unavailable-reference record.

A dependency change may invalidate derived state. Implementations MUST track enough dependencies to detect incompatibility for their declared scope. Lazy invalidation is acceptable if stale state cannot be presented as current. Cross-plane publication, rollback and atomic multi-plane changes are delegated to SPEC-004.

## 8. Three minimal computational adapters

### 8.1 Transform adapter

For x[n] = sin(2π·5n/128) + 0.5 sin(2π·13n/128), a DFT plane projects the native samples into complex coefficients. The declared unnormalized DFT has positive-frequency magnitudes 64 and 32 at bins 5 and 13. Full complex coefficients support reconstruction within a declared numerical tolerance; magnitude-only output is lossy.

V is the sample-to-coefficient mapping; T may be an array; A is DFT/FFT; M specifies coefficient normalization and units; E points to the same original samples. CALL_ECHO is unsupported. The coefficients are derived evidence, not independent observations.

### 8.2 Associative adapter

A native population contains fox, cat and dog IRs with ear and tail perspectives. An associative plane references compatible perspective nodes and organizes them by value neighborhoods. A chain and a group may provide equivalent exact candidate semantics under identical scope and comparison rules, while differing in traversal and maintenance costs.

The adapter returns candidate IDs, evidence and coverage. Replacing the topology MUST NOT require changing the native comparison algorithm if the replacement claims algorithmic decoupling. An approximate tree must declare its exclusions. Detailed calls and echoes are delegated to SPEC-002 and the parent MES-SI specifications.

### 8.3 External-evidence adapter

A synthetic issuer object has a rating-model five-year default probability estimate of 4%. A market-model plane produces a five-year estimate of 9% using synthetic external observations and declared recovery and pricing assumptions. Each output retains its metric definition, conditioning and provenance.

The kernel does not automatically subtract the two values. SPEC-003 must establish comparability, including whether market-implied and physical probabilities are meaningfully aligned. If alignment is justified, a five-percentage-point discrepancy may be reported under those assumptions; otherwise the difference remains an explicit leftover. These numbers are illustrative, not real market estimates or investment guidance.

## 9. Reference fixture and oracle

The following pseudocode is a proposed test fixture, not an executed implementation. It tests coexistence and authority rather than performance.

```text
O = register_fixture_objects([signal, fox, cat, dog])
F = register_plane(transform_descriptor)
S = register_plane(association_descriptor)
Q = freeze_snapshot(O, [F, S])

before = native_state_digest(Q)
f = execute_plane(request(F, "DFT", Q, finite_budget))
s = execute_plane(request(S, "LOCALIZE", Q, finite_budget))
assert f.status == COMPLETED
assert approximately_equal(abs(f.coefficient[5]), 64, tolerance)
assert approximately_equal(abs(f.coefficient[13]), 32, tolerance)
assert s.candidates == exhaustive_oracle(Q, declared_scope)
assert native_state_digest(Q) == before
assert authoritative_native_state_digest() == before
assert execute_plane(request(F, "CALL_ECHO", Q, finite_budget))
       reports UNSUPPORTED_CAPABILITY
```

The fixture assumes no concurrent native updates and a digest covering the same authoritative object population. Candidate comparison must use the same scope and semantics. Tolerance, input schemas, query observations and work-unit budgets must be fixed before execution. The pseudocode uses convenience accessors for typed output payloads; they are not additional mandatory record fields.

## 10. Proposed conformance checks

| ID | Probe | Acceptance condition |
|---|---|---|
| OPK-01 | Register complete descriptor | Eight components declared and resolvable |
| OPK-02 | Omit required semantics | Registration rejected |
| OPK-03 | Conflicting duplicate revision | No silent overwrite |
| OPK-04 | Multiple overlapping memberships | Native identity preserved |
| OPK-05 | Many-to-many projection | Source lineage retained |
| OPK-06 | Derived transform | No independent observation fabricated |
| OPK-07 | Lossy projection | Loss declaration visible |
| OPK-08 | External evidence | Source and cutoff traceable |
| OPK-09 | Unsupported operation | Explicit capability error |
| OPK-10 | Exact topology replacement | Oracle-equivalent output under same semantics |
| OPK-11 | Approximate topology | Guarantee and exclusions exposed |
| OPK-12 | Native write attempt | Rejected or emitted as authorized proposal only |
| OPK-13 | Native revision changes | Old snapshot remains stable or explicitly unavailable |
| OPK-14 | Stale projection | Refresh, rejection or marked conditional use |
| OPK-15 | Metric revision mismatch | No silent substitution |
| OPK-16 | Missing uncertainty | Explicit UNKNOWN, not zero |
| OPK-17 | Incompatible numeric outputs | No automatic cross-plane subtraction |
| OPK-18 | Exhausted budget | Bounded termination and stop reason |
| OPK-19 | Partial execution | Coverage and unresolved scope retained |
| OPK-20 | Shared observation lineage | Derivation does not claim independent evidence |
| OPK-21 | Retired revision | New active request rejected unless replay policy permits |
| OPK-22 | Deterministic replay | Same declared inputs produce equivalent outputs within tolerance |
| OPK-23 | Resource reporting | Measured and estimated costs distinguished |
| OPK-24 | Three heterogeneous adapters | Common kernel contract without forced common internal algorithm |

These are proposed acceptance checks. OPK-08 and OPK-21 apply when the corresponding capabilities are present; OPK-24 extends the two-plane K0 fixture with an external-evidence adapter. OPK-10 requires two implementations of the same declared operation. No check is reported as passed merely because it is listed here.

## 11. Baselines and measurement

Compare against direct native computation, conventional secondary indexes, materialized views, standard transform libraries and ordinary typed service composition. Use equivalent input, task semantics, accuracy targets and resource budgets. Separate representation construction, execution, updates, invalidation, communication and governance costs.

A topology-neutral interface is not evidence of a runtime advantage. Report latency distributions, total work, memory, data movement, update amplification, accuracy and adapter modification scope. Compare local and centralized execution when physical locality is a research question. An optimized conventional baseline may outperform MPOI; that outcome is useful evidence.

## 12. Brain-inspired design constraints and DBM

The same familiar person may be recognized through face, voice or contextual associations. This motivates exploring multiple computational organizations over related information, without asserting that the brain uses explicit software planes.

DBM encourages alternatives to passive data, centralized control, fixed addressing and mandatory movement of all information to a single algorithm. The kernel therefore permits computation near native objects, plane-local execution, selective activation and incremental organization. These are opportunities, not physical implementation guarantees. Local execution must be compared against coordination, communication and maintenance costs. Biological mechanisms and evolutionary origins remain independent research questions.

## 13. Structural claims and explicit leftovers

| Structural Delta | Kernel contribution | Remaining work |
|---|---|---|
| SD-001 | Identity and authority boundary | Native lifecycle protocol in SPEC-002 |
| SD-002 | Multiple plane descriptors | Workload and scalability evaluation |
| SD-003 | Capability and topology neutrality | Replacement experiments |
| SD-004 | Typed interfaces and revisions | Adapter conformance |
| SD-005 | Versioned descriptors | Governed learning in SPEC-004 |
| SD-006 | Origin and provenance distinction | Measured accessibility/evidence gain |
| SD-007 | Typed comparable-output prerequisites | Alignment and residual in SPEC-003 |
| SD-008 | Reserved relay boundary | Bounded relay in SPEC-003 |
| SD-009 | Plane as first-class object | Discovery and validation in SPEC-004 |

Open questions include automatic perspective alignment, optimal plane granularity, dependency tracking overhead, distributed snapshot consistency, cross-plane evidence correlation, lifecycle utility and learned plane generation. The kernel deliberately does not solve these by introducing an opaque universal algorithm.

## 14. Companion documents and implementation sequence

- [Core research paper](../RP-001-Beyond-Mountain-Echo-Search.md)
- [SPEC-002 — Native Object and Plane Interfaces](SPEC-002-Native-Object-and-Plane-Interfaces.md)
- [SPEC-003 — Cross-Plane Evidence, Residual and Relay](SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md)
- [SPEC-004 — Plane Discovery and Constrained Evolution](SPEC-004-Plane-Discovery-and-Constrained-Evolution.md)
- [EX-001 — Fourier Transform](../examples/EX-001-Fourier-Transform-as-an-Alternative-Computational-Plane.md)
- [EX-002 — Mountain-Echo Search](../examples/EX-002-Mountain-Echo-Search-as-a-Secondary-Organizational-Plane.md)
- [EX-003 — CDS and Cross-Plane Credit Risk](../examples/EX-003-CDS-and-Cross-Plane-Credit-Risk-Revelation.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Companion files and the figure are planned assets at the time of this specification. Implement K0 records and validators first, then the transform and associative adapters, then the external-evidence adapter and negative fixtures. Add K1 and K2 only after the relevant contracts and tests are available.

## 15. Closing principle

Preserve native identity and authority. Allow organizational structures to vary independently. Make their computational contracts, evidence and costs explicit. Only then test whether learning new organizational planes creates measurable intelligence gains.

A plane is not valuable merely because it exists. Its value must be demonstrated by the computation, evidence or future readiness it enables under a declared resource budget.
