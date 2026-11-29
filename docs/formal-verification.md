# Formal verification for paper intake and cosmology experiments

Exploratory design note · 29 November 2026 · No implementation or roadmap change.

**Recommendation:** start with a claim-by-claim audit and an independently
checkable numerical certificate for one existing experiment. Then try comparing
two models on a shared observable. Build the reusable checks from those cases,
not a generic verifier that promises to pass or fail entire papers.

## 1. What the verdict means

A checker can establish that a precise result follows from declared assumptions,
or exhibit a witness against a universal claim as written. It cannot establish
that the assumptions describe nature, that a catalogue is unbiased, or that an
author's prose was translated faithfully. Treat the latter as a separate
review obligation. “Ran successfully”, “reproduced a number”, “proved a
conditional theorem”, and “supported by data” are distinct evidence states,
not progressively stronger labels on a single axis.

Make these boundaries visible in the output. For example:

- **Checked conditional result:** proof checked, with assumptions and version.
- **Checked conflict:** an applicable named check failed, with an exact
  witness or certified enclosure and the premises under which it conflicts.
- **Out of scope:** the rule's applicability conditions do not hold.
- **Missing bridge or formalisation:** the rule might apply, but the mapping,
  theorem, or observational asset is missing. No verdict.
- **Unassessed:** no applicable checker or reference entry is known.
- **Unresolved:** proof search timed out, the bound is too loose, or the
  evidence does not decide the question. Not a refutation.
- **Empirical comparison:** report dataset, estimand, likelihood, selection,
  calibration and dependence assumptions, with diagnostics. Not a proof.

Do not publish an overall “theory verified” badge. An apparent conflict can
point to a real inconsistency, a translation error, different boundary
conditions, or a missing applicability assumption. Report which was checked.

## 2. Paper intake and reusable checks

Extract a small claim graph from a pinned arXiv version: source claims and
their scopes, independent premises, derived claims, algorithm steps and
observables. Each record should contain the source version and equation or
page, exact proposed proposition, units and frames, quantified domain and
boundary cases, dependencies, artefact/version pins, the reviewed translation,
and a reproducible check, witness, or unresolved reason. An agent can draft
candidate statements, look for counterexamples, and propose proofs. A reviewer
must check the source-to-statement bridge; a checker should reject unreviewed
axioms or placeholders in a claimed certificate. Preserve meaningful failed
attempts and corrections separately from valid results.

Start the reference library with *checks*, not a list of theories that are
presumed true in all domains. Examples: a units/frame conversion, a limiting
case, a symmetry or conservation law in a stated regime, a positivity
condition, a numerical domain and uncertainty bound, or an empirical constraint
with a source likelihood. Every entry needs a versioned source, an explicit
applicability predicate, and a declared map between the new paper's quantities
and the reference quantities. Similar names or dimensions are not a bridge.

### Architecture: a claim graph, not a single proof language

Use typed nodes for source statements, mathematical definitions, physical
assumptions, model-to-model bridges, numerical results and empirical tests.
Label edges as deduction, approximation, semantic mapping or evidence:
only reviewed deductions compose directly as proof. To use an approximation
or bridge inside a proof, supply a checked bound or mapping lemma. An
approximation edge carries an error
budget; a bridge carries the convention and applicability review; an evidence
edge carries data/model provenance. A versioned check entry supplies input
roles, a three-way applicability rule, a backend, and interpretation of its
result. Backends can be Lean, exact symbolic identities, interval certificates
or reproducible statistical diagnostics. The common interface records what
each backend established without pretending they have the same guarantee.
An agent can retrieve possible checks and draft bridges, but retrieval or
agent consensus is not a check. Publish the checked subgraph, not a score
derived from how many nodes passed. Keep derived audit obligations visibly
distinct from assertions actually made in the paper.

### Worked intake: “the model recovers ΛCDM and changes a BAO observable”

Treat this as two claims attached to a generic paper, not to a specific
author. First ask whether its prose claims exact equality, an asymptotic
limit, or agreement to a tolerance. Those need different checks. A finite
off-limit disagreement does not disprove a limit. Prove the actual limit
or use an admissible approaching sequence whose discrepancy stays bounded
away from zero; endpoint substitution alone needs continuity or a justified
extension.

