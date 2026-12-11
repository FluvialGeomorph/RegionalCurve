# Faithful compilation and retrieval of published curves

Status: Requirements, defaults, recommendations, and acceptance examples in this
document were accepted by the maintainer on 2026-12-04, including the rOpenSci,
palmerpenguins, and gapminder comparison. Unspecified details remain open;
acceptance does not imply implementation or feature-delivery authorization.

Governing purpose: [project purpose](../goals/project-purpose.md).
Scientific context: [domain guidance](../architecture/regional-curve-domain.md).
Consumer context: [fluvgeo applications](../architecture/fluvgeo-consumers.md).

## Confirmed scope and boundaries

This package compiles widely available published regional-curve findings into
an accessible database and provides simple retrieval/application functions. It
does not claim new scientific methods. Geographic eligibility is worldwide,
with North America the development focus. Users decide site applicability.

Keep the following owning policies authoritative rather than duplicating them:

- [Study information and missing metadata](study-provenance.md).
- [Region geometry, approximations, and all-matches lookup](region-geometry.md).
- [Accepted future extrapolation policy and downstream release checks](drainage-area-limits.md).

New model fitting, automatic quality rankings, automatic site-suitability
decisions, or replacing fluvgeo's terrain and bankfull-analysis methods are not
implied by this compilation task. Extending scope requires explicit review.

## Accepted curation requirements

1. **Identify the relationship.** Record enough source detail to locate the
   equation or plotted line, its study-defined region, hydraulic dimension,
   and any subgroup or equation variant. A display name alone is not a globally
   unique scientific identifier. Do not overwrite an earlier relationship
   merely because a newer study uses the same region name.
2. **Reproduce the published meaning.** Preserve equation form, response and
   predictor definitions, units, coefficient precision, and any published
   retransformation correction. Keep the source reference and a retrievable
   location such as table/figure/equation/page where available. Do not claim
   that all fields already exist or add them without an interface design.
3. **Separate extraction methods.** Distinguish directly transcribed equations
   from approximations reconstructed from graphs. For graph extraction retain
   the selected positive coordinates, axis units/scales, source figure, method,
   and known uncertainty. Use the general coefficient algebra in the domain
   guide; do not assume every first coordinate has drainage area one.
4. **Keep ranges meaningful.** A plot axis extent, two digitization points, a
   sample drainage-area range, and an author-stated application limit are
   different evidence. Do not relabel one as another. If a study's range cannot
   be established, apply the missing-metadata policy rather than inventing it.
5. **Keep study attributes attached to the right relationship.** Expose source,
   sample size, goodness of fit, and drainage area range. Do not copy a fit or
   sample count between dimensions, subgroups, or variants without source
   support. Preserve which statistic and transformation the reported fit uses
   where known; a generic R-squared field cannot represent every uncertainty.
6. **Handle unsupported forms explicitly.** A multi-predictor or segmented model
   must not be flattened into a two-coefficient row by dropping terms. The
   accepted default is a bibliography/coverage note without runtime
   evaluation. New evaluation support requires a separately reviewed need;
   their existence does not authorize new model-development work.
7. **Make preparation reproducible.** Maintain source inputs and the necessary
   extraction/transformation steps for rebuilding the packaged tables. Verify
   transcription or graph reconstruction against source examples where
   available; independent refitting of every original study is not required by
   the convenience-package purpose. Record corrections and affected consumers.

The accepted defaults below and linked metadata/calculation contracts define
identity, field layout, and access semantics. They do not require a database
engine or larger dependency stack. Extend the established package only where
an accepted requirement needs it.

## Accepted retrieval and calculation requirements

- Allow users to discover regions, available dimensions, source information,
  and study attributes before calculation. Keep text-based retrieval useful
  alongside future spatial support.
- Preserve current RHG numeric return shape, units, and alignment with vector
  inputs unless a reviewed compatibility change says otherwise. Metadata access
  must not silently replace numeric values consumed by fluvgeo.
- Distinguish an invalid request from a valid region that lacks a particular
  dimension. The latter currently yields NA. Preserve that distinction in
  documentation and review failure behavior before changing it.
- Do not invent discharge or derive a missing dimension from other independent
  regressions unless a separately reviewed, explicitly identified method is
  added. Missing study metadata and an unavailable equation are different cases.
