# SPEC-002 — Native Object and Plane Interfaces

**Project:** MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0 (proposed)  
**Status:** Specification-first research contract; implementation and conformance pending  
**License:** Apache-2.0, inherited from MES-SI

## 1. Purpose and scope

This specification refines the boundary between native objects and independently organized computational planes defined in [SPEC-001](SPEC-001-Organizational-Plane-Kernel.md). Its central principle is **Semantic Coupling, Algorithmic Decoupling**. An object population may retain its native representation, authority and computational methods while participating in multiple independently maintained organizations. A plane may change its internal topology or algorithm without requiring changes to native algorithms, provided the declared boundary contract remains valid.

The motivating observation from Mountain-Echo Search is that horizontal organization is not intrinsically a chain, group or tree. Nor is its computational purpose necessarily search. The boundary should support heterogeneous organizations rather than promote one implementation into a universal architecture.

MUST, SHOULD and MAY express proposed requirements, recommendations and options. This document does not certify an existing implementation. SPEC-001 owns the kernel and its K0–K2 profiles; this document refines registration, projection, alignment, native invocation, response collection and lifecycle dependencies. SPEC-003 owns cross-plane evidence comparison and relay; SPEC-004 owns structural proposal validation and publication.

## 2. Architectural separation

![Multi-plane organizational architecture](../figures/Fig-001-Multi-Plane-Organizational-Architecture.png)

*Figure 1 (planned). Native objects and heterogeneous planes are joined by explicit contracts, not by a mandatory physical layout.*

| Responsibility | Native object side | Organizational plane side |
|---|---|---|
| Identity | Authoritative object and component identity | Plane identity, membership and derived identities |
| Representation | Native schema and state | View, projection, topology and relations |
| Computation | Declared native operations | Plane-specific localization, transformation or analysis |
| Evidence | Local observations and native operation results | Derived observations, routing evidence and aggregation |
| Learning | Authorized native updates | Proposed changes to membership, topology and algorithms |
| Governance | Native authority and revision policy | Plane authority, budgets and dependency validity |

The interface is a logical boundary, not a mandatory service, process or network hop. A single-process implementation may use ordinary functions. A distributed implementation may use messages. Both MUST preserve the same declared semantics.

### 2.1 Logical and physical in-place computation

Logical in-place computation means that native identity, authority and operation semantics remain associated with the native object. Physical in-place computation means that computation occurs close to the actual storage or representation, under a specified locality model. The former does not imply the latter. A remote operation may preserve logical ownership while moving data; a colocated operation may violate ownership by mutating unauthorized state.

Implementations claiming physical locality SHOULD report data movement, placement, communication and replication costs. Derived copies, caches and projections are permitted; they MUST NOT masquerade as authoritative native state. Native preservation does not prohibit authorized updates.

### 2.2 Decoupling is a testable property

For a fixed snapshot, native operation contract and task, two plane implementations claiming semantic equivalence MUST produce equivalent observable results within the declared tolerance and coverage. Internal traversal order and costs may differ. An approximate replacement MUST declare its changed guarantee. Interface compatibility alone is not proof of semantic equivalence.

## 3. Boundary records

The following records extend rather than replace SPEC-001. ObjectRef, PlaneRef, Projection, Snapshot, ExecutionRequest, PlaneOutput and ExecutionResult retain their existing meanings. Records are language-neutral; serialization is implementation-defined.

```text
ComponentRef(object_ref, component_id, schema_ref)
NativeOperationDescriptor(operation_id, revision, input_schema,
                          output_schema, preconditions, effect_class,
                          authority_policy, cost_model_ref)
Membership(membership_id, plane_ref, source_refs, projection_id,
           role, relation_refs, validity_scope, provenance)
AlignmentRequest(alignment_id, source_schema, target_schema,
                 perspective_id, scope, snapshot_id, budget)
AlignmentResult(alignment_id, mapping_version, status, mapping_ref,
                fidelity, assumptions, uncertainty, leftovers)
NativeInvocation(invocation_id, execution_id, plane_ref, object_ref,
                 operation_id, operation_revision, snapshot_id,
                 inputs, scope, budget_ref, authority_context)
NativeResponse(response_id, invocation_id, object_ref, status,
               outputs, provenance, resource_usage, leftovers)
DependencyChange(change_id, old_ref, new_ref, affected_scope,
                 change_kind, provenance)
```

A component reference resolves within its exact object revision. Membership may reference multiple native objects or components; it is not necessarily one-to-one. A membership role describes participation, not equality, ownership or authority. An alignment result is a versioned proposal or validated mapping, not a license to change native schema.

