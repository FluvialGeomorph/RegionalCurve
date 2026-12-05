# Faithful compilation and retrieval of published curves

Status: Working requirements. The convenience-package purpose and confirmed
policies linked below come from the maintainer. Detailed curation, API, and
documentation requirements here are proposals for review before implementation.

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

## Proposed curation requirements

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
   must not be flattened into a two-coefficient row by dropping terms. Whether
   such studies receive catalog-only records, new evaluation support, or
   deferred ingestion remains a project choice. Their existence does not
   authorize new model-development work.
7. **Make preparation reproducible.** Maintain source inputs and the necessary
   extraction/transformation steps for rebuilding the packaged tables. Verify
   transcription or graph reconstruction against source examples where
   available; independent refitting of every original study is not required by
   the convenience-package purpose. Record corrections and affected consumers.

These requirements do not choose a new physical schema, identifier format,
database engine, or dependency stack. Extend the established package only where
an accepted requirement needs it.

## Proposed retrieval and calculation requirements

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
  domain. Exact behavior for zero, negative, NA/NaN/Inf, empty vectors, and length
  mismatches still needs an accepted API contract; do not silently change legacy
  behavior while adding a curve or updating documentation.
- Retain full stored numeric precision in calculation. Output rounding belongs
  to presentation. Any unit conversion must transform coefficients and/or
  values consistently and be verified against the original equation.
- Keep ordinary retrieval and calculation reproducible from the packaged data;
  introducing a live service or model-fitting dependency would need a demonstrated
  requirement and review. This is a proposed boundary consistent with current use.

## Documentation required for users and agents (proposed)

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

## Proposed acceptance examples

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
evidence of study limits. No source audit or code correction was performed here.

## Remaining project decisions

- Eligible publication types and treatment of graph-only versus unsupported
  equation forms; the current graph pathway is evidence, not a new blanket rule.
- Stable study/relationship identity and compatibility when names overlap.
- Numeric invalid-input behavior, metadata representation, and any new unit API.
- Source-based numerical tolerances and the review procedure for scientific
  corrections. Do not choose arbitrary thresholds to make legacy tests pass.
