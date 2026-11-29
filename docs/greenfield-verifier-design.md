# Greenfield design: a verifier for physical correspondence and evidence

Design proposal only · 29 November 2026
Companion to [Formal verification for paper intake and cosmology experiments](formal-verification.md).
This describes a standalone project; it does not replace any of the three
existing repositories, change their roadmap, or implement a verifier.

## 1. Name the scientific objects, not the analogy

**Recommendation: call the collection the Reference Catalogue. Call its
empirical entries observational constraints, or experimental constraints
for laboratory results, and its theory-recovery entries correspondence
conditions.** Use `ReferenceConstraint` as an internal union name, not as
a claim that there is one official physics term for this heterogeneous
collection. “Recovery contract” is still a useful engineering nickname for
the executable package, not the scientific name of the evidence.

| Public term | Use it for | Don't use it for |
| --- | --- | --- |
| **Correspondence condition** | A specified relationship a candidate recovers in a named limit or finite regime, with a mapping, assumptions, and an exact identity or error bound. This is an operational use of the correspondence principle. | A measured number or an arbitrary universal requirement about a candidate's microscopic variables. |
| **Observational / experimental constraint** | A restriction inferred from data under stated assumptions: an admissible likelihood, interval, inequality, or a parameter bound tied to an observation model. | An unconditional statement that nature equals a central estimate. |
| **Measurement result** | Values attributed to a specified **measurand**, with the relevant information, including uncertainty when applicable. In astronomy call the predicted counterpart an **observable**. | Simulation output or a paper's model-conditioned parameter being described as directly measured. |
| **Reference value / benchmark prediction** | A quantity used for like-for-like comparison; qualify its origin as measured, conventional, independently calculated, or synthetic. | A ground-truth label for a favourite model, or a synonym for a likelihood. |