## 4. Registration and projection

### 4.1 Registration

`register_object` and `register_plane` retain the signatures and authority requirements of SPEC-001. Registration MUST validate identity, schema, supported operations and reference resolution. Plane registration MUST NOT implicitly register an unknown native object or grant native write permission. Duplicate identity/revision pairs with conflicting content MUST fail. Repeated identical registration follows the declared idempotency policy.

A plane may discover membership through explicit registration, a native notification, a scoped scan or a learned proposal. Discovery is distinct from publication. K0 permits explicit setup; dynamic changes are governed by SPEC-004. No object is required to participate in every plane.

### 4.2 Projection contract

```text
project_object(plane_ref, source_refs, scope, snapshot_id, budget)
    -> Projection | Error
resolve_membership(plane_ref, scope, snapshot_id, budget)
    -> Membership[] + Coverage | Error
```

Projection MUST identify source revisions, mapping version, representation, dependencies, scope, loss and freshness as defined in SPEC-001. Membership can be materialized, virtual or mixed. A projection may map many native samples into many frequency coefficients, many components into a group, or external issuer observations into an economic-object view. A derived entity need not be a native object.

Loss declarations are task-relative. A magnitude spectrum loses phase; a coarse feature bucket loses distinctions; an issuer mapping may omit subsidiaries. Missing information MUST NOT be silently filled with zero or interpreted as a negative match. Projection failure and empty valid membership are different outcomes.

## 5. Perspective alignment

```text
align_perspective(request: AlignmentRequest) -> AlignmentResult
```

Alignment checks identity of meaning, schema, units, granularity, scope and comparator compatibility. It may use exact mapping, a declared conversion, a learned approximation or no mapping. Status is EXACT, CONDITIONAL or UNRESOLVED. CONDITIONAL requires explicit assumptions and fidelity limits; UNRESOLVED retains the affected scope as a leftover. These alignment statuses do not replace SPEC-003 output-comparability decisions.

Same-perspective membership does not imply equal values. Ear shape is a perspective; pointed and rounded are values. A plane can organize value neighborhoods without changing the native ear-shape comparator. The native comparator version and plane routing approximation MUST remain distinguishable.

A MET plugin MAY propose a mapping or comparator adapter. It MUST provide scope, version, validation evidence and fallback. A learned mapping cannot silently replace a validated exact mapping or promote heuristic similarity into equality. Bootstrap discovery of useful perspectives remains an open research problem.

## 6. Native invocation and response collection

### 6.1 Optional capability

CALL_ECHO is optional under SPEC-001. A Fourier plane may execute a transform directly on projected samples; an external-evidence plane may ingest market observations; neither needs native invocation for every operation. An associative plane may use the following logical contract:

```text
invoke_native(request: NativeInvocation) -> NativeResponse | Error
collect_responses(execution_id, response_scope, budget)
    -> ResponseCollection
ResponseCollection(execution_id, responses, coverage,
                   completion_status, resource_usage, leftovers)
```

An invocation MUST bind the object, operation revision, snapshot, inputs, scope and authority. The native operation validates its own preconditions. A plane may route or select calls but MUST NOT redefine the meaning of a native operation without an explicit adapter contract.

Effect classes are READ_ONLY, PROPOSE_DELTA and AUTHORIZED_WRITE. K0 uses READ_ONLY operations; a proposal is not a write. AUTHORIZED_WRITE is optional and requires a separate native authority and commit mechanism. It is not implied by CALL_ECHO. A response records the actual object revision and operation provenance.

### 6.2 Calling and echo semantics

For the MES-SI adapter, individual, parallel-individual, group and hierarchical-group calling are permitted. Group addressing is distinct from parallel scheduling. Group membership is routing evidence, not proof of a match. A group call may expand into many native invocations; logical call compression is not proof of reduced physical work.

A native response may contain positive, negative, weak, conflicting or unknown evidence under its declared metric. No response is not negative evidence. The collection must distinguish evaluated, excluded, unresolved and unavailable scope. A filtered response policy must declare what it suppresses. Lossless batching is different from semantic aggregation.

The parent MES-SI [calling and grouping specification](../../../specs/SPEC-002-Calling-Echo-and-Grouping-Interfaces.md) supplies the domain-specific Call, Echo and completion contracts. Adapters MUST preserve query identity, observation identity, candidate identity, provenance and coverage when mapping these records into MPOI. MPOI does not redefine MES-SI's scoring or early recognition rules.

