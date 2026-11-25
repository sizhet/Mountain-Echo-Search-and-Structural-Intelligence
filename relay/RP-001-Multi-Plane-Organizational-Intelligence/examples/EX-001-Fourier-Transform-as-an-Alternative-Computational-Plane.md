# EX-001 — Fourier Transform as an Alternative Computational Plane

*Revelation by Transformation: Computational Accessibility without Independent Evidence Gain*

**MES-SI / RP-001 — Multi-Plane Organizational Intelligence (MPOI)**  
**Authors:** Sizhe Tan & GPT-Obot (AI collaborator)  
**Status:** Reference example and numerical fixture; not a complete MPOI implementation  
**License:** Apache-2.0, inherited from the parent repository

## 1. Purpose

A difficult computation in one representation may become a straightforward computation in another. The Fourier transform is a mature mathematical example of this principle. It does not need MPOI to explain its mathematics. Rather, MPOI uses it to motivate an architectural question: can an intelligent system preserve its native objects while constructing alternative computational organizations, selecting their algorithms independently, and learning when those organizations are useful?

This example develops a small, reproducible signal fixture consistent with SPEC-001. It demonstrates native preservation, transformation, algorithmic substitution, typed cross-plane comparison, evidence lineage, and the boundary between a useful derived representation and a new observation.

The example is deliberately bottom-up. It does not claim that Fourier analysis is a new SI invention, that all organizational planes are mathematical basis transformations, or that an autonomous method-learning system has discovered the Fourier transform.

## 2. Native object and computational question

Let the native object be a finite sampled signal with 128 real-valued samples, sampling frequency 128 Hz, and sample times `t[n] = n/128` seconds for `n = 0, ..., 127`.

The synthetic generator is

$$x[n]=\sin(2\pi 5n/128)+0.5\sin(2\pi 13n/128).$$

The task is to identify the frequencies and amplitudes of its two sinusoidal components, and optionally reconstruct the original samples. The generator parameters are an oracle for validation, not input to the discovery algorithm. A practical estimator receives only the samples and sampling metadata.

The native object owns its samples, sampling metadata, identity and revision. It need not contain a Fourier algorithm. The derived plane must not overwrite the original samples when it calculates a spectrum.

| Field | Fixture value |
|---|---|
| ObjectRef | signal-001, revision 1 |
| Sample count | 128 |
| Sampling rate | 128 Hz |
| Observation duration | 1 s (DFT record length) |
| Sample units | Arbitrary amplitude units |
| Native order | Increasing sample index |
| Evidence origin | Synthetic generator, fixed revision |
| Ground truth | 5 Hz at amplitude 1; 13 Hz at amplitude 0.5 |

The last sample occurs at 127/128 s, not at 1 s. The DFT treats the record as one period of a discrete periodic extension; this does not establish that a real observed signal is periodic outside its measurement interval.

## 3. Two computational planes

```mermaid
flowchart LR
  O[Native signal: ordered samples] --> T[Time-domain plane]
  O --> F[Frequency-domain plane]
  T --> A[Temporal statistics and events]
  F --> B[Frequency components and spectral energy]
  F --> I[Inverse transform]
  I --> C[Aligned reconstruction comparison]
  O --> C
```

| Property | Time-domain plane | Frequency-domain plane |
|---|---|---|
| Coordinate | Sample index or time | Frequency bin |
| Representation | Real sample sequence | Complex coefficients |
| Natural operations | Peak timing, threshold crossing, local events | Spectral peaks, band energy, component filtering |
| Typical locality | Neighboring times | Neighboring frequencies |
| Source | Native samples | Same native samples |
| Algorithm examples | Scan, correlation, time-domain filter | DFT, FFT, inverse DFT |

The frequency plane is a derived organizational plane, not an additional sensor. Its coordinates organize the same finite signal by sinusoidal basis components. Its algorithms may be independently replaced while preserving declared output semantics. Time-domain algorithms remain available and may be superior for other questions.

The broader three-path comparison is illustrated in the planned [Fig-002](../figures/Fig-002-Three-Paths-to-Organizational-Intelligence.png). This reference is forward-looking until the figure is generated.