| Claim or bridge | Small obligations | First evidence to ask for |
| --- | --- | --- |
| Background limit | Declare the domain, map density parameters, check flat closure and the H₀ normalisation, take the stated parameter limit, then compare the two E² expressions. | Symbolic or Lean proof of the equality; an exact counterexample satisfying the premises if it fails. |
| Distance consequence | Establish positive E on the shared redshift interval, the same curvature convention and distance definition, then use equality of integrands to transfer equality to the integrals. | Reuse checked integration and positivity lemmas. If a curvature convention differs, the bridge needs repair, not a new observation. |
| BAO-ratio consequence | Add a nonzero ruler, matching drag physics or an explicit supplied ruler, matching D_M versus D_H versus D_V tags and the same axis mapping. | A missing ruler bridge leaves the BAO consequence unverified even if the background limit passes. |
| Detectable deviation off the limit | Freeze the observable and parameter domains, enclose predictions and numerical errors, then compare under a declared released likelihood. | A numerical certificate for the predicted gap; separate evidence for empirical power after nuisance treatment. |

For a minimal worked leaf, assume E(z) = H(z)/H₀, z ≥ 0,
nonnegative flat densities summing to one, separately conserved
constant-w dark energy, and the same matter/radiation definitions.
Then E_w²(z) = Ω_r(1+z)⁴ + Ω_m(1+z)³ + Ω_de(1+z)^{3(1+w)}.
At w = −1, the final factor equals one because 1+z > 0; identify
Ω_de with Ω_Λ to recover the reference. This is also a limit: on a
compact z interval the exponent 3(1+w)log(1+z) tends uniformly to
zero, so its exponential tends uniformly to one. On the shared flat,
nonnegative-density domain and for w close to −1, E stays bounded
away from zero on that compact interval. The positive-root and inverse
maps therefore preserve uniform convergence, as does integration over
the bounded redshift interval. The transfer to E assumes the expanding
branch. A passed algebra check says
nothing about perturbations, drag physics or data agreement. If
a candidate instead claimed equality of the backgrounds for all w,
z = 1, Ω_m = Ω_de = 1/2, Ω_r = 0 and w = 0 gives E² = 8 rather
than the reference E² = 9/2. This witness rejects that universal claim,
not constant-w cosmology. These are illustrative reasoning steps, not
reported machine-checked results.

For each retrieved library check, use three-way applicability:
**established**, **excluded**, or **unknown**. Route only established
checks to execution. Report excluded checks as out of scope and unknown
checks with the exact missing assumption or mapping. Then check that the
premises are jointly admissible where possible (e.g. provide one witness or
report vacuity as a concern); a theorem from contradictory assumptions is
not positive evidence. A useful report shows the small dependency chain
from source to verdict and preserves the first blocked dependency without
suppressing independently checkable siblings.

### Boundary-case fixture: a theorem that should not fire