### 6.3 Duplicate and asynchronous responses

A retry of the same logical invocation MUST NOT be counted as independent evidence. An implementation must declare a deduplication key and retain provenance for genuinely distinct observations. Response identity alone is insufficient when multiple routes deliver the same underlying observation. SPEC-003 governs cross-plane evidence dependence.

K0 may be synchronous. Asynchronous adapters MUST bind responses to the original execution and snapshot, declare cancellation and timeout behavior, and fence late responses from finalized results. Partial output is allowed only with explicit coverage and stop reason. A completed traversal does not imply exhaustive population coverage or an exact result.

## 7. Authority, lifecycle and consistency

Native authority controls native state. Plane authority controls plane-local state. A plane can emit a proposed native delta; only the authorized native update mechanism may commit it. A native object can propose a membership or plane change; only the authorized plane publication mechanism may commit it. Neither direction grants implicit authority.

A dependency change is a notification or discoverable revision difference, not an automatic authorization to rewrite another plane. Implementations MUST track dependencies sufficient to identify affected projections, memberships, relation entries and certificates within their declared scope.

```text
on_dependency_change(change):
    identify affected derived records
    mark incompatible records stale or unavailable
    preserve historical references where retention permits
    propose refresh or structural change
    validate against target snapshot and authority
    publish only through the authorized revision mechanism
```

Lazy invalidation is acceptable if stale results cannot be presented as current. Historical projections may remain valid for historical snapshots. If provenance cannot be retained, an explicit unavailable-reference record is required. No silent substitution of latest revisions is allowed.

Retiring a plane does not delete its native objects. Retiring a native object does not automatically delete historical plane evidence. Active membership must follow the declared retirement policy. Atomic multi-plane publication and rollback belong to SPEC-004; this specification does not mandate a distributed consensus protocol.

## 8. Reference execution and failure behavior

```text
execute_associative_plane(request):
    resolve plane and native snapshot
    verify capability, mapping and operation contracts
    localize candidates using plane-specific topology
    invoke compatible native operations within shared budget
    collect and deduplicate responses
    compute plane output using declared metric
    return typed outputs, coverage, usage and leftovers
```

All child invocations consume the parent execution budget. Fan-out MUST NOT create unlimited independent budgets. Unsupported hard resource limits must be rejected as in SPEC-001. A synchronous reference implementation can use a finite work counter; distributed adapters must declare their accounting and cancellation semantics.

| Condition | Required treatment |
|---|---|
| Unknown reference or incompatible snapshot | Explicit resolution failure |
| Unsupported capability | UNSUPPORTED_CAPABILITY |
| Incompatible perspective | Unresolved alignment or explicit rejection |
| Unauthorized effect | Reject before native mutation |
| Stale projection | Refresh, reject or explicitly mark stale under policy |
| Duplicate response | Deduplicate without inventing independent evidence |
| Budget exhaustion | Bounded termination, coverage and leftovers |
| Late response after finalization | Fence from immutable result |

Execution statuses and output statuses remain those defined in SPEC-001. Adapter-specific errors may refine the stop reason but must not redefine COMPLETED, PARTIAL, BUDGET_EXHAUSTED, CANCELLED or FAILED.

## 9. Three heterogeneous boundary fixtures

### 9.1 Associative plane: topology replacement

Use a synthetic native population of three objects with ear and tail perspectives. The native operation `compare_ear` returns a declared exact categorical match. Fox and cat have pointed ears; dog has rounded ears. For a pointed-ear observation, an exhaustive chain and an exact group index both return fox and cat under identical scope and comparator. The chain may evaluate all three; the group may route to two if its membership is complete and validated. A group exclusion is a routing conclusion under the index contract, not a fabricated negative native response.

Replace the chain with the group while holding native object revisions and comparator code fixed. Compare candidate set, coverage, provenance, native code changes, work and maintenance cost. Then change the dog's ear value in a new native revision. A stale group cannot claim exact current results until refreshed. Historical queries may still use the old group and snapshot. This is a proposed fixture, not an executed benchmark.

### 9.2 Transform plane: no mandatory calling

Use the SPEC-001 128-sample signal with frequencies 5 and 13. Project the sample array into full complex DFT coefficients; preserve normalization, source revision and mapping version. The transform plane can execute without CALL_ECHO. A magnitude-only projection must declare loss of phase. A request for native invocation on an adapter without that capability returns UNSUPPORTED_CAPABILITY. Replacing a direct DFT with an FFT is permitted if numerical tolerance and normalization are preserved. This tests algorithmic decoupling without associative routing.