## 4. Mathematical contract and oracle

Use the unnormalized forward DFT and the normalized inverse DFT:

$$X[k]=\sum_{n=0}^{N-1}x[n]e^{-2\pi i kn/N},$$

$$\hat{x}[n]=\frac{1}{N}\sum_{k=0}^{N-1}X[k]e^{2\pi i kn/N}.$$

The frequency resolution is `fs/N = 1 Hz`. For a real signal, coefficients at positive and corresponding negative frequencies are complex conjugates. Under the stated sign convention, the expected nonzero coefficients are:

| Bin | Signed frequency (Hz) | Complex coefficient | Magnitude |
|---:|---:|---:|---:|
| 5 | 5 | -64i | 64 |
| 13 | 13 | -32i | 32 |
| 115 | -13 | +32i | 32 |
| 123 | -5 | +64i | 64 |

All other bins are zero in exact arithmetic. For interior positive-frequency bins, one-sided sinusoidal amplitude is `2*abs(X[k])/N`. DC and Nyquist bins are exceptions and must not be doubled.

Parseval's identity gives `sum(abs(x)**2) = sum(abs(X)**2)/N = 80`, with mean-square amplitude `80/128 = 0.625`. These are finite-record quantities, not physical energy in joules without an additional physical model.

### 4.1 Why the new organization helps

The time-domain samples superpose both oscillations. The DFT represents the signal as coefficients in an orthogonal basis, making the two on-grid components sparse and directly addressable. Peak extraction can then scan a small set of candidate bins. The transform itself has a cost; the total task cost includes projection, computation and extraction.

A direct DFT requires quadratic arithmetic work in N, while a radix-2 FFT requires order N log N arithmetic work for power-of-two lengths. The FFT is an algorithm for computing the same DFT, not a new mathematical plane. These asymptotic statements do not establish a runtime advantage for every workload or implementation.

## 5. MPOI descriptor and capability mapping

The following is a semantic fixture, not a required serialization. It maps to the PlaneDescriptor and Projection records in SPEC-001.

| Component | Frequency-plane instantiation |
|---|---|
| V — View | Ordered complex frequency coefficients with signed-frequency mapping |
| R — Relations | Basis projection, conjugate symmetry and source dependency |
| T — Topology | Indexed coefficient array; optional frequency neighborhoods |
| A — Algorithms | Direct DFT, FFT, peak extraction, inverse DFT |
| M — Metrics | Complex coefficient, one-sided amplitude, mean-square amplitude, reconstruction error |
| I — Interfaces | PROJECT, EXECUTE, OBSERVE, INVERT |
| E — Evidence | Source sample reference and derivation lineage |
| G — Governance | Immutable versions, normalization, precision, scope, budget and authority |

Origin is derived. CALL_ECHO is not supported by this adapter. Neither a chain nor a graph is required. An implementation claiming K0 conformance must still meet the complete SPEC-001 requirements, including coexistence with another additional plane; this isolated numerical example alone is not sufficient.

```text
Projection(
  projection_id = spectrum-001,
  plane_ref = frequency-plane@1,
  source_refs = [signal-001@1],
  mapping_version = dft-convention@1,
  scope = samples[0:128],
  representation_ref = full-complex-spectrum,
  loss_declaration = invertible-in-exact-arithmetic;
                     finite-precision-error-applies,
  dependency_refs = [signal-001@1],
  freshness_status = current-for-pinned-snapshot
)
```

A magnitude-only spectrum must instead declare loss of phase. A truncated spectrum must declare excluded bins and reconstruction scope. No adapter may silently substitute magnitude-only output for full complex coefficients.

## 6. Reproducible numerical fixture

The following Python 3 code uses only the standard library. It compares a direct DFT with a recursive radix-2 FFT, checks the oracle, verifies reconstruction and demonstrates a deliberately lossy projection. It is an educational reference, not an optimized numerical library or an implementation of the full MPOI kernel.

