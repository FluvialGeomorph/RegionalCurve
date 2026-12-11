# How fluvgeo uses RegionalCurve

Status: Application context and compatibility requirements accepted by the
maintainer on 2026-12-04. Observed behavior is not proof of scientific correctness;
recorded gaps remain unresolved. Governing purpose:
[project purpose](../goals/project-purpose.md).

## Review boundary

Reviewed the local fluvgeo checkout at
`9f16cc026263df730b5492ac717deb17a8267b84`, whose DESCRIPTION reports
2026.11.12.9074. Its unrelated working-tree changes were preserved. The inspected
consumer files below were unchanged relative to HEAD. Earlier targeted runtime
probes used installed fluvgeo 2026.10.6.9073 and RegionalCurve 0.1.7; do not
equate checkout version, installed version, and every deployed environment.
See [range-warning evidence](../features/drainage-area-limits.md) for those probes.

`fluvgeo/DESCRIPTION` imports RegionalCurve >= 0.1.6 and its NAMESPACE imports
`RHG`. Both imported and namespace-qualified RHG calls therefore matter.

## Application paths and documentation implications

All paths in this table are relative to the sibling `fluvgeo` repository.

| Application | Evidence | What RegionalCurve documentation must explain |
| --- | --- | --- |
| Compare terrain-derived and regional dimensions | `R/xs_regional_metrics.R` calls RHG for area, width, depth, and discharge; `R/xs_dimensions.R` repeats across streams, regions, cross sections, and candidate bankfull elevations. | Ordered numeric values, dimension availability, units, and region identity are integration contracts. A regional prediction does not measure the local cross section. |
| Assess candidate bankfull elevations | `R/build_gof_stats.R`, `R/gof_graph.R`, and `inst/reports/estimate_bankfull_report.Rmd` compare terrain-derived dimensions with regional estimates using RMSE/MAE across candidate elevations. | Local agreement with a regional estimate is distinct from the original study's regression fit and does not independently validate bankfull stage. |
| Compare a reach to regional expectations | `R/reach_rhg_graph.R` plots regional and terrain-derived dimensions against drainage area. | Axis units, compared dimension definitions, study ranges, and relationship sources must be recoverable. |
| Produce tables and reports | `R/table_xs_dimensions.R`, `R/fig_xs_profiles_L2.R`, and Level 2/3 report templates consume the dimensions. The table rounds displayed dimensions to one decimal and omits discharge. | Display rounding is not stored coefficient precision. Hidden warning text is not an adequate record of extrapolation. |
| Supply discharge for stream power | `R/stream_power.R` calls RegionalCurve::RHG for discharge, then calculates stream-power metrics. | Regional discharge is an empirical estimate with source-specific meaning and units; it is not a measured or hydraulically modeled discharge. |

## Observed interface assumptions

- `RHG` returns an ordered numeric vector. `xs_regional_metrics` puts scalar
  values into a frame with established names including `xs_area`, `xs_width`,
  `xs_depth`, and `discharge`. `stream_power` assigns a vector to its discharge
  column. Returning a metadata table from RHG would change these callers.
- Drainage area is taken from `Watershed_Area_SqMile` in the cross-section path;
  the stream-power path uses `xs_dims$drainage_area`. The separate stream-power
  `drainage_area` argument does not override that column in the inspected code.
- Area, width/depth, and discharge pass through the integration as square feet,
  feet, and cubic feet per second. No automatic international-unit negotiation
  is present in these inspected RHG calls.
- Region names become `xs_type` labels alongside the special value
  `DEM derived cross section`. Unreviewed name changes or multiple unresolved
  equations under one region/dimension can affect row counts and plot identity.
- A study need not supply every dimension. RHG currently returns NA for an
  unavailable region/dimension combination; downstream statistical and plotting
  behavior for all such combinations has not been qualified in this review.
- `xs_dimensions` recalculates regional predictions at different candidate
  bankfull elevations even though RHG itself takes only region, drainage area,
  and dimension. Local elevation changes terrain geometry, not the published
  regional relationship.

## Scientific and documentation mismatches to keep explicit

These are findings for later reconciliation, not authorization to change either
package or declarations that all affected calculations are wrong.

