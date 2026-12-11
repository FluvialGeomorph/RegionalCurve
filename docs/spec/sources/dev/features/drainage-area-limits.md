# Drainage area limits and downstream outputs

Status: Core policy accepted by the maintainer on 2026-12-04 after review of the
downstream findings. Implementation is a high-value future enhancement, not
authorized by this documentation task. The diagnostic policy and condition-field
contract are accepted; implementation and production qualification remain future work.
Spatial lookup policy is separately owned by [region geometry](region-geometry.md).

Governing purpose: [RegionalCurve purpose and requirements](../goals/project-purpose.md).

## Requested outcome

Accepted policy: Calculate outside the study's reported drainage area range,
flag extrapolation with a warning, and allow automated consumers to record the
diagnostic while completing deterministic output products. Production report
and export verification is required before release. Treat this as a high-value
future enhancement; the observed implementation still extrapolates silently.

## Observed baseline and production evidence boundary

Inspection and probes performed 2026-12-04 used registry-selected R 4.6.0,
installed `RegionalCurve` 0.1.7 (RemoteSha
`8aa469467e95b0c640723bed1d50ff0c98f4da94`) and installed `fluvgeo`
2026.10.6.9073 (no RemoteSha recorded). These are the installed workstation
packages, not proof of the versions deployed in every production environment.

The installed function bodies matched the workspace versions of `RHG`,
`xs_regional_metrics`, `xs_dimensions`, `stream_power`, and `table_xs_dimensions`.
The four inspected fluvgeo files had no working-tree changes and were also
present at checkout HEAD `9f16cc026263df730b5492ac717deb17a8267b84`.
Unrelated fluvgeo working-tree changes were preserved.

- `RegionalCurve/R/RHG.R` validates region, dimension, numeric drainage area, and
  argument lengths; it does not check the reported drainage area range before
  evaluating the power relationship.
- `fluvgeo/R/xs_regional_metrics.R` calls `RHG` separately for area, width, depth,
  and discharge. `xs_dimensions.R` repeats this across sections, regions, and
  elevations. These paths do not add range checks or warning recovery.
- `fluvgeo/R/stream_power.R` calls `RegionalCurve::RHG` for discharge. The actual
  drainage areas passed are `xs_dims$drainage_area`; the separate `drainage_area`
  argument is checked for presence but is not the calculation input. Future
  compatibility checks must use the effective input, not assume the supplied
  argument overrides it. This is observed behavior, not a newly accepted design.
- Report and table paths include `table_xs_dimensions`, `fig_xs_profiles_L2`,
  Level 2/3 reports, and bankfull estimation. Some report chunks explicitly set
  `warning=FALSE`; other chunks do not. A warning therefore need not reach the
  finished report reader.
- Production ArcGIS toolbox scripts `tools/_15b_XSDimensions.R` and
  `report/_Level_2_Report.R` call these fluvgeo functions. The dimensions script
  passes stream-power results onward to `sf2csv`. No special warning handling
  was found in those scripts or their `install/FG_utils.R` helper.
- Current `ohwm2/R/xs_dimensions_table.R` calculates DEM geometry directly using
  `xs_geometry`; its `regions` argument is retained only for compatibility.
  That table is not currently an RHG consumer.

Installed `Illinois River` relationships report a range of 5–1,100 square miles.
At 2,000 square miles the installed RHG discharge calculation returned about
13,647.8 with no warning. The inspected fluvgeo calculation and table paths also
completed without range warnings. The baseline is silent extrapolation on these
paths; no implemented range-warning behavior was found there.

## Targeted warning compatibility probes

Probes used packaged Sinsinawa points for cross section 4, assigning drainage
area 2,000 square miles in memory, and a small synthetic stream-power input.
No analyst data, installed files, or repository implementation were changed.
A temporary RHG wrapper emitted an ordinary warning before calling the original
function. Both the RegionalCurve namespace binding and fluvgeo's imported RHG
binding were replaced only inside the disposable R process and restored on exit.
This simulated warning propagation; it did not implement range detection.

| Probe | Observed result |
| --- | --- |
| Unmodified RHG and four fluvgeo consumers | Completed; no range warning. |
| Warning injected into RHG; warnings collected with a calling handler | RHG, xs_regional_metrics, xs_dimensions, and stream_power returned values identical to baseline. |
| Table with injected warning | Returned a gtable with identical labels and layout positions. Whole objects differed in generated grob identifiers, as did two baseline tables without injected warnings. |
| Direct calls with `options(warn=2)` and no warning handler | All five paths failed because the warning became an error. |
| Representative knitr chunks with `warning=FALSE, error=FALSE` | Dimensions and table completed; warning absent from generated Markdown. |
| Representative knitr chunk with `warning=TRUE, error=FALSE` | Dimensions completed and warning appeared in generated Markdown. |
| Repeat of the warning-hidden knitr probe | Identical generated Markdown. |