```python
import cmath
import math
import hashlib
import struct

N, fs = 128, 128.0
TOL = 1e-9
x = tuple(math.sin(2*math.pi*5*n/N)
          + 0.5*math.sin(2*math.pi*13*n/N) for n in range(N))

def digest(samples):
    return hashlib.sha256(struct.pack(f'<{len(samples)}d', *samples)).hexdigest()

def dft(a):
    m = len(a)
    return [sum(v*cmath.exp(-2j*math.pi*k*n/m)
                for n, v in enumerate(a)) for k in range(m)]

def fft(a):
    m = len(a)
    if m == 1:
        return [complex(a[0])]
    if m == 0 or m & (m-1):
        raise ValueError('positive power-of-two length required')
    even, odd = fft(a[::2]), fft(a[1::2])
    z = [cmath.exp(-2j*math.pi*k/m)*odd[k] for k in range(m//2)]
    return ([even[k]+z[k] for k in range(m//2)]
            + [even[k]-z[k] for k in range(m//2)])

def ifft(a):
    return [v.conjugate()/len(a) for v in fft([z.conjugate() for z in a])]

def maxerr(a, b):
    assert len(a) == len(b)
    return max(abs(u-v) for u, v in zip(a, b))

before = digest(x)
X, Y = dft(x), fft(x)
expected = {5: -64j, 13: -32j, 115: 32j, 123: 64j}
assert maxerr(X, Y) < TOL
assert maxerr(Y, [expected.get(k, 0j) for k in range(N)]) < TOL
peaks = sorted(range(1, N//2), key=lambda k: abs(Y[k]), reverse=True)[:2]
assert peaks == [5, 13]
assert maxerr([2*abs(Y[k])/N for k in peaks], [1, .5]) < TOL
assert abs(sum(v*v for v in x)-80) < TOL
assert abs(sum(abs(v)**2 for v in Y)/N-80) < TOL
reconstruction_error = maxerr(x, ifft(Y))
assert reconstruction_error < TOL
# Magnitudes alone cannot distinguish x from -x.
assert maxerr(list(map(abs, Y)), list(map(abs, fft([-v for v in x])))) < TOL
# Drop the 13 Hz component and its conjugate partner.
Z = Y.copy()
Z[13] = Z[115] = 0j
filtered = ifft(Z)
rmse = math.sqrt(sum(abs(a-b)**2 for a,b in zip(x,filtered))/N)
assert abs(rmse-math.sqrt(0.125)) < TOL
assert digest(x) == before
print('peaks:', [(k*fs/N, 2*abs(Y[k])/N) for k in peaks])
print('DFT/FFT max error:', maxerr(X,Y))
print('reconstruction max error:', reconstruction_error)
print('filtered RMSE:', rmse)
print('numeric assertions passed')
```

The absolute tolerance of 1e-9 is fixed for this small double-precision fixture. It is not a universal numerical tolerance. Larger or differently scaled signals require an error policy justified by precision, scale and algorithm.

## 7. Cross-plane evidence and residual

SPEC-003 distinguishes observations from derivations. The synthetic samples are the root fixture evidence, marked SIMULATED; the DFT and FFT outputs are DERIVED records with the same root lineage. Neither algorithm creates an independent observation. Agreement between them supports a numerical implementation check, not independent confirmation that a real physical source contains two oscillators.

| Comparison | Decision | Interpretation |
|---|---|---|
| DFT vs FFT complex coefficients | COMPARABLE under the same convention | Numerical algorithm consistency |
| Original samples vs inverse-transformed full spectrum | COMPARABLE after reconstruction and alignment | Reconstruction residual |
| Original sample amplitude vs raw coefficient magnitude | NOT_COMPARABLE as a direct subtraction | Different coordinate and normalization semantics |
| Full reconstruction vs filtered reconstruction | COMPARABLE for the declared time-domain error question | Intentional information-removal residual |

For reconstruction, define `r[n] = x[n] - x_hat[n]`. Its maximum absolute magnitude is the numerical oracle. For the filtered spectrum, the removed component is `0.5 sin(2π13n/128)`, so the expected RMSE is `sqrt(0.125)`, approximately 0.353553. This residual is intentional, not a failure of the FFT.