- **Depth meaning:** `xs_geometry`, `xs_metrics`, and `xs_regional_metrics` help
  describe `xs_depth` as maximum depth. The inspected xs_geometry implementation
  instead averages positive sampled depths. xs_metrics computes area/width for
  its width-depth ratio. The study-derived depth definition must be checked
  before claiming those quantities are interchangeable. See the
  [domain guide](regional-curve-domain.md).
- **Two meanings of fit:** `build_gof_stats` calculates local RMSE/MAE. Those
  values are not the source study's `r_squared` and must not replace it in
  RegionalCurve metadata or become an automatic source-quality rating.
- **Discharge units:** stream_power documents SI power expressions, uses water
  density in kg/m3, and converts width by 0.3048, but its RHG branch directly
  assigns discharge from RHG without an explicit cfs-to-m3/s conversion in that
  branch. Flag this for a separate fluvgeo unit audit; the complete pipeline's
  dimensional correctness was not established here. Do not silently change
  RegionalCurve's established output units to compensate.
- **Diagnostics:** some report chunks suppress warnings. The accepted future
  extrapolation policy requires consumer-visible diagnostic retention and
  production report/export verification, not merely a new warning in RHG.

## Accepted compatibility requirements

Keep existing names, units, vector ordering, missing-dimension behavior, and
numeric return shapes stable unless an explicit reviewed migration changes them.
The accepted [metadata](../schemas/curve-metadata.md),
[selection/calculation](../schemas/calculation-interface.md), and
[polygon-region](../schemas/region-polygons.md) contracts define the compatible
public interfaces. Consumer-specific diagnostic/report integration and production
verification remain outstanding. A source correction may change numbers, but
requires evidence, affected-consumer review, and release documentation. Include
the [Bieger unit concern](../features/curve-compilation.md#bieger-unit-normalization-concern)
in that review; do not silently compensate by changing fluvgeo inputs or units.

Verification should cover cross-section comparisons, bankfull sensitivity,
tables/plots, and regional-discharge stream power with known and missing
dimensions and repeated/out-of-range inputs. This review did not execute the
complete report suite, ArcGIS exports, or all combinations of missing data.

RegionalCurve owns faithful compilation and retrieval of regional relationships.
fluvgeo owns terrain geometry, local comparison statistics, bankfull sensitivity,
stream-power methods, and application reports. This ownership interpretation
follows the maintainer's convenience-package scope and observed dependency;
material movement of responsibilities requires review.

## Accepted concrete compatibility evidence for release

Status: Verification requirements accepted by the maintainer on 2026-12-04.
These elaborate compatibility and production report/export requirements; they
are not completed checks or permission to alter fluvgeo in this documentation task.

| Change/use | Required evidence |
| --- | --- |
| Add IDs/metadata columns | Existing regional_curve columns retain names, types, meanings, and lookup values. RHG numeric results, length, and order remain compatible. Inspect positional/column-count consumers before adding fields. |
| Region lookup and polygons | The same curve IDs selected by text and by an intersecting query evaluate identically for the same inputs. Optional geometry does not become a prerequisite for nonspatial fluvgeo calls. |
| xs_regional_metrics / xs_dimensions | Compare area, width, depth, and discharge outputs for a small pinned fixture across multiple curves, input orders, and candidate bankfull elevations. Include a study lacking discharge. |
| build_gof_stats and reach plots | Existing table structure and dimension/source interpretation survive. Missing equations remain distinguishable; do not change source R-squared to match local RMSE/MAE. |
| stream_power regional discharge | Check effective xs_dims$drainage_area inputs, numeric discharge shape, and downstream output fields. Keep any separate unit correction under a reviewed fluvgeo change. |
| Extrapolation diagnostics | Verify unchanged calculations plus retained diagnostic with ordinary warnings, suppressed report warnings, and a supported calling handler under warn=2. Repeated calls must not lose affected relationships. |
| Production delivery | Exercise representative report rendering and the actual toolbox CSV/export path against recorded package versions before releasing the warning feature. A small knitr snippet alone does not qualify the complete path. |

Record versions and source/fixture identity with verification. Assess numerical
agreement using source precision and established tolerances; a scientifically
reviewed coefficient correction may legitimately change a baseline and needs
release notes. Maintain a short concrete list of unresolved failures in the
owning requirement until resolved. Avoid a new compatibility-testing framework.