Inspired by the [two-Higgs-doublet audit](https://arxiv.org/abs/2603.08139v2),
use this synthetic regression, not a substitute for that paper's potential.
Test the universal claim that a nonnegative leading quartic guarantees
boundedness below for a degree-four polynomial on R². A sufficient library
rule for a *strictly* positive leading quartic on the unit circle is
inapplicable to x⁴. A separate checker can refute the universal claim using
V(x,y) = x⁴ − y²: at (0,t), V = −t² tends to −∞. But V(x,y) = x⁴ + y² is
bounded below with the same leading quartic; the vanishing direction alone
is not an instability verdict. With only a numerical hint and no checked
witness or bound, report unresolved. With no applicable library match,
report unassessed, not incompatible. These cases test whether the system
abstains for the right reason as well as whether it finds a conflict.

Contribute missing checks with a narrow proposition, citations and explicit
premises; include one intended passing case, one failing or out-of-domain
case, and any reusable proof or certificate. Review semantics separately from
check execution. Version changes in meaning and replay dependent checks;
never silently replace a failed rule or loosen a tolerance to get a pass.

### Real paper audit: two-Higgs-doublet stability

[Tooby-Smith v2, §5](https://arxiv.org/pdf/2603.08139v2) analyses condition C
underlying Theorem 1 of the 2006 paper. Separate the necessary and
sufficient directions rather than marking the whole paper wrong. In the
reduced domain ‖k‖ ≤ 1, the proposed sufficient condition requires J₄ ≥ 0
and J₂ ≥ 0 wherever J₄ = 0. The paper's example has
J₄ = (1 − k₁)² and J₂ = k₂ (equations 23–24). The premise checks split:
a square is nonnegative; if it vanishes then k₁ = 1, so the ball constraint
forces k₂ = 0. That establishes the premise for this potential.

The conclusion is a *uniform* lower bound over all field values. To
check the failure without performing a numerical search, use equation 19
with Φ₁ = (t, 0), Φ₂ = (t − i, 0) for real t ≥ 0. The imaginary part of
Φ₁†Φ₂ is −t, and ‖Φ₁ − Φ₂‖⁴ = 1, so V = 1 − 2t tends to −∞.
This direct substitution is a paper-specific algebra cross-check, not
a new Lean run. The paper gives its own formal witness and reports the
checked conjunction in Result 30. Together the nodes are: source condition,
physical-domain bridge, premise proof, potential evaluation, unboundedness
witness, scoped conflict. A search restricted to rays with a fixed field
direction can miss the conflict: the direction of this sequence changes
while approaching the marginal direction. The necessary direction survives;
unrelated results in the original paper are not adjudicated.

## 3. Put the work where it belongs

| Repository | Proposed responsibility | Keep out |
| --- | --- | --- |
| [Prospector](https://github.com/sprajs/prospector) | Extend the existing candidate handoff with a claim/source map, precise hypotheses, candidate applicability bridges and explicitly missing pieces. See its [record conventions](https://github.com/sprajs/prospector/blob/main/docs/records.md). | Running or qualifying the experiment. |
| [Irreducible](https://github.com/sprajs/irreducible) | Own reusable statements about physical equations, units/roles and numerical kernels. Attach independently checkable error evidence to a named implementation/domain where feasible. Reuse the [scientific contracts](https://github.com/sprajs/irreducible/blob/main/docs/scientific-contracts.md). | Source-specific empirical conclusions and paper triage. |
| Reproducible | Own exact source/input lineage, executable identity, experiment-specific assumptions, independent replay, evidence classification and concise report. Reuse [experiment conventions](experiments.md). | Reimplementing production physics or treating a successful run as observational qualification. |

Do not add a schema or shared framework until at least two cases reveal what
is genuinely reusable. Existing records are evidence and design inputs, not an
assertion that any proposed check here has been executed.

## 4. First pilot: certify a narrow piece of the existing DESI control

Use the [LCDM baseline reference audit](../experiments/lcdm-baseline/README.md),
not a new fit. It already has pinned 13-row DESI DR2 BAO mean and full covariance
bytes, a fixed flat massless-radiation model and supplied drag redshift, and
an independent Decimal GL8/LDLT comparison with the native calculation.
The BAO entries are released fitted summaries, not raw observations. The
fixed point, synthetic drag and release conditioning must survive into the
verification report. This does not recover the full Planck model or posterior.

1. **Exact statement.** On the ordered 13-dimensional basis, let the real
   covariance satisfy C = LDLᵀ with unit lower-triangular L and strictly
   positive diagonal D. If Lz = r, then q = rᵀC⁻¹r = Σ zᵢ²/Dᵢ ≥ 0.
   State the residual convention, factor assumptions and invertibility; do
   not drop a row or add jitter to obtain positivity. If checking the
   normalised density too, give the determinant/normalisation relation its
   own statement. A positive-pivot certificate for the parsed matrix, with
   exact rational semantics or sound enclosures, is separate from the
   conditional theorem. An SPD matrix alone says nothing about data provenance
   or whether a Gaussian likelihood is adequate.
2. **Bind to one actual output.** Pin the original mean/covariance hashes, row
   identities, parsed-number convention, request, model and executable. Start
   with either one quadrature-derived ratio or the quadratic itself on pinned
   residual inputs. Treat truncation, rounding, ratio denominator bounds and
   data representation as distinct contributions. A directed interval or
   proved quadrature remainder must cover the integral; Decimal refinement is
   a useful comparison, not a proof of a remainder bound. [Gappa](https://gappa.gitlabpages.inria.fr/)
   can help with bounded arithmetic expressions; do not claim it certified
   the adaptive production path merely because it checked a formula or a
   reference expression. Where needed, compare the emitted native result with
   a certified enclosure for the exact target. A check at one point is not a
   global certificate for the kernel.
3. **Acceptance and negative controls.** Predeclare an error allocation from
   the existing experiment. For a certified real target in [lo, hi], check
   max(|q_emitted − lo|, |q_emitted − hi|) against a fixed absolute allocation;
   mere overlap with an output tolerance window is not enough. A relative
   allocation needs a valid bound over the whole enclosure. This certifies
   accuracy only for the pinned numerical inputs, not the physical model.
   Swap mean-row identities while leaving covariance order fixed to exercise
   the lineage gate. Use a separate non-SPD test fixture to exercise numeric
   rejection. Keep the frozen reference replay and the original insufficient
   precision case. Report which gate rejected each case, provenance and what
   remains unproved. If the enclosure cannot meet the allocation, report
   unresolved rather than lowering the bar.

For Lean, pin the toolchain and dependencies, review the proposition and
check transitive axioms; no `sorry` or unreviewed axioms on a claimed result.
For other certificate formats, pin checker and certificate, record which
number semantics are used, and keep the trust boundary visible. No live run,
certificate, or dataset re-download was performed for this note.


The [released finite-box control](../experiments/released-box/README.md)
already demonstrates why certificate boundaries matter: its numerical
enclosures condition on a reported Gaussian completion, whereas
original-input accuracy and empirical qualification are separate gates.
Reuse that distinction rather than presenting interval work as new to
the repository.

## 5. Next pilot: from a verified difference to a useful observation

Compare flat ΛCDM and one explicitly conditioned flat constant-w background
on a narrow distance observable such as D_M(z), at predeclared positive redshifts.
Separate a fixed-parameter demonstration from a model-family comparison:
the latter needs parameter and nuisance boxes, and unconstrained constant-w
includes w = −1, so no uniform separation from ΛCDM can be claimed there.
A first demonstration can fix H₀, density mapping and radiation convention,
and explicitly compare w = −1 with a predeclared non-Λ value; then widen the
parameter/nuisance boxes. The existing
[conditional DESI comparison](../experiments/observational-cosmology/README.md)
already supplies a bounded CLASS ΛCDM/constant-w precedent; the new work
would be a certificate and a measurement-design question, not another fit.
For a BAO forecast the actual observable is a ratio such as D_M/r_d or
D_H/r_d, not the underlying distance alone. Without a supported drag-ruler
bridge the BAO comparison is blocked; the geometric distance theorem is
not. Do not silently carry over a ruler calibration, SN absolute scale,
or perturbation closure to an alternative model.

- **Certificate:** evaluate enclosures including numerical and relevant
  approximation bounds. Use a strict gap between intervals as a sufficient
  conditional separation test. Overlap means this certificate did not
  separate them, not that the models are equivalent. Subdivision or a
  correlated contrast can yield tighter bounds than independently
  enclosing each model.
- **Forecast:** with a declared observable, noise, covariance, selection,
  calibration and nuisance treatment, estimate distinguishability separately.
  For fixed Gaussian predictions with shared covariance, ΔμᵀC⁻¹Δμ gives
  a useful conditional separation score; it is not a detection probability,
  Bayes factor or fitted-model comparison. Actual survey design should
  include parameter degeneracy, conditioning, sampling and cost. A strong
  fixed-point difference need not survive refitting or correlated errors.
- **Output:** one small table per redshift or design with predicted gap,
  certified error, empirical/noise assumptions and non-separating regimes.
  State what measurement could distinguish these models at a declared error
  rate or power, conditional on the forecast, or why none in scope could.

## 6. External benchmarks and a stopping rule

- [Physlib](https://github.com/leanprover-community/physlib) and
  [Tooby-Smith’s two-Higgs-doublet counterexample](https://arxiv.org/abs/2603.08139v2)
  illustrate a real physics-paper audit. A benchmark would replay the original
  criterion and separately verify an admitted potential is unbounded below.
  Check the archived version and exact statement before calling a discrepancy
  a refutation. This is a benchmark, not a dependency or a claim that the
  method already works for arbitrary theories.
- [AI-Hilbert](https://www.nature.com/articles/s41467-024-50074-w) illustrates
  searching for a relation constrained by background axioms and data. A
  relation's derivability and its agreement with observations are separate
  questions.
- [Dark-energy survey forecast](https://arxiv.org/abs/1111.1870) illustrates
  model discrimination as an experiment-design problem, not a formally
  certified forecast. The interesting bridge is using error-bounded model
  predictions as inputs to that separate empirical calculation.

Stop the initial exploration after one reviewed proposition, one meaningful
negative control, and one bounded output attempt. Continue only if it exposed
a real ambiguity, caught an error, or produced an informative bound that the
existing independent replay did not provide. Track source-mapping corrections,
false conflicts on known near-misses, explicit abstentions and review time.
An agent generating more certificates is not success if the certificates
answer weaker questions or cost experts more time to interpret. The opportunity is not automated
peer review; it is making the parts of a paper that *can* be checked explicit
and making the limits of the check hard to miss.
