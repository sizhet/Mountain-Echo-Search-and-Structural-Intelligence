# EX-003 — CDS and Cross-Plane Credit Risk Revelation

**Project:** MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Version:** v0.1.0 (proposed)  
**Status:** Executed synthetic arithmetic and contract fixture; empirical and full kernel validation pending  
**License:** Apache-2.0, inherited from MES-SI

## 1. From reorganization to alternative evidence

[EX-001](EX-001-Fourier-Transform-as-an-Alternative-Computational-Plane.md) changes the representation of a signal. [EX-002](EX-002-Mountain-Echo-Search-as-a-Secondary-Organizational-Plane.md) changes the organization of access to a population of native objects. This example introduces another possibility: a computational plane may incorporate observations that are not contained in the native operating records. It may then challenge an apparently satisfactory interpretation of those records.

The motivating discussion concerns AI infrastructure investment, reciprocal commercial commitments and credit risk. A transaction may increase reported revenue while increasing exposure to a financially fragile customer. A credit market may price risk differently from a rating assessment. Neither perspective automatically supersedes the other. The organizational opportunity is to preserve both and make their disagreement computationally actionable.

The research initiator supplied the Groundbrkr article [Mark to Swap: How the Market is Mispricing the AI Boom](https://www.groundbrkr.com/p/mark-to-swap-how-the-market-is-mispricing). It is an inspiration, not a verified dataset. Its empirical estimates are not reproduced or independently assessed here. Every issuer, contract, quote, calibration and scenario below is synthetic. This is a structural computing example, not a credit opinion or investment recommendation.

![Three paths to organizational intelligence](../figures/Fig-002-Three-Paths-to-Organizational-Intelligence.png)

*Planned Figure 2. Transformation, associative localization and alternative evidence reveal different computational opportunities.*

## 2. Research contract

The fixture targets MPOI-SD-006, SD-007 and SD-008, and hypotheses H-004 through H-006 in the [core paper](../RP-001-Beyond-Mountain-Echo-Search.md). It exercises a restricted synchronous K1 workflow; it does not implement the complete K1 runtime.

| Contract | Responsibility |
|---|---|
| [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md) | Native identity, typed outputs, snapshot and plane capability |
| [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md) | Projection, identity alignment, authority and lifecycle |
| [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md) | Evidence lineage, comparison gate, residual and bounded relay |
| [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md) | Candidate plane discovery and lifecycle validation |

The central question is whether independently organized evidence and dependency structures can reveal a risk investigation target that an operating-plane-only analysis does not expose. A second question is whether typed relay can carry that target into a distinct scenario calculation without changing the native records or manufacturing independent evidence.

## 3. Native population and organizational planes

Define three synthetic issuers at a common snapshot S0. All monetary quantities are in arbitrary monetary units (MU). They are not market values or currency conversions.

| ID | Role | Previous revenue | Current revenue | Rating-model five-year physical PD |
|---|---|---:|---:|---:|
| A | Infrastructure operator | 100 | 120 | 0.05 |
| B | Compute customer | 80 | 88 | 0.04 |
| C | Equipment supplier | 60 | 66 | 0.03 |

The native objects own their operating records. Separate contract records describe A's investment of 20 MU in B, B's purchase commitment of 30 MU to A, and C's contingent guarantee of up to 100 MU of A's obligations. These are distinct relations, not additive measures of net exposure. The purchase commitment is not assumed to be recognized revenue. The guarantee is not an immediate loss. The fixture intentionally does not model a consolidated balance sheet.

| Plane | Organization | Computation | Authority |
|---|---|---|---|
| P0 Native | Issuer records | Native access and validation | Native records |
| P1 Operating | Issuer and period | Revenue growth | Derived operating metrics |
| P2 Capital | Directed typed contract graph | Investment and purchase dependency traversal | Derived graph |
| P3 Rating | Issuer, horizon, model | Physical PD lookup | Rating assessment |
| P4 CDS | Reference entity, tenor, quote | Simplified market-implied PD | Market observations and derivations |
| P5 Guarantee | Guarantor, obligor, contract | Conditional scenario loss | Derived exposure scenario |

These planes need not share a graph engine, storage layout or scoring algorithm. P4 may use a time-series store, P2 a graph, and P5 a contract table. They share identity mappings and versioned interfaces. A CDS reference entity is not automatically the same as an operating subsidiary; the fixture stipulates exact issuer mapping, while a real adapter must validate legal entity, seniority, reference obligation and contract terms.

```mermaid
flowchart LR
 N[Native issuer population] --> O[Operating plane]
 N --> C[Capital relationship plane]
 N --> R[Rating plane]
 M[External quote channel] --> D[CDS plane]
 R --> G[Comparison gate]
 D --> G
 G -->|Conditional residual| L[Localization]
 C --> L
 L -->|Read-only relay| E[Guarantee plane]
 E --> V[Scenario output]
 G -->|Unresolved alignment| U[Explicit leftover]
```

## 4. A deliberately simplified CDS adapter

A credit default swap (CDS) exchanges a premium for contractual protection against specified credit events. Its spread reflects priced credit risk but also recovery expectations, risk premia, liquidity and market technical factors. A swap spread or CDS quote is not itself a physical default probability.

For this fixture only, assume constant risk-neutral hazard rate `lambda`, fixed recovery `R = 0.40`, continuous premiums, a flat deterministic discount rate, and a simplified protection payment at default. Under these idealizations the par spread satisfies `s = (1-R)*lambda`. The five-year risk-neutral cumulative probability is

$$q(T)=1-\exp(-\lambda T),\qquad \lambda=s/(1-R).$$

The spread is expressed as a decimal annual rate; one basis point is 0.0001. Real CDS pricing requires contractual accrual, discounting, term structures, recovery conventions, upfront payments and other adjustments. The approximation is not a production pricing model.

To obtain transparent reference values, construct synthetic quotes by inverting this equation for target probabilities A=13%, B=6%, C=3%. This is fixture construction, not calibration to observed market prices. The forward adapter must recover those targets.

## 5. Alignment before comparison

The rating plane supplies physical PD `p`; the CDS plane supplies risk-neutral model-implied `q`. Both refer to five years and the same issuer, but quantity semantics differ. Under SPEC-003 the physical-PD comparison is NOT_COMPARABLE without a justified mapping. A raw numerical gap can be recorded as a descriptive difference between model outputs, but cannot be published as a physical-PD residual.

For the hypothetical scenario only, declare a mapping `p_market = max(0, q - 0.04)`. This four-percentage-point offset is invented to exercise the conditional comparison contract; it is not an estimated risk premium, a universal adjustment or an empirically justified calibration. It is deliberately chosen to reproduce SPEC-003's A fixture. The condition is satisfied only for the explicitly synthetic scenario question. The empirical physical-PD question remains unresolved.

Define orientation as mapped market minus rating. For A, 9% minus 5% gives +4 percentage points. For B, 2% minus 4% gives -2 points; for C, 0% minus 3% gives -3 points. The floor at zero illustrates mapping distortion and is itself a localization target, not evidence that C cannot default. Negative differences do not establish safety.

| Question | Gate decision | Output |
|---|---|---|
| Actual physical default probability | NOT_COMPARABLE | Explicit leftover: no empirical mapping |
| Declared synthetic calibration scenario | CONDITIONALLY_COMPARABLE | Signed scenario residual |
| Same issuer but one-year versus five-year PD | NOT_COMPARABLE | Horizon alignment required |
| Different legal reference entities | NOT_COMPARABLE | Identity alignment required |

For A, take hypothetical mapped bounds [7%,11%] and rating bounds [4%,6%], consistent with SPEC-003. The conservative difference interval is [1,7] percentage points. These are scenario bounds, not confidence intervals; no independence assumption is needed for interval subtraction. If the offset is varied from zero to eight percentage points, the A residual ranges from +8 to 0 points. The investigation priority therefore depends on the mapping assumption.

## 6. Residual localization and competing explanations

A's revenue growth is +20%, while its conditional market-minus-rating residual is +4 percentage points. These quantities have different meanings and MUST NOT be subtracted or added as if they shared a scale. They form a directional vector of observations and assessments. The operating metric may be favorable while a credit investigation is warranted.

A toy policy flags positive residuals of at least three percentage points for a read-only review. This threshold is an illustrative resource allocation rule, not a statistical significance test. It selects A under the declared mapping. The capital plane identifies A's investment in B and B's purchase commitment to A. The guarantee plane identifies C's contingent exposure to A. The discovery of those relations is a localization result, not proof of circular revenue, distress or causality.

| Candidate explanation | Discriminating probe | Expected limitation |
|---|---|---|
| Rating assessment omits contingent exposure | Inspect rating methodology and guarantee terms | May already be included |
| Market quote reflects liquidity or technical pressure | Compare quote depth, bid-ask and other instruments | Shared market bias possible |
| Capital relationships concentrate risk | Inspect funding sources, maturities and customer dependence | Graph edges alone do not establish loss |
| Reference entity or tenor mismatch | Validate legal identifiers and time horizon | Invalid comparison if unresolved |
| Calibration is inappropriate | Evaluate out-of-sample physical PD calibration | Synthetic offset has no empirical support |

The claim that revenue growth alone is sufficient to exclude credit investigation can be contradicted within a toy decision policy that also requires review of contingent exposure. The stronger claim that A's rating is wrong remains INCONCLUSIVE. The fixture does not observe defaults and cannot establish predictive superiority.

## 7. Cross-plane computational relay

![Cross-plane evidence, residual and relay](../figures/Fig-003-Cross-Plane-Evidence-Residual-and-Relay.png)

*Planned Figure 3. Alignment precedes residual generation; a bounded relay carries the result into a distinct computation.*

The comparison plane emits a RESIDUAL payload to a localization operation. The capital plane returns typed contract references. A subsequent OUTPUT relay carries the conditional probability scenario and the guarantee reference to P5. All operations are READ_ONLY, tied to S0, with a shared finite budget. No relay authorizes modification of an issuer, contract or rating.

For the C guarantee of A, assume exposure at default 100 MU and conditional loss fraction 0.60, fixed across scenarios. Ignore discounting, timing, recovery dependence, joint defaults and contract-specific conditions. The simplified expected payout is `EL = EAD * loss_fraction * p`.

| Scenario | Probability of A default | Expected guarantee payout (MU) |
|---|---:|---:|
| Rating model | 5% | 3.0 |
| Hypothetical mapped market scenario | 9% | 5.4 |
| Conditional delta | +4 pp | +2.4 |

The payout is a model output, not a realized loss or a valuation of C. It does not imply C's own default probability increases by any particular amount. A further financing or asset valuation plane would require liquidity, cash flow, capital and contractual assumptions. Those inputs are deliberately left unresolved.

## 8. Evidence lineage and feedback control

The quote channel adds a synthetic observation record distinct from the rating assessment, but the dependence status remains UNKNOWN. In a real setting both could reflect common public disclosures. The derived market PD inherits the quote and pricing assumptions; the mapped PD inherits the market PD and mapping assumption; the residual inherits both model outputs; the expected payout inherits the residual scenario and guarantee terms.

A second delivery of the same quote through a different route MUST NOT increase the independent observation count. A returned payout estimate MUST NOT become a new market observation. Immutable evidence records form an acyclic provenance graph even if the computational plane graph contains cycles. Each new iteration must reference earlier records rather than itself.

The toy relay budget is two accepted operations: localization and scenario evaluation. A repeated idempotency key returns the existing result without another effect. A conflicting payload under the same key is rejected. A third new operation is rejected for budget exhaustion. The fixture does not claim distributed exactly-once delivery or full SPEC-003 conformance.

## 9. Executable reference fixture

Python 3, standard library only. Save the following block as `ex003.py` and run `python ex003.py`. The code is a small deterministic contract demonstration, not a CDS pricer or full MPOI kernel.

```python
from dataclasses import dataclass
from math import expm1, log1p, isclose

@dataclass(frozen=True)
class Issuer:
    id: str
    previous: float
    current: float
    rating_pd: float

native = (Issuer('A',100,120,.05), Issuer('B',80,88,.04),
          Issuer('C',60,66,.03))
original = repr(native)
contracts = (('A','B','investment',20),
             ('B','A','purchase_commitment',30),
             ('C','A','guarantee',100))
recovery, horizon = .4, 5
q_targets = dict(A=.13,B=.06,C=.03)
spreads = {k: -(1-recovery)*log1p(-q)/horizon
           for k,q in q_targets.items()}
q = {k: -expm1(-s*horizon/(1-recovery)) for k,s in spreads.items()}

def gate(left_id, right_id, left_t, right_t, synthetic_mapping):
    if left_id != right_id or left_t != right_t or not synthetic_mapping:
        return 'NOT_COMPARABLE'
    return 'CONDITIONALLY_COMPARABLE'

mapped = {k:max(0,v-.04) for k,v in q.items()}
residual = {o.id:mapped[o.id]-o.rating_pd for o in native}
flagged = [k for k,v in residual.items() if v >= .03]

# Evidence roots are references, not independent support counts.
lineage = {'quote:A': frozenset({'quote:A'}),
           'rating:A': frozenset({'rating:A'}),
           'pricing_assumption': frozenset({'pricing_assumption'}),
           'mapping_assumption': frozenset({'mapping_assumption'}),
           'guarantee:C:A': frozenset({'guarantee:C:A'})}
lineage['market:A'] = lineage['quote:A'] | lineage['pricing_assumption']
lineage['mapped:A'] = lineage['market:A'] | lineage['mapping_assumption']
lineage['residual:A'] = lineage['mapped:A'] | lineage['rating:A']
lineage['payout:A'] = lineage['residual:A'] | lineage['guarantee:C:A']
received = ['quote:A','quote:A','market:A','payout:A']
roots = set().union(*(lineage[r] for r in received))
quote_count = len({r for r in roots if r.startswith('quote:')})

class Relay:
    def __init__(self):
        self.remaining = 2
        self.cache = {}
    def execute(self, key, payload, operation):
        if key in self.cache:
            old, result = self.cache[key]
            if old != payload:
                return 'CONFLICT', None
            return 'REPLAY', result
        if self.remaining == 0:
            return 'BUDGET_EXHAUSTED', None
        self.remaining -= 1
        result = operation()
        self.cache[key] = (payload, result)
        return 'COMPLETED', result

relay = Relay()
status, related = relay.execute('loc:A', ('S0','A'),
    lambda: tuple(c for c in contracts if 'A' in c[:2]))
assert status == 'COMPLETED'
assert len(related) == 3
exposure = next(c[3] for c in related if c[2] == 'guarantee')
status, losses = relay.execute('loss:A', ('S0',exposure,.05,mapped['A']),
    lambda: (exposure*.6*.05, exposure*.6*mapped['A']))
assert status == 'COMPLETED'
assert relay.execute('loc:A', ('S0','A'), lambda: None) == ('REPLAY',related)
assert relay.execute('loc:A', ('S0','B'), lambda: None)[0] == 'CONFLICT'
assert relay.execute('new', ('S0','A'), lambda: None)[0] == 'BUDGET_EXHAUSTED'
assert all(isclose(q[k],v,abs_tol=1e-12) for k,v in q_targets.items())
assert gate('A','A',5,5,False) == 'NOT_COMPARABLE'
assert gate('A','A',5,5,True) == 'CONDITIONALLY_COMPARABLE'
assert gate('A','B',5,5,True) == 'NOT_COMPARABLE'
assert gate('A','A',1,5,True) == 'NOT_COMPARABLE'
assert flagged == ['A']
assert all(isclose(residual[k],v,abs_tol=1e-12)
           for k,v in dict(A=.04,B=-.02,C=-.03).items())
assert quote_count == 1
assert isclose(losses[0],3) and isclose(losses[1],5.4)
assert isclose(losses[1]-losses[0],2.4)
assert isclose(.07-.06,.01) and isclose(.11-.04,.07)
assert repr(native) == original
for o in native:
    print(f'{o.id}: growth={(o.current/o.previous-1)*100:.1f}%, '
          f'spread={spreads[o.id]*10000:.3f} bp, q={q[o.id]*100:.1f}%, '
          f'mapped={mapped[o.id]*100:.1f}%, residual={residual[o.id]*100:+.1f} pp')
print(f'flagged={flagged}; payout={losses[0]:.1f}->{losses[1]:.1f}; '
      f'quote roots={quote_count}; remaining budget={relay.remaining}')
print('All assertions passed.')

```

## 10. Executed results

```text
A: growth=20.0%, spread=167.114 bp, q=13.0%, mapped=9.0%, residual=+4.0 pp
B: growth=10.0%, spread=74.250 bp, q=6.0%, mapped=2.0%, residual=-2.0 pp
C: growth=10.0%, spread=36.551 bp, q=3.0%, mapped=0.0%, residual=-3.0 pp
flagged=['A']; payout=3.0->5.4; quote roots=1; remaining budget=0
All assertions passed.
```

The numerical results reproduce the SPEC-003 A scenario. B and C extend the fixture with negative residuals and a mapping floor. The earlier core-paper table is a separate illustrative population; it is not the same snapshot. No real issuer is represented by either table.

## 11. Baselines and counterexamples

| Baseline | Question | Expected comparison |
|---|---|---|
| Operating only | Which issuers show revenue growth? | Cannot answer the credit question from growth alone |
| Rating only | What is the rating-model PD? | Supplies a baseline scenario but not a market disagreement |
| Market only | What does the simplified quote model imply? | Cannot infer physical PD without calibration |
| Conventional joined tables / graph | Can the same residual and exposure be computed? | Must reproduce the same outputs under identical assumptions |
| MPOI K1 | Can typed interfaces preserve provenance and support replacement and relay? | Compare correctness, adaptation effort, cost and failure handling |

The conventional joined-table baseline is particularly important: this arithmetic does not require MPOI. A SQL join and a scenario function can produce identical values. The research question is whether the explicit plane contracts provide measurable advantages when sources, algorithms, schemas and dependency structures evolve. No such advantage is established by this toy execution.

Counterexamples include a stale quote, a wrong legal entity, a liquidity shock without changed physical risk, a guarantee already incorporated in the rating, an expired guarantee, and a correlated funding shock. A system that flags every positive discrepancy as mispricing would fail these tests. A zero residual can also conceal shared model bias. Missing quotes must remain unknown, not zero risk. A guarantee graph cycle must not be interpreted as unlimited exposure; contract scope and joint-event semantics matter.

For an empirical extension, preregister an issuer universe and observation cutoff, obtain licensed timestamped quotes and rating histories, align reference entities and seniority, estimate calibration on training periods, and evaluate on held-out periods with appropriate censoring and default labels. Compare calibration error, Brier score, investigation precision, false alarms, lead time and total cost. Control for sector, liquidity and common market factors. Do not tune the residual threshold on the evaluation period. Retain missing and delisted issuers to reduce selection bias. This work is not performed here.

## 12. Example-level conformance ledger

| ID | Requirement | Status |
|---|---|---|
| EX3-C01 | Recover synthetic target q from quotes | Executed pass |
| EX3-C02 | Reject uncalibrated physical comparison | Executed pass |
| EX3-C03 | Permit explicitly hypothetical comparison | Executed pass |
| EX3-C04 | Reject identity mismatch | Executed pass |
| EX3-C05 | Reject horizon mismatch | Executed pass |
| EX3-C06 | Reproduce signed residuals and review target | Executed pass |
| EX3-C07 | Reproduce guarantee scenario and delta | Executed pass |
| EX3-C08 | Deduplicate quote roots | Executed pass |
| EX3-C09 | Replay, conflict and finite budget handling | Executed pass |
| EX3-C10 | Preserve native issuer records | Executed pass |
| EX3-C11 | Reproduce conservative interval endpoints | Executed pass |
| EX3-C12 | Validate empirical calibration and incremental detection | Pending |
| EX3-C13 | Validate full snapshot, authority and typed envelope enforcement | Pending |
| EX3-C14 | Benchmark against conventional joined-table and graph baselines | Pending |
| EX3-C15 | Validate causal propagation and joint exposure model | Pending |

Executed pass refers only to the corresponding assertions in the restricted fixture. The comparison gate is a simplified stand-in; it does not implement every SPEC-003 condition. The relay uses an in-memory cache and fixed operation count, not durable distributed resource accounting. The evidence-root set demonstrates deduplication, not statistical independence. Native preservation checks the frozen issuer tuple, not a production authority service.

## 13. Explicit leftovers and relay directions

The next research step is not to declare a credit market more intelligent than a rating agency. It is to learn when an alternative evidence plane is useful, how to align it, and when the resulting residual justifies a further probe. The mapping itself can become a MET method-learning object; the introduction, replacement or retirement of a market adapter can become a SPEC-004 structural delta. CEVI supplies the comparison boundary, DGML-IFL the competing-explanation and probe workflow, and CDE the bounded evolution mechanism. These are proposed interfaces rather than implemented interoperability.

The financial example also suggests a general pattern for other domains: a production plane, a quality plane and a maintenance plane may expose different aspects of the same machine; a clinical observation plane and a laboratory plane may disagree without either being automatically wrong. The transferable structure is identity alignment, evidence provenance, conditional comparison, localization and bounded relay, not the financial formula or its threshold.

Continue with [EX-004 — Method Learning across Organizational Planes](EX-004-Method-Learning-across-Organizational-Planes.md), where the organization of a method library becomes the object of learning. Preserve the unresolved empirical questions for [OPEN-RESIDUALS-AND-RELAY](../research/OPEN-RESIDUALS-AND-RELAY.md) and the planned baseline experiments for [MVP-VALIDATION-ROADMAP](../research/MVP-VALIDATION-ROADMAP.md).

> Preserve the perspectives. Align before comparing. Let discrepancies guide investigation, not manufacture certainty.