A large unexpected residual should trigger localization: normalization, bin ordering, phase loss, stale sample revision, truncation, numerical precision, or a faulty inverse transform. It does not immediately falsify the Fourier theorem or identify a physical cause.

## 8. Computational relay and authority

A frequency-plane OUTPUT can be relayed to a time-domain reconstruction operation, with the source snapshot, coefficient schema, normalization and evidence references preserved. The target operation validates the payload and returns a new derived output. The relay is READ_ONLY with respect to the native signal. An optional filtered signal may be registered as a new object or proposed as a delta, but never silently replace the source.

```text
frequency-plane@1 -- OUTPUT(full-complex-spectrum) --> reconstruction
reconstruction -- OUTPUT(reconstructed-samples) --> time-domain comparison
comparison -- RESIDUAL(reconstruction-error) --> diagnostic operation
```

The chain is bounded by a root execution budget and a declared stop condition. Repeated reconstruction does not add independent evidence. An unsupported operation must return UNSUPPORTED_CAPABILITY. A stale projection must remain labeled as belonging to its original snapshot or be recomputed under an authorized new snapshot.

This is a computational dependency, not evidence of real-world causality.

## 9. Counterexamples and limitations

The exact-bin fixture is intentionally favorable. It must not be generalized without testing the following cases.

| Perturbation | Expected issue | Appropriate response |
|---|---|---|
| 5.5 Hz component in a one-second record | Spectral leakage | Compare windows and estimators; report resolution and bias |
| Frequencies above Nyquist | Aliasing | Preserve acquisition assumptions; do not infer original frequency uniquely |
| Short transient | Global spectrum obscures event timing | Retain time-domain or time-frequency plane |
| Magnitude-only projection | Phase ambiguity | Declare non-invertibility |
| Noise or weak components | Uncertain peak identification | Calibrate detection and false-positive rates |
| Nonstationary signal | Global components may not describe local behavior | Evaluate STFT or other localized representations |

Zero padding may interpolate the sampled spectrum but does not by itself increase the underlying resolving power of a fixed observation interval. Windowing changes the spectral tradeoffs and requires appropriate amplitude calibration. A new representation can expose some properties while obscuring others.

## 10. Baselines and lifecycle evaluation

A fair experiment compares methods for the same task, accuracy and observation scope. Candidate baselines include direct sinusoidal correlation at known frequencies, a Goertzel-style selected-bin calculation, direct DFT, optimized FFT and a time-domain estimator where appropriate. For a few known frequencies, a full FFT may be unnecessary. For repeated broad spectral queries, a cached spectrum may be useful if source revisions remain stable.

Measure transform construction cost, query cost, update and invalidation cost, storage, reconstruction error, detection precision and recall, and end-to-end latency. Include source acquisition costs when comparing different observation schemes. Separate cold and warm execution, and record hardware, implementation, numerical precision and workload.

A simple cost-only model is `gain(H) = H*(C_baseline-C_query-C_maintenance)-C_build`, for H equivalent queries with stable assumptions. If the per-query saving is nonpositive, repetition cannot amortize positive construction cost. Quality and authority are hard gates, not terms that may be traded away silently. SPEC-004 provides the general validation and publication contract.

No runtime benchmark is claimed by the numerical fixture. Its purpose is semantic and numerical conformance, not demonstrating that MPOI outperforms established signal-processing libraries.

## 11. Organizational plane discovery as a MET problem

Suppose a system repeatedly receives oscillatory signals and struggles to separate components using its native time-domain representation. The organizational residual may motivate a candidate transformation plane. However, poor performance may also arise from inadequate sampling, noise, an inappropriate estimator or insufficient budget. Localization should precede a structural proposal.

A candidate MET method unit could record the task signature, prerequisites (sampling metadata, finite record), transformation method, output semantics, expected utility, known failure modes and validation procedure. It could propose a frequency plane, a selected-bin method, a time-frequency plane or no change. CDE then evaluates the proposal on separate validation tasks under fixed resource and quality constraints. A failed candidate is retained as an explicit leftover or rejected; it is not automatically published.