- Define positive, finite drainage-area inputs for the power-law evaluation
  domain. Zero, negative, NA/NaN/Inf, empty-vector, and length-mismatch behavior
  is defined by the [accepted input policy](#invalid-inputs-and-unavailable-results)
  and [calculation interface](../schemas/calculation-interface.md). Those are
  target changes, not permission to alter legacy behavior incidentally.
- Retain full stored numeric precision in calculation. Output rounding belongs
  to presentation. Any unit conversion must transform coefficients and/or
  values consistently and be verified against the original equation.
- Keep ordinary retrieval and calculation reproducible from the packaged data;
  introducing a live service or model-fitting dependency would need a demonstrated
  requirement and review. This boundary is consistent with current use.

## Accepted documentation requirements for users and agents

| Owner | Required explanation |
| --- | --- |
| `README.Rmd` and generated README | Purpose, intended users, worldwide eligibility/North American focus, relationship to fluvgeo, short worked use, source access, and user responsibility. Avoid unsupported uniqueness or completeness claims. |
| Calculation help and getting-started vignette | Power coefficient semantics; drainage area versus channel area; dimension-specific units; vector alignment; missing equation versus missing metadata; extrapolation behavior accurately labeled as implemented or future. |
| Dataset help | Actual schema and current counts; source/relationship identity; attribute meaning and missing values; coefficient units; sample range versus graph reconstruction extent. |
| Comparison vignette | Compare sources, methods, ranges, and attributes as well as plotted curves. Distinguish source fit from fluvgeo local RMSE/MAE and mean from maximum depth. |
| Data-preparation method | Source locations, transcription, graph recovery, coefficient/unit transformations, retained precision, rebuild steps, and review of corrections. |
| Development instructions | Read the governing policies, domain guide, curation workflow, and consumer contract before choosing implementation or tests. |

Update source documentation first and regenerate derived files through the
standard R workflow when those user-facing changes are authorized. Do not
present a future warning or spatial feature as available today.

## Acceptance examples (accepted)

- A published equation reproduces its source example in source units and the
  package's supported units, using a tolerance justified by published precision.
- Reconstructing a known power line with a first x coordinate other than one
  recovers both coefficients; graph-derived metadata remains identified as such.
- A source lacking a fit statistic remains available with that attribute marked
  unavailable; a missing discharge equation does not become zero discharge.
- New curves do not make an existing text lookup ambiguous or alter the order
  and shape of existing vectorized numeric requests without a reviewed design.
- A fluvgeo bankfull comparison remains a downstream use of regional estimates,
  not an implied validation of the source regression or an automatic bankfull
  determination by this package.

## Observed gaps awaiting reconciliation

Read-only inspection of bundled `data/regional_curve.rda` on 2026-12-04 found
248 rows, 73 distinct region names, and the documented 11 column names.
`R/regional_curve.R` still describes 163 observations. The data had 12 unavailable
`no_sites` values and 15 unavailable `r_squared` values; reference and range
fields were populated. Populated fields do not prove their source validity.
Region/dimension pairs were unique in this snapshot, not a guarantee for future
studies.

`RHG_graph_coefficients` currently assigns a = y1; all 12 rows in
`data-raw/regional_curve_graphs.csv` have x1 = 1. Generalizing that routine needs
the full formula. `data-raw/Regional_Curve_Database.Rmd` assigns the two graph
x coordinates to `drainage_area_range`; their correspondence to the empirical
sample range needs source review before using that field for warnings.
`region_min_max` parses formatted range strings using regular expressions;
decimal upper bounds require focused verification before treating plots as
evidence of study limits. Those graph/range findings have not been source-audited
or corrected.

### Bieger unit normalization concern

Status: Open source/data reconciliation issue. No coefficient correction, unit
change, or compatibility migration is authorized by this documentation update.
Observed against the package data at `7466915`, unchanged from baseline `8aa4694`.

The primary source is Bieger et al. (2015), DOI `10.1111/jawr.12282`:
[author-hosted paper](https://swat.tamu.edu/media/114657/bieger_etal_2015.pdf).
Equation 1 and Table 2 (PDF pp. 4–5) establish metric channel dimensions and km2
drainage area. Tables 3–4 (PDF pp. 8–9) supply coefficients and example predictions.

The raw equation CSV and bundled data retain the USA coefficients 2.70/0.352
(width), 0.30/0.213 (depth), and 0.95/0.540 (area), matching the metric equations.
`RHG()` instead documents mi2 inputs and ft/ft2 outputs and evaluates these
coefficients directly without unit conversion. For the source's 1 km2 width
example, the current equation at 0.3861022 mi2 yields about 1.93145 under the
documented feet contract; the source's 2.70 m is about 8.85827 ft. This comparison
was made read-only against the existing bundled row; no value was changed.

Before correcting relevant records, review the complete extraction/conversion
path and affected Bieger relationships, reproduce source examples in source and
package units, assess fluvgeo consumers, and document any numeric corrections
and release impact. Keep the established public unit contract unless a separate
review changes it. Preserving compatibility does not validate an incorrect
coefficient, and downstream compensation must not conceal a source-unit error.
This finding does not establish that every compiled study has been unit-audited.

## Accepted defaults

These four defaults were accepted by the maintainer on 2026-12-04.
They are RegionalCurve choices, not requirements imposed by rOpenSci.
The [comparison of established data packages](../architecture/data-package-patterns.md)
supports keeping this design within ordinary R package conventions.

### Publication eligibility

Include attributable, published journal articles, scholarly books/chapters,
government/agency/institutional technical reports, and archived theses or
dissertations. A full conference paper may qualify if it meets the same evidence
requirements; an abstract or slide deck alone does not. Do not require journal
peer review as the only publication pathway.

For a new calculable relationship, require an identifiable author or responsible
organization, date/version, retrievable publication reference, region and
dimension definitions, known equation/graph units, and sufficient equation or
plotted-line evidence to reproduce the relationship. A publisher or institutional
archive is preferred; DOI assignment and free full-text access are not mandatory.
The curator must be able to inspect the relevant source content. An archived
agency release of the published relationship may supply its numeric parameters.

Allow graph-only studies when the plotted relationship can be defensibly
recovered and its extraction documented. A readable regression line is evidence
for graph recovery; scattered observations alone do not authorize a new fit.
Missing sample size, fit, or empirical drainage range does not exclude the curve.

Exclude unpublished personal communications, private project files, and
unattributed web equations from new additions by default. For a secondary
publication reproducing an older curve, retain the original attribution and the
source actually inspected; flag that the original was not independently checked.
Do not present a copied relationship as a new independent study.

These admission criteria govern new additions, not automatic deletion of legacy
curves. Keep existing curves with unavailable metadata under the accepted policy,
and explicitly record provenance gaps for later review.

Accepted examples: an attributable agency technical report is
eligible; an old graph-only publication is eligible if units and the plotted line
can be established; a web image without source or units is deferred.

### Unsupported equation forms

Keep numeric evaluation limited to one-predictor power relationships
`Y = a * D^b`, including published log forms that convert exactly to that form
and defensible graph reconstructions. A source-specified constant correction
factor may be incorporated in a with its original expression and treatment
documented; do not apply a second correction.

For multi-predictor, segmented/piecewise, or other incompatible models, retain
an ordinary bibliography entry and short coverage note in the existing
`data-raw/` documentation, giving the source and reason evaluation is unsupported.
Do not insert placeholder coefficient rows into `regional_curve`, add a generic
formula interpreter, or build a new runtime catalog merely to list such studies.
Revisit support only when a concrete project need warrants it.

If the same publication also provides a supported drainage-area-only equation,
that distinct equation may be compiled without claiming the more complex model
is implemented. Report unsupported coverage honestly rather than imply that
all published models are currently calculable.

Accepted example: a two-predictor model is noted as unsupported;
its extra predictor is not dropped to force a coefficient pair.

### Relationship identifiers and legacy names

Add one opaque, persistent character `relationship_id` for each distinct
published study/region/subgroup/dimension/equation variant, for example
`rc000001`. Assign it once from a repository-maintained sequence; never derive
it from row order, coefficients, a region label, a DOI, or a file hash, and never
reuse a retired identifier. No external identifier registry or database server
is needed. This defines logical identity, not a complete physical schema.

A transcription correction, clearer citation, graph redigitization, or equivalent
unit representation keeps the same ID when it still represents the same source
relationship, with the change recorded. A genuinely different published fit,
source revision changing the relationship, subgroup, or variant gets another ID;
record supersession where applicable. IDs identify relationships, not regions
or polygons. Four dimensions from one region normally have four IDs.

Preserve established region strings and their calculation meanings for current
consumers. Use study-qualified lookup labels for new families of curves if their
names would otherwise collide; keep the source's own region wording in metadata.
Do not let a new study silently change which equation an old text request uses.
An unresolved ambiguous lookup must error rather than select the first, newest,
or best-fitting candidate. Exact lookup-by-ID API details are accepted in the
[calculation interface](../schemas/calculation-interface.md);
RHG keeps its existing numeric return contract.

Accepted examples: correcting a copied coefficient retains its ID
and records the correction; a later study with the same regional label gets new
IDs and cannot redirect an existing text lookup.

### Invalid inputs and unavailable results

Apply validation to the complete calculation request before returning any
results. Errors identify the offending argument and positions. Avoid partial
success objects or new result classes in the numeric RHG interface.

| Case | Accepted target behavior |
| --- | --- |
| Plain integer/double drainage area, finite and positive | Evaluate the requested relationship. |
| Character numbers, factors, logical, complex, matrix, list, or classed measurement inputs | Error with conversion/unit guidance; do not guess units or silently coerce. Explicit new unit support would need separate review. |
| Zero or negative drainage area; NaN; positive/negative infinity | Error for the call, identifying offending positions. |
| Numeric NA drainage area with valid region and dimension | Return NA_real_ in that position without an extrapolation warning; preserve the remaining input order. |
| Unknown/blank/NA region or dimension, or a non-character lookup vector | Error, including when paired with a missing drainage area. Do not fuzzy-match scientific identifiers. |
| Mismatched vector lengths | Error; no implicit recycling, Cartesian expansion, or scalar broadcasting. |
| All three supplied vectors have their correct types and length zero | Return numeric(0). NULL is not a typed empty request. |
| Recognized region and dimension type, but no equation for that pair | Return NA_real_ in that position as an unavailable result, preserving the established distinction from invalid input. |
| Valid input outside a known study range | Apply the accepted future extrapolation warning/diagnostic policy. |
| Study range unavailable | Calculate if an equation exists; identify range information as unavailable when retrieving metadata. Do not fabricate a range or classify the input as in-range. |
| Finite valid input produces numeric overflow/nonfinite output | Error with affected positions rather than silently return a spurious physical estimate. |

The NA-versus-NaN distinction is deliberate package policy; R distinguishes
these values and its general arithmetic permits some nonfinite operations.
The language does not prescribe this domain validation.
[R documentation on finite values and NaN](https://stat.ethz.ch/R-manual/R-devel/library/base/html/is.finite.html).

Use explicit dimension vectors in documented calculation examples. Preserve the
legacy formal defaults until a separately reviewed API change resolves the
current multi-value dimensionType default; do not change it incidentally.

Known compatibility impact: current RHG checks numeric type and equal lengths,
but does not enforce the above domain/overflow rules or safely guarantee the
typed-empty behavior. Those new validation outcomes require downstream tests
and release notes before delivery. This policy is not a claim that they work
in the installed package today.

Accepted examples: a mixed valid/NA numeric input preserves output
length and ordering; one negative input fails the call with its position; a
known missing discharge equation yields NA; three correctly typed empty vectors
return numeric(0); no scalar recycling occurs.

## Accepted supporting recommendations

Accepted on 2026-12-04. Keep these lightweight within their stated scope.

1. **Corrections and reproducibility:** Publish source corrections in NEWS with
   affected relationship IDs and the nature of the numeric change. Retain the
   package version in consuming analyses so an earlier result can be reproduced
   from the corresponding release. Use Git/release history instead of a new
   audit service. Do not overwrite a distinct older study with a newer one.
2. **Missing metadata representation:** Use typed R NA values in data and an
   explicit "Unavailable" label in user-facing summaries. Do not mix that text
   into numeric columns, or convert unknown values to zero. Field types are
   defined by the [accepted metadata contract](../schemas/curve-metadata.md).
   An export-specific representation, if needed, requires its own scoped review.
3. **Small source-backed reference set:** Establish a few representative examples
   covering a published equation, graph recovery, unit conversion, missing
   dimensions/metadata, and vector inputs; add downstream out-of-range examples
   when that feature is built. Choose tolerances from source precision and
   digitization uncertainty, not a universal arbitrary threshold. Review new or
   corrected records as they are added; do not require a wholesale source audit
   before every maintenance change.
4. **Delivery order:** Reconcile documentation/data-count accuracy and the known
   range/graph provenance issues, then qualify warnings and consumer diagnostics;
   treat region polygons as a separate future increment. No calendar or feature
   implementation is authorized by this suggested order.

## Accepted recommendations from the data-package review

Status: Accepted by the maintainer on 2026-12-04. Evidence and fit limits are in
[data-package patterns](../architecture/data-package-patterns.md).

- **Keep the public table central.** Retain `regional_curve` and the existing
  `regional_curves()` accessor. Any new selection helper should return an
  ordinary data.frame-compatible table, with one row per relationship and
  documented columns. Preserve established classes and field meanings rather
  than introducing custom result objects or forcing a tibble migration. Expose
  metadata in columns instead of hiding it in object attributes.
- **Keep selection helpers small.** Reuse the existing table accessor when optional
  named filters can express a concrete need. An unrestricted call should still
  return the complete table. For metadata filtering, no matches should return a
  zero-row table with the same column types; distinguish that from a bad argument
  and from RHG's positional NA for a missing equation. These filter semantics
  are accepted targets; actual accessor changes require implementation verification.
- **Separate discovery from arithmetic.** Use tables for finding relationships
  and inspecting source metadata, and preserve RHG as an ordered numeric
  calculation interface. IDs and richer metadata do not require replacing the
  established numeric API or adding a generic query language.
- **Use the package release as the initial data snapshot.** Curated coefficients
  and metadata ship with the package. Routine access does not fetch "latest"
  data or write a cache. Record package version in downstream analyses. A
  separate database release/version argument is unnecessary while data and code
  are released together.
- **Make preparation and changes inspectable.** Keep rebuilding in `data-raw/`
  using ordinary R facilities and retain the extraction inputs and source
  references. Consider a generated plain-text copy of the final compiled table
  there so Git diffs expose coefficient/metadata changes hidden by `.rda` files.
  It must be derived from the same preparation step, not maintained as another
  independent source of truth. A public CSV export or additional data package is
  not needed merely to support that review.
- **Distinguish package citation from source citation.** Document
  `citation("RegionalCurve")` for the software/compilation and provide complete,
  retrievable references for the studies actually used. The current reference
  strings can remain compatible lookup/display fields while fuller citation
  metadata is added through a reviewed design. A citation helper is optional;
  a clear table/bibliography is sufficient initially.
- **Document source terms alongside attribution.** Record the data source's
  stated reuse terms where available and keep them distinct from package-code
  licensing. This policy adds source information, not a change to the package's
  current license or a new licensing workflow.
- **Defer storage expansion until needed.** Spatial access should use standard
  `sf` tables and explicit geometry provenance when implemented. Separate large
  geometry assets from the core only if size/distribution evidence warrants it;
  do not introduce databases, cloud storage, automatic installs, or a companion
  package solely because larger exemplars use them.

Accepted examples: a metadata filter yielding no matches retains its
schema; a routine installed-package lookup succeeds offline without creating
files; generated table text agrees with the bundled R object; the selected
studies' references can be recovered separately from the package citation.

The [minimal metadata contract](../schemas/curve-metadata.md),
[polygon-only spatial defaults](region-geometry.md#accepted-spatial-defaults),
and [polygon-region contract](../schemas/region-polygons.md) are accepted.
Accepted contracts complete [selection/calculation](../schemas/calculation-interface.md),
[diagnostic fields](drainage-area-limits.md#accepted-condition-fields),
and [release readiness](../workflows/r-package-development.md#accepted-release-readiness-details).
Particular geometry sources/storage and concrete source-backed fixtures remain
implementation-increment choices. This package does not need a larger framework
to resolve those details.