Metrology definitions: [VIM: measurand](https://jcgm.bipm.org/vim/en/2.3.html),
[measurement result](https://jcgm.bipm.org/vim/en/2.9.html),
[reference quantity value](https://jcgm.bipm.org/vim/en/5.18.html).
For examples in use, see [DESI DR2 observational constraints](https://arxiv.org/html/2503.14738v2)
and [tests of gravity and the post-Newtonian framework](https://arxiv.org/abs/1403.7377).
A mathematical fact used without proof is an axiom or assumption of that
derivation. A checked result is a theorem or lemma. Neither term describes
an observational limit with error bars. “Constraint” always carries its scope.
For example, the [VIM classifies standard gravity gₙ = 9.80665 m/s² as a
conventional quantity value](https://jcgm.bipm.org/vim/en/2.12.html).
It is not a measurement of local g everywhere on Earth. Encode origin
explicitly: convention, observation, model-conditioned inference, or
model/benchmark prediction. The words “reference value” cannot substitute
for that origin tag.

## 2. Project boundaries: Rust orchestrates, evidence decides

Start with **one Rust package with a library and a small CLI**, not a service
or a workspace of half a dozen crates. Keep module boundaries strict from
day one. Once two genuinely different domains need the same stable API,
extract a [Cargo workspace](https://doc.rust-lang.org/cargo/reference/workspaces.html)
with separate CLI, core and backend packages as warranted. Pin the toolchain
and commit the lock file. Do not reimplement Lean, a Boltzmann code, or a
general statistical inference framework.

    Cargo.toml  Cargo.lock  rust-toolchain.toml
    AGENTS.md  CONTRIBUTING.md
    src/
      lib.rs
      domain/       observable roles, quantities, axes, regimes, scope, IDs
      catalogue/    strictly versioned card loading, sources, manifest validation
      bridges/      small reviewed adapters from model output to observable
      evaluate/     applicability, proof/bound checks, numerical and statistical policies
      evidence/     result records, artifact identities, provenance, admission
      report/       stable machine report plus readable Markdown render
      bin/          thin CLI
    schema/         generated/checked versioned interchange schemas
    catalogue/      reviewed cards, licenses, source pins, small legal fixtures
    tests/          analytic controls, scientific refusal cases, end-to-end fixtures
    docs/           design decisions and scientific review policy

**Dependency rule:** `domain` does not read files or run solvers. Load and
validate inputs before evaluation. The evaluator takes typed inputs and
returns typed findings; neither the renderer nor the persistence layer can
change their meaning. Use explicit observable role, unit, frame, row axis
and selection compatibility checks. Dimensional consistency alone does
not make D_M and D_L interchangeable. Units can start as a small supported
set; consider [IVOA VOUnits](https://www.ivoa.net/documents/VOUnits/) when
interchanging astronomy data, without implying that arbitrary units are
already supported.

Use a few explicit public objects rather than a domain-specific language:
a `ScopeProfile` freezes obligation IDs and joint-use/dependence rules
before the candidate runs; a reference entry supplies the source and
applicability predicate; a case binds a reviewed adapter to one explicit
parameter/nuisance mapping; a receipt records separately what applied,
what executed and what evidence was established. The candidate cannot
shrink its obligation list by omitting unsupported outputs.

Versioned schema validation is a first gate, not semantic validation.
Reject unknown variants or unsupported schema versions and invalid
quantities; distinguish missing from zero and NaN/Inf from a numeric
result. In the first release, use a closed built-in set of adapters and
checkers, with an explicit checker ID; do not accept executable commands
from a card. Tools such as Lean or an interval checker may later produce
or check independently pinned certificates. Start with static offline
inputs and audited analytic controls. Distinguish an analytic derivation
reviewed in a PR, a machine-checked certificate, and a numerical test.
If the runner eventually invokes tools, use reviewed allowlisted adapters,
pin their build and configuration, and isolate execution from CI secrets.
No LLM in the trusted evaluator or in verdict-producing CI.

Suggested first commands: `validate` checks catalogue and referenced artifacts;
`audit` evaluates a frozen scope/run specification and emits a report;
`compare` checks compatibility before comparing two run results.
Only add `verify-certificate` when there is a real independently checkable
certificate. A valid scientific conflict is a completed audit outcome,
not an execution failure. Keep scientific statuses in the report, and
fail the process distinctly for malformed input, missing run requirements
or inability to produce a report.

## 3. Store evidence so a later comparison has something to mean

Start with a small file repository, not a database. Separate the human-reviewed
definition, the evidence it points to, and each execution:

| Object | Store | Identity and immutability |
| --- | --- | --- |
| **Reference entry** | Small reviewed JSON under version control; schema version, stable semantic ID and revision, regime/assumptions, observable, source anchors, applicability, admissible checks, tolerance or statistical policy, and dependencies. | Stable ID selects the concept; revision or content digest pins its meaning. Publish corrections as new revisions, mark supersession; never rewrite old results. |
| **Evidence artifact** | Original release files or disclosed licensed fixture; format, digest, byte length, release/DOI, license and acquisition/transformation lineage. Use immutable object storage for large artifacts, with pinned URI and version ID where available. Link restricted data, do not redistribute it. | Hash exact bytes with SHA-256. Hash extracted/transformed files separately and retain the transform, source digests and axes. A hash proves identity, not correctness or permission. |
| **Run specification** | Frozen JSON listing candidate/source/build/adapter IDs, reference and evidence revisions, ordered observables, parameters/nuisances, policies, requested checks, execution settings and seed if relevant. | Digest exact manifest bytes in v1. A new policy or pin creates a new run specification. Different attempts can share the spec digest. |
| **Run receipt and outputs** | Append-only attempt manifest, status per obligation, hashes of emitted prediction arrays, uncertainty/covariance, logs/certificates and score records; include software/build/toolchain identities and any failed or partial stages. | Unique attempt ID plus spec digest. Correct with a new attempt and predecessor link. Indexes and reports are rebuildable projections, not the authoritative results. |

Use JSON for small metadata, with a published [validation schema](https://json-schema.org/draft/2020-12/)
and ordered arrays. Preserve source FITS/HDF5/etc. as provided; adopt
[Parquet](https://parquet.apache.org/docs/file-format/) only when actual
derived tables outgrow small fixtures. Pair a covariance artifact with an
explicit row/column order manifest and units per axis; do not infer order
from filenames, a chart, or incidental table sorting. Preserve exact
decimal/rational inputs as strings plus a declared encoding when needed;
if comparing machine floats preserve their binary representation and
arithmetic policy. Don't demand byte-identical floating-point output
across platforms unless the numerical contract specifies it. Verify the
scientific tolerance and report reproducibility limits instead.

A receipt keeps the observation, model prediction and comparison result
separate. A compact score record should name the comparison kind and
version, eligible ordered axes, policies and source IDs; produce a value
only when comparable. For example: `status=compared`,
`metric=gaussian-quadratic/v1`, `observation=<digest>`,
`prediction=<digest>`, `covariance=<digest>`, `axis=<digest>`,
`conditioning=<policy id>`, `value=<number>`. A refusal carries a reason
and no value. Provenance fields should distinguish entities, the action
that produced them and its responsible reviewer or tool, borrowing the
[W3C PROV](https://www.w3.org/TR/prov-dm/) distinction without requiring a
new graph database. Prefer a [published likelihood](https://arxiv.org/abs/2109.04981)
over guessing one from a quoted interval.

A good run is **not automatically a new reference**. Admit a result for
future benchmarking only through separate review of source, conditions,
method, licence and independent check; state if it is a benchmark
prediction rather than an observation. Do not evaluate the model against
its own fitted output and call that independent confirmation.

## 4. Metrics: compare measurements, not incomparable scores

The gate checks: same measurand and data interpretation, compatible
units/frame/domain, exact axes and masks, compatible release or a
reviewed transform, applicable likelihood and nuisance treatment, and
joint covariance or a defensible dependence model. Treat model
conditioning and data reuse explicitly. For two measurement results of the same measurand, the
[VIM's term is metrological compatibility](https://jcgm.bipm.org/vim/en/2.47.html);
for a theory against data, use goodness of fit or the named discrepancy.
After passing that gate:

- **Scalar comparison:** report the signed difference d = prediction −
  observation in physical units plus uncertainty of the difference,
  when justified. For two uncertain estimates,
  u(d)² = u(prediction)² + u(observation)² − 2 cov(prediction, observation).
  If the prediction was treated as fixed, only measurement uncertainty
  enters this formula. Give d/u(d) only with known nonzero uncertainty and
  keep scientifically meaningful tolerance separate; converting it into
  a probability also needs a sampling model. A vague prediction can have
  a small standardised residual without being a good model.
- **Exact or bounded correspondence:** record a proof/witness or the
  certified discrepancy bound, its units, norm and domain. A useful
  dimensionless diagnostic is certified error divided by the frozen
  nonzero error budget; it is not a p-value.
- **Same Gaussian observable and fixed covariance:** retain predicted
  vector, residuals and full covariance; use q = rᵀC⁻¹r from a solve,
  not an explicit inverse. With correlated data, marginal pulls are
  descriptive only; whitened residuals depend on the declared ordering
  and whitening convention. If covariance changes across models, use a
  valid normalised likelihood including log det C, not q alone. A score
  obtained after fitting is not a held-out prediction, and a q does not
  imply a calibrated p-value without the sampling and fitting model.
- **Published non-Gaussian likelihood:** use its version and declared
  support, nuisance treatment and normalisation. Do not rank raw scores
  across different datasets, likelihood definitions or masks. If joining
  correlated anchors is unsupported, report no justified joint score.
- **What is still unknowable:** record exact non-identifiability, finite
  experiment power, and missing evidence separately. “Not in tension at
  current precision” is not equivalence or confirmation.

Measure the **verifier itself** on a frozen benchmark suite separately
from those scientific quantities: correct conflicts detected, erroneous
conflicts on valid controls, correct refusals, evidence coverage against
the frozen scope, reproducibility on named targets and review time. Publish
counts and denominators per case class, with the expected labels and
known limitations. Do not turn heterogeneous tests into a universal
“percentage verified” or let silent skips improve the score.

## 5. AI contribution rules and the first useful release

Agents propose changes; the independent checker adjudicates narrowly stated
obligations; maintainers admit changes in meaning. Put the rules in
`AGENTS.md` and the human review checklist in `CONTRIBUTING.md`:

1. One scientific claim or adapter change per reviewable PR. Pin the
   exact paper/release and equation or dataset, distinguish author claim
   from audit obligation, record units/basis and assumptions, and state
   what the check cannot establish. AI assistance is fine; it is not
   evidence of review or independent reproduction.
2. Require an intended pass, an intended conflict, and an intended
   refusal for every new check that can emit those outcomes. Include
   row shuffle, missing covariance, domain violations and a shared
   nuisance that cannot be fitted separately as appropriate. Keep
   decisive failed cases. No weakening tolerances, silently dropping
   rows, or regenerating golden results to turn CI green; change the
   policy explicitly, explain why, and re-run affected cases.
3. Require domain-owner sign-off for promoted scientific entries or
   changes to assumptions, observation bridges, tolerances, or the
   accepted check semantics. Protect evaluator, schemas, catalogue
   policies, golden fixtures and workflows with ownership rules.
   Separate an independently reasoned or sourced check from agreement
   between models using the same source. An agent can't promote its
   own result to reference evidence.
4. Run offline verification on pinned public fixtures with formatting,
   linting and workspace/package tests using a locked toolchain.
   Make verdicts and expected refusal reasons part of semantic golden
   tests. Use unprivileged PR CI with no publication credentials;
   constrain permissions and pin third-party action revisions per
   [GitHub Actions guidance](https://docs.github.com/en/actions/reference/security/secure-use).
   Put costly real-data replays in a separate, explicit job. Green CI
   establishes that the specified checks ran, not scientific validity.

**Ship one vertical slice, then judge it.** A clean checkout with the pinned
toolchain and dependencies available should run one command on a tiny
synthetic fixture and one lawful pinned BAO fixture, with no network or AI
needed during evaluation. First show the free-ruler DESI scaling identity
from the parent note, a deliberately broken numerator/ruler mapping, and a
request for absolute H₀ without a scale. Preserve the DESI release's source
conditioning. Then try the gravity example as a second domain, including
the correct “cannot compare to Cassini without a tracking adapter” result.
Publish one inspectable receipt and one known refusal for each path.

I would not build a UI, pluggable solver marketplace, broad arXiv ingest,
or a generic theorem language before those two cases demonstrate that
someone can inspect a new result and discover either a real overlooked
constraint or an experimental question the existing pipeline cannot answer.
