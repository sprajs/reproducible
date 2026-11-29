# Formal verification for paper intake and cosmology experiments

Exploratory design note · 29 November 2026 · No implementation or roadmap change.

**Recommendation:** build a small library of regime-scoped recovery
contracts. A candidate theory should explain what established behaviour it
recovers, what it cannot yet be compared against, and which measurements
could distinguish it. Start with two contrasts that can fail for different
reasons, not with an attempt to formalise all of physics.

## 0. Invert the starting point: recover what physics already gets right

**A new theory owes a recovery argument, not a proof of nature from first
principles.** Start with reliable, scoped results and work backwards: what
must a candidate reproduce, in which variables and regimes, with what accuracy?
The rules of the checker can still be foundational. The *direction of the
research* is from dependable phenomena and effective models towards candidate
explanations. Recovering the registered observables does not require
copying an incumbent's ontology, coordinates or untested extrapolations.
Demand recovery of specific theory structure only where that obligation is
explicitly justified. This is not a claim about how all Lean developments work:
[Physlib's existing strategy](https://arxiv.org/abs/2603.08139v2) already
formalises physics from useful intermediate starting points.

Call the reusable entries **recovery contracts**. “Axiom” is appropriate only
when a statement really is assumed in a derivation. A contract can instead
contain three differently qualified objects:

| Object | Example | Evidence and use |
| --- | --- | --- |
| Conditional mathematical result | Newtonian acceleration in a declared weak-field, slow-motion approximation | Proof under declared assumptions; reused without repeating the proof. |
| Effective-model benchmark | Spherical exterior gravity on a bounded weak-field domain | Published model, parameter conventions and quantitative domain/accuracy contract; can be revised. |
| Empirical anchor | Cassini radio-tracking result under its observation/fit model | Versioned data or source summary, observation operator, likelihood or uncertainty and nuisance treatment. Not a premise asserting nature is exactly equal to its central value. |

Keep three artefacts separate: a **contract** supplied by the library; an
**adapter** by which a candidate derives a shared observable, with units,
frames and domain; and a **certificate or evidence report** for the pair.
An adapter maps the candidate's parameter space into the anchor's observable
space. In the other direction, it pulls a tolerance set or likelihood back
onto the candidate's parameters. Build the required tests backwards from
predeclared phenomena; do not merely check the claims a candidate volunteers.
For a local recovery check, one possible contract is

> On a predeclared domain D and for declared admissible parameter values, the
> candidate's observable, after the reviewed bridge, differs from the
> effective reference by at most ε_R(x), in a stated norm or distance.

The certificate can be asymptotic (with explicit quantities held fixed and
assumptions on the approach to the limit), finite-domain, or both. A proof
that the limit is right tells us nothing by itself about the error at a
particular finite scale. A result on one path through a multiscale limit
does not establish uniform recovery. Regimes overlap and need not be nested.
For example, in local inertial coordinates the metric is Minkowskian and
its first derivatives vanish at an event, but finite tidal effects remain.
Special relativity applies throughout a genuinely flat spacetime in the
appropriate coordinates, not throughout arbitrary finite curved regions. Newtonian
motion is a different weak-field/slow-motion limit. A real near-Earth
measurement also depends on rotation, altitude, mass distribution, tides
and the instrument: do not turn a spherical idealisation into an exact
measured g.

### A worked contract: a finite Newtonian recovery check from GR

Take the exact exterior Schwarzschild solution for a spherical, isolated
mass and a **static** observer at areal radius r. This is the magnitude
of the support acceleration (what the static observer's accelerometer
reads), not the proper acceleration of a freely falling body, which is zero.
Set x = 2GM/(rc²) and lapse N = sqrt(1 − x). The proper radial distance
satisfies dℓ = dr/N, so the static support acceleration is
a_GR = c² d(log N)/dℓ = c² dN/dr = (GM/r²)/N. Compare the same idealised
magnitude with a_N = GM/r². For M > 0 and 0 < x ≤ δ < 1, monotonicity
gives (with x = 0 understood as the continuous limit of the ratio)

    0 ≤ a_GR/a_N − 1 ≤ (1 − δ)^(-1/2) − 1.

For example, δ = 10⁻⁶ gives a relative bound below 5.00001 × 10⁻⁷.
This is a finite-domain bound under a reviewed observable mapping, not a
claim about measurement uncertainty or all Newtonian dynamics. Check
x outside the domain as a refusal, not as a GR failure. Comparing this
with an orbit or an accelerometer in free fall would be a bridge error.

Now add a constraint that the same Newtonian recovery does not settle.
In the standard static, weak-field parametrised post-Newtonian metric,
the leading g_tt potential fixes slow-body Newtonian motion while γ
controls spatial curvature per unit mass. With u = GM/(ρc²), isotropic
radial coordinate ρ, and common metric coupling for matter and light, a null
trajectory has c dt = [1 + (1+γ)u + O(u²)] dℓ. At fixed leading geometry and
mass calibration, γ = 0 can pass the slow-body check but yields half GR's
leading gravitational light-time excess. An explicit negative fixture is
the static metric ds² = −exp(−2u)c²dt² + dℓ² with Euclidean spatial geometry.
Its lapse exp(−u) gives exactly GM/ρ² for static support, so it also passes
that finite recovery contract. Its γ is zero. This is a kinematic test
fixture, not a vacuum GR solution or a complete replacement theory. [Cassini](https://doi.org/10.1038/nature01997)
actually tracked a **two-way radio frequency shift** near conjunction; the
inferred γ − 1 = (2.1 ± 2.3) × 10⁻⁵ is conditional on the fit. The
[light-time analysis](https://tf.nist.gov/general/pdf/2453.pdf) also shows
why one must budget geometry-enhanced higher-order corrections rather
than assuming every term of order u² is negligible. Do not compare the
toy leading delay directly to the tracking data. A dispersive, screened
or non-PPN candidate needs its own observable mapping; it is unassessed,
not automatically excluded. “Recovers Newton” and “recovers weak-field
observations” are different promises.

A second negative fixture has a correct asymptote and the *wrong finite
behaviour*. For an ideal point-source potential
Φ = −GM[1+α exp(−r/λ)]/r, the fractional correction to the signed inward
force, with fixed calibrated GM, is α(1+r/λ) exp(−r/λ). At fixed finite α and
λ > 0 it vanishes as r/λ tends to infinity, yet at r = λ
it is 2α/e, about 7.36% for α = 0.1. At small r/λ the leading correction can
instead masquerade as a rescaling of GM: matching the *shape* is not
matching the absolute calibration. [Actual submillimetre experiments](https://arxiv.org/abs/2002.11761)
measure torque from extended patterned masses, not this ideal point-force
curve. Admit the symbolic recovery test; refuse the experimental transfer
until an apparatus response is supplied.

### What it means to satisfy many anchors

- **Compare like with like.** A source may publish a fitted summary rather
  than raw data. Preserve the release, units and axes, calibration, selection,
  model used for compression, declared exclusions and independence assumptions.
  Carry numerical, truncation and mapping error separately from statistical
  noise; propagate bounded unknown signs conservatively absent independence.
  For example, [Planck's H₀ = 67.4 ± 0.5 km/s/Mpc](https://arxiv.org/abs/1807.06209)
  is a base-ΛCDM-conditioned inference, not a model-independent observation
  a replacement cosmology must reproduce. Use an applicable CMB likelihood
  and forward model instead. Do not count that derived H₀ and the parent
  likelihood as independent evidence.
- **State the quantifier before fitting.** A uniform recovery theorem,
  existence of a viable parameter point, and robustness across plausible
  parameter values are different. For one theory with globally shared
  parameters, seek a common setting across the applicable contracts, or
  compare predictive likelihood with the same parameter/nuisance model.
  Do not fit each anchor with a separate value and call that a joint pass.
  Environment-dependent parameters are allowed only through a declared
  theory mapping with its own testable consequences.
- **Separate compatibility from discrimination.** With scoped, comparable
  observations, use a prespecified fit or prediction check with covariance,
  nuisance parameters and explicit calibration/evaluation separation. An
  exact or certified conflict with a mathematical recovery obligation is not
  the same as statistical tension. Overlap of marginal bands is not a joint
  compatibility test; correlated errors can make a contrast more or less
  informative. Dependent summaries cannot be counted as separate votes.
  A candidate can pass the catalogue and still be underdetermined. Ask where
  two viable candidates diverge *after* nuisance effects and numerical
  uncertainty, then ask if a feasible observation achieves prespecified power.
- **Expose coverage instead of saying “all measurements”.** Declare the
  retrieved applicable contracts, unimplemented bridges, excluded regimes,
  dataset ancestry and whether a test was held out. Declare the candidate's
  claimed scope before testing. An explicitly low-energy effective model
  need not address the early universe; a purported unification that omits a
  covered, established sector is incomplete, even if what it does cover passes. Return a witness or parameter exclusion only at the granularity supported by the evidence.
  Maintain superseded versions and conflicting observational anchors with
  provenance; never use disputed estimates as hard universal constraints.

For a minimal joint-compatibility check, after defining the data and
error convention, let A_i be the set of shared theory and calibration
parameters for which anchor i passes its prespecified test. Private
nuisance variables may be treated inside their own anchors under the
declared procedure. A genuinely shared nuisance must stay in the common
witness until after joining the constraints; separately profiling it for
each anchor can produce a spurious pass. Reporting each A_i as nonempty is not the same as
showing their intersection is nonempty. For instance, two hypothetical
anchors for the same constant θ might restrict it to [0.9, 1.1] and
[1.9, 2.1]; each is individually satisfiable and no common θ satisfies
both. This is an exact statement about two declared acceptance sets,
**not** a globally calibrated rejection probability. The anchors could
be in tension with each other, or share a mismodelled calibration. For
example, repeating the same source in two summaries does not reduce
its uncertainty by sqrt(2). Estimate joint significance only under an
explicit, validated joint observation model. A failed optimiser is not
a family exclusion: a trial point gives an *upper* bound on the best
achievable discrepancy. To exclude the whole admissible family by a
threshold requires a valid *lower* bound exceeding it or an equivalent
calibrated procedure.

A complementary Gaussian fixture has independent measurements y = (0, 2)
with σ = 0.1 each, both predicted to have one common mean θ. Per-anchor
fits are perfect; the joint minimum is χ² = 200 at θ = 1. The contrast
cancels any common additive offset. If instead each prediction can carry
a separate deterministic error of up to b, the least possible
standardised contrast discrepancy is max(0, 2 − 2b)/sqrt(0.02).
This is a regression case under declared assumptions, not a general
threshold for real observations. Multiple marginal intervals also do
not define a globally calibrated test.

A one-number example makes the distinction concrete. For a fixed candidate
parameter point, suppose a calibrated measurement is Gaussian with known
σ, and an additive systematic is only bounded by B. If the exact prediction
lies within ε of the numerical output μ̂, the smallest residual allowed by
these two bounds is max(0, |y − μ̂| − B − ε). A two-sided Gaussian threshold
applied to that worst-case-for-rejection residual is conservative under the
stated assumptions: rejecting despite the allowance implies rejecting at
the true admissible mean as well. This is a rule for one prespecified
observation and fixed theory point, not a fitted-model or multiple-test
p-value. B and ε are bounds, not independent Gaussian variances to add
in quadrature. A vector case needs covariance, shared nuisance variables
and a valid inference or optimisation procedure.

Likewise, bounded approximation is not transitive at a fixed threshold.
If A is within ε₁ of B and B within ε₂ of C under the *same* metric and
on a compatible domain, the direct bound is at best ε₁ + ε₂ absent
additional information. Nontrivial observable maps require their own
stability bounds before these errors can be combined. For a mapping with
Lipschitz bound L on the relevant common domain, a propagated error is at
most L times the upstream bound plus the stated downstream bound. This is
a rule for deterministic errors, not for composing confidence levels. A useful catalogue
therefore preserves attribution, path and scope, not a global “equivalent”
flag.

The library also needs to say what **all the passes leave unconstrained**.
As a deliberate mixed-regime fixture, let x and y be dimensionless controls
and F_λ(x,y) = F₀(x,y) + λxy. Every λ passes the full x = 0 and y = 0 axes,
yet at x = y = 1/2 the discrepancy is λ/4. Two independently successful
limits need not constrain their interaction. This is an exact coverage gap,
not a failure of the model. A useful next experiment varies both controls
and forecasts the uncertainty and cost needed to identify a scientifically
meaningful λ. A family with λ arbitrarily close to zero cannot be
uniformly distinguished at finite precision. Reserve equivalence claims
for proven observational equality under the stated model, or an uncertainty
region lying wholly inside a prespecified meaningful equivalence tolerance
at stated coverage. Failure to distinguish is neither.

### Gate the first implementation on an informative failure

Implement nothing in this proposal. If selected later, use a small
handwritten manifest first: a few small gravity contracts and one real cosmology experiment. A useful first report should distinguish:

| Trial | Expected output |
| --- | --- |
| Schwarzschild static support, matched Newtonian reference, x ≤ δ | Bounded recovery on exactly that domain, not a numerical orbit or terrestrial measurement test. |
| Static exponential lapse with flat spatial geometry, γ = 0 | Newtonian anchor passes; the leading light-time prediction differs. The Cassini score is only meaningful after the tracking/data bridge is admitted. |
| Point-force model submitted directly against a torsion-balance release | Refuse experimental comparison and identify the missing torque forward model; retain the meaningful analytic limit check. |
| Two separately fitted but incompatible toy parameter sets | No joint witness at the declared threshold. Do not assign a p-value without a joint sampling model. |
| DESI model with a missing ruler/axis bridge | Preserve the realizable geometry check and block the actual BAO score. With the bridge supplied, report conditional compatibility or tension, not validation of the early-universe theory. |

Measure whether the audit catches deliberate wrong bridges and shared-nuisance
fixtures without falsely rejecting an out-of-scope model. Freeze the list of
obligations from the claimed phenomena before inspecting a candidate's outputs;
otherwise it can appear strong by only reporting what it can compute. Report
the coverage list and status per anchor, not a percentage-of-physics score.

**First real cosmology contract: prove what DESI BAO cannot identify.** In a
flat FLRW distance-ratio bridge with fixed positive dimensionless E(z) and
independently supplied positive drag ruler r_d, D_H and D_M are proportional
to 1/H₀. D_V = [z D_M² D_H]^(1/3) scales the same way. Under
(H₀, r_d) → (s H₀, r_d/s), s > 0, all three released distance ratios are
identical: they depend on H₀r_d, not the two factors separately. Thus the
predicted vector and any fixed-covariance Gaussian likelihood based on
those ratios are identical at every observed vector. This isn't a lack of
today's precision; no improvement in precision on those ratios alone
breaks this exact degeneracy under the declared bridge. The [DESI analysis,
equations 4–5 and section VI](https://arxiv.org/html/2503.14738v2)
identifies the ruler-conditioned quantities. The [existing DESI audit](../experiments/lcdm-baseline/README.md)
already has an H₀ scaling control for its own chosen supplied-drag-redshift
construction. Do not conflate that construction with treating r_d as an
independent parameter. Neither is a general symmetry of a full model with
fixed physical densities, a predicted r_d, or a changed E(z).

Make this a three-way regression: (i) scale H₀ and r_d inversely, expect
observable equivalence; (ii) scale only H₀, expect a changed ratio;
(iii) ask for a BAO-only absolute H₀ without giving a scale, expect
non-identifiability rather than a fitted answer. Ask for a CMB or growth
prediction from the same background bridge and expect unsupported, not
disproved. A genuinely independent scale measurement, or explicit
early-time calibration assumptions, changes the question. A theory that
changes the acoustic phase or shape may need a new analysis of the
clustering itself, not a comparison to the published distance-only
compression. [A DESI DR1 phase analysis](https://arxiv.org/abs/2412.05990)
illustrates that change of data interface. Equal ratios guarantee equal
scores only within the stated compression, not equivalent full-survey
predictions. This small
structural result is a stronger first test of the *recovery* idea than
rerunning the likelihood; keep the numerical certificate in section 4
as the companion implementation check.

An optional second case is the [released ladder](../experiments/released-ladder/README.md):
verify, from pinned input bytes, that a parameter column is isolated in
both the design and covariance and that its only response is zero, then
check which profile quantities survive fixing it. A changed row, a nonzero
response or a cross-covariance should trigger distinct results. Do not
infer the physical identity of a released column from its linear algebra.

The recovery direction is the correspondence principle made operational,
not a new law of physics. [The post-Newtonian framework](https://arxiv.org/abs/1403.7377)
already gives modular shared tests for a class of metric theories;
[effective-field-theory treatments of gravity](https://arxiv.org/abs/gr-qc/9405057)
already separate controlled low-energy predictions from unknown short-distance
physics; [Cobaya](https://arxiv.org/abs/2005.05290) already composes theory
predictions with likelihoods; [GAMBIT](https://arxiv.org/abs/1705.07908) is an even closer
precedent for combining model hierarchies, observables and constraints.
[Contur](https://hepcedar.gitlab.io/contur-webpage/datasets/index.html)
curates fiducial measurements and overlap pools for model reinterpretation;
[SModelS coverage](https://smodels.readthedocs.io/en/stable/Coverage.html)
distinguishes a matching topology from an actually tested parameter point.
The proposed contribution is a versioned,
auditable **bridge between these layers**: attach a formal or bounded
recovery argument to the exact observable and evidence it is supposed to
support, and make reasons for abstention usable. [Recent physics-formalisation
work](https://arxiv.org/abs/2610.14059) explicitly recognises that checking
a derivation cannot check that its definitions capture the intended
physics. That gap is a design requirement, not a problem a proof backend
can paper over. No priority claim is made. Where available, prefer the
[published likelihood](https://arxiv.org/abs/2109.04981) over reconstructing
a likelihood from a headline interval whose conditioning is unclear.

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