### 9.3 External-evidence plane: additional observations

Use synthetic issuer A with a native financial snapshot and a separate dated market-spread observation. The plane maps the issuer identity and declares observation time, ingestion time, tenor, currency and model assumptions. The market observation is not a native financial-state update. A missing issuer mapping remains unresolved; a parent-company mapping cannot silently substitute for a subsidiary. Any implied credit-risk estimate is conditional on its model and is not a verified default probability. Cross-plane comparison is delegated to SPEC-003 and the planned [EX-003](../examples/EX-003-CDS-and-Cross-Plane-Credit-Risk-Revelation.md).

## 10. Conformance profiles and proposed checks

These interface checks refine SPEC-001 K0–K2; they do not introduce competing profile names. Optional capability checks apply when the implementation claims that capability. All checks below are proposed, not executed.

| ID | Check | Acceptance criterion |
|---|---|---|
| NI01 | Identity resolution | Exact revision resolves or fails explicitly |
| NI02 | Registration conflict | Conflicting duplicate rejected |
| NI03 | Native preservation | Plane registration leaves native state unchanged |
| NI04 | Many-to-many projection | Source lineage remains resolvable |
| NI05 | Empty versus missing | Distinct outcomes preserved |
| NI06 | Projection loss | Loss declared for magnitude-only transform |
| NI07 | Perspective identity | Same perspective does not imply equal value |
| NI08 | Conditional alignment | Assumptions and uncertainty retained |
| NI09 | Unresolved alignment | No fabricated mapping or comparison |
| NI10 | Capability neutrality | Transform works without CALL_ECHO |
| NI11 | Topology replacement | Equivalent results under fixed native comparator |
| NI12 | Approximate replacement | Changed guarantee and exclusions declared |
| NI13 | Invocation binding | Wrong object revision or operation rejected |
| NI14 | Native authority | Unauthorized mutation prevented |
| NI15 | Proposal separation | Proposed delta does not change native state |
| NI16 | Group semantics | Routing membership not treated as match evidence |
| NI17 | Duplicate delivery | Repeated observation not counted twice |
| NI18 | Silence | Missing echo not converted to negative evidence |
| NI19 | Shared budget | Fan-out remains within parent work limit |
| NI20 | Partial coverage | Unresolved scope and stop reason retained |
| NI21 | Late response | Finalized result remains immutable |
| NI22 | Dependency invalidation | Stale current projection detected |
| NI23 | Historical replay | Old valid snapshot not silently upgraded |
| NI24 | Retirement | Native and plane lifecycle authority separated |
| NI25 | External observation | Time, issuer mapping and source retained |
| NI26 | Locality claim | Logical ownership not presented as measured physical locality |

For NI11, compare both output semantics and change footprint. For NI19, record caller events, propagated events, native comparisons and total work separately. For NI26, physical-locality claims require measured placement and data movement or an explicit statement that these were not measured. Passing these fixtures would establish limited contract conformance, not general performance superiority.

## 11. Brain-inspired constraints and DBM

Brain-inspired observations motivate selective activation, local computation, shared triggering, asynchronous response and incremental organization. They invite us to question the habitual assumption that data must be passive and that a centralized algorithm must retrieve and process every relevant record.

The engineering opportunity is to make native objects responsive while allowing independently evolving organizations to discover and invoke their capabilities. This is a DBM-oriented expansion of the design space, not evidence that biological brains implement explicit object IDs, versioned interfaces or organizational planes. The biological mechanism, physical locality and evolutionary origin remain independent research questions.

## 12. Explicit leftovers and Relay

Open issues include automatic perspective discovery, mapping credit assignment, dynamic group construction, distributed snapshot cost, correlated responses, physical placement, concurrent native and plane evolution, and the economics of maintaining multiple projections. A contract can make these questions testable but cannot resolve them by definition.

The next specification, [SPEC-003 — Cross-Plane Evidence, Residual and Relay](SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md), will define how typed outputs cross organizational boundaries, how comparability is established and how evidence dependence and feedback are governed. [SPEC-004](SPEC-004-Plane-Discovery-and-Constrained-Evolution.md) will govern the creation, validation, replacement and retirement of planes. The planned [EX-002](../examples/EX-002-Mountain-Echo-Search-as-a-Secondary-Organizational-Plane.md) provides the natural first implementation fixture for topology replacement.

**Preserve native authority. Standardize the boundary. Liberate the algorithms on both sides.**