The meaningful research question is whether a system can learn when and how to construct useful representations, not whether a hard-coded rule that always invokes FFT constitutes autonomous mathematical discovery.

## 12. Proposed conformance checks

| ID | Check | Expected outcome |
|---|---|---|
| FT01 | Exact-bin spectral oracle | Four nonzero complex bins within tolerance |
| FT02 | DFT/FFT substitution | Equivalent complex coefficients under identical conventions |
| FT03 | One-sided amplitude | 1 and 0.5 at 5 and 13 Hz |
| FT04 | Parseval | Both finite-record sums equal 80 within tolerance |
| FT05 | Full inverse | Reconstruction max error below tolerance |
| FT06 | Magnitude-only counterexample | Equal magnitudes for x and -x; no unique inverse |
| FT07 | Intentional truncation | RMSE equals sqrt(0.125) within tolerance |
| FT08 | Native preservation | Sample digest unchanged |
| FT09 | Unsupported CALL_ECHO | Explicit UNSUPPORTED_CAPABILITY |
| FT10 | Evidence lineage | DFT and FFT share root sample evidence |
| FT11 | Incompatible metric comparison | NOT_COMPARABLE, no fabricated numerical residual |
| FT12 | Stale revision | Explicit stale status or authorized recomputation |
| FT13 | Resource exhaustion | Bounded termination and declared coverage |
| FT14 | Candidate plane publication | SPEC-004 validation and authority required |

FT01–FT08 are covered by the numerical code above. FT09–FT14 require an actual MPOI adapter and governance harness and remain proposed. These example-level checks complement rather than replace the specification-level conformance suite.

## 13. Brain-inspired constraints and research boundaries

The example supports a design lesson: do not assume that one native representation is the only useful computational organization. Biological sensory systems may employ multiple representations and selective responses, but this fixture provides no evidence that the brain implements a DFT or MPOI architecture. DBM is used here as a design discipline for questioning inherited programming assumptions, not as a biological proof.

A Fourier basis is mathematically precise; an associative or credit-risk plane need not be invertible, orthogonal or even expressible as a linear transformation. The shared MPOI abstraction is the explicit organization and computation contract, not a claim of mathematical equivalence.

## 14. Relay and reading path

- [Core research paper](../RP-001-Beyond-Mountain-Echo-Search.md): the nine Structural Deltas and three motivating paths.
- [SPEC-001](../specs/SPEC-001-Organizational-Plane-Kernel.md): plane descriptor, capabilities and reference transform fixture.
- [SPEC-002](../specs/SPEC-002-Native-Object-and-Plane-Interfaces.md): native authority and independent algorithms.
- [SPEC-003](../specs/SPEC-003-Cross-Plane-Evidence-Residual-and-Relay.md): alignment, lineage and bounded relay.
- [SPEC-004](../specs/SPEC-004-Plane-Discovery-and-Constrained-Evolution.md): candidate discovery and validation.
- [EX-002](EX-002-Mountain-Echo-Search-as-a-Secondary-Organizational-Plane.md): localization by reorganization (planned).
- [EX-003](EX-003-CDS-and-Cross-Plane-Credit-Risk-Revelation.md): external evidence and conditional comparison (planned).

For mathematical background, standard discrete-time signal-processing texts cover DFT conventions, spectral leakage, sampling and FFT algorithms. A foundational FFT reference is J. W. Cooley and J. W. Tukey, “An Algorithm for the Machine Calculation of Complex Fourier Series,” *Mathematics of Computation*, 19 (1965), 297–301, DOI: 10.1090/S0025-5718-1965-0178586-1. This is a background reference, not a systematic related-work review.

## 15. Closing principle

The Fourier transform illustrates how an alternative computational representation can reveal structure already present in a native object. The useful distinction is not merely between two algorithms, but between a representation, its algorithms, its evidence and its computational purpose.

**Preserve the source. Change the computational organization. Validate the gain without inventing new evidence.**