The four separate dimension calls produced four warnings for a single cross
section; loops could amplify warning volume. A single RHG or stream-power call
produced one warning in this probe.

These checks support preserving numeric results while signaling extrapolation
under ordinary warning handling. They do not establish universal warning safety
or byte-identical report files. Full ArcGIS execution, GIS/CSV export through
the toolbox, complete HTML/Word/PDF report rendering, other installed R
environments, and the actual future range-check implementation were not tested.
R emitted locale startup warnings in these isolated sessions; these occurred
before the measured calls and were not range warnings.

## Implementation requirements derived from the accepted policy

The calculation, diagnostic retention, and downstream release-verification
outcomes and their documented elaboration were accepted on 2026-12-04.
Unspecified mechanisms remain open. Calculating when range information is
unavailable is now accepted under [curve compilation](curve-compilation.md).
The accepted [metadata contract](../schemas/curve-metadata.md) defines how to
distinguish verified, partial, unverified legacy, and unavailable bounds.

- For otherwise valid inputs with a known study range, calculate the same
  estimate outside that range and signal extrapolation without altering the
  established numeric return shape, ordering, or units.
- Make the affected relationship, input drainage area, and reported range
  identifiable in the diagnostic. Avoid an unbounded cascade of duplicate
  warnings in repeated downstream calculations.
- Provide a way for automated consumers to retain an extrapolation diagnostic
  while completing deterministic products, including when their host promotes
  warnings to errors. Do not globally weaken unrelated warning handling.
- Preserve the diagnostic in an appropriate report or associated log when
  warning display is suppressed. The output location and integration mechanism
  require review with the consuming package; none has been selected here.
- Treat an unavailable study range as unavailable evidence. Do not classify
  the input as inside or outside a range that has not been established.

## Acceptance evidence still required before delivery

After implementation authorization, verify known inside,
boundary, outside, and unavailable ranges, including vector inputs and repeated
consumers. Exercise caller warning policies and representative production
report/export paths against pinned versions, retaining numeric and structural
compatibility and checking the chosen diagnostic record. Existing downstream
behavior is evidence for this design work, not a substitute for those checks.

No calculation, warning interface, or downstream implementation was changed.

## Accepted diagnostic contract

Accepted by the maintainer on 2026-12-04, including the exact condition fields
below. This remains future functionality until implemented and verified.

Use one classed R warning per RHG call that contains out-of-range rows, carrying
their input positions, relationship IDs, region labels, drainage areas, and
known bounds. The warning message summarizes affected rows; its structured data
allows a caller to record all details. A calling handler may collect and muffle
this specific condition while retaining unrelated warnings and the unchanged
numeric return value. The accepted class/field names are specified below.

An unavailable or unverified range does not generate a false extrapolation
warning; expose its accepted range_status through metadata. A partial range can
flag violation of its known bound but cannot certify the other side. Do not use
an ambiguous legacy range string for automatic classification.

fluvgeo can aggregate the collected conditions across its repeated calls by
relationship and affected input in its report or associated log, recording the
package version and the actual values used. Do not put new attributes on RHG's
numeric result, replace it with a list, globally alter warn options, or suppress
all warnings. This is a small native R condition contract, not a new runtime
service. It still requires concrete consumer review and the accepted production
qualification before implementation can be delivered.

## Accepted condition fields

Accepted by the maintainer on 2026-12-04.

Use class `regionalcurve_extrapolation`, inheriting from the ordinary R warning
and condition classes. Besides the standard message/call, carry `package_version`
as one character value and `data` as an ordinary table with these columns:

| Column | Accepted type and meaning |
| --- | --- |
| `input_index` | integer; one-based position in the current numeric call |
| `relationship_id` | character; exact compiled relationship used |
| `region_name` | character; existing human-readable curve lookup label |
| `drainage_area` | double; actual evaluated input in square miles |
| `drainage_area_min`, `drainage_area_max` | double; verified bounds, typed NA where unknown |
| `range_status` | character; accepted metadata range status |
| `direction` | character; `below` or `above` the known reported bound |

Include every affected input once in input order; do not shorten the structured
table merely because the console message is summarized. Emit one aggregate
warning per numeric call, not one warning per input. Apply this same contract
to any accepted future ID evaluator. Missing drainage inputs and unavailable
equations do not create fabricated extrapolation records.

For repeated downstream calls, retain enough report/log context to distinguish
different stream cross sections even when their numeric drainage areas coincide.
A consumer may summarize identical diagnostic rows, but must preserve that
association and the actual inputs. A plain serialized table or report appendix
is sufficient; no diagnostic database or separate package is required.

Accepted examples: two out-of-range rows yield one condition containing both
positions; a calling handler records and muffles only this class under warn=2;
unrelated warnings still follow the caller's policy. RHG numeric results acquire
no attributes, metadata columns, or changed units.
