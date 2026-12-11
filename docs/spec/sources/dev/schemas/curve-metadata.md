# Minimal curve metadata contract

Status: Contract and acceptance examples accepted by the maintainer on 2026-12-04.
The field layout and validation rules describe target behavior, not a claim of
implementation. Exact exported accessor signatures are accepted in the
[calculation and selection interface](calculation-interface.md).

Governing requirements: [curve compilation](../features/curve-compilation.md)
and [study provenance](../features/study-provenance.md).

## Preserve the established public table

Retain the current 11 fields and their established types, names, and meanings:
`region_name`, `state`, `dimension`, `intercept`, `slope`, `r_squared`, `no_sites`,
`drainage_area_range`, `recurrence_range`, `median_recurrence`, and `reference`.
Do not rename fields to modernize style or change factors into character as an
incidental schema edit. Existing unit contracts remain square miles for drainage
area, square feet for cross-sectional area, feet for width/depth, and cubic feet
per second for discharge. An SI interface is a separate future choice.

Add the following columns to the same ordinary table when implemented. Repeating a
study citation across a few rows is acceptable; no normalized database is needed.
The accepted order appends these fields after the existing columns. Before
delivery, verify consumers that depend on column counts or positional selection.

| New column | Type | Meaning and missing behavior |
| --- | --- | --- |
| `relationship_id` | character | Unique nonmissing persistent ID under the accepted identity policy. Assign existing rows once and retain the mapping through corrections and sorting. |
| `source_citation` | character | Full reference for the source study; NA_character_ if not yet recovered for a legacy row. Keep existing short `reference` values unchanged. |
| `source_url` | character | DOI URL or other stable source location where available; NA_character_ when unavailable. |
| `source_locator` | character | Equation/table/figure/page and subgroup needed to find this relationship; NA_character_ when unavailable. |
| `extraction_method` | character | `published_equation`, `graph_reconstruction`, or `unavailable`; this is provenance, not a quality rank. |
| `drainage_area_min` | double | Verified lower reported sample drainage-area bound in square miles; NA_real_ if unavailable or still unverified. |
| `drainage_area_max` | double | Verified upper reported sample drainage-area bound in square miles; NA_real_ if unavailable or still unverified. |
| `range_status` | character | `source_verified`, `partial`, `unverified_legacy`, or `unavailable`, as defined below. |

Use typed NA rather than blank strings or "Unavailable" text in missing data
cells. The two controlled status columns use explicit codes instead of NA so
users can distinguish known provenance states. Display unavailable values as
"Unavailable" in summaries. Preserve raw source/extraction notes in the existing
preparation documentation instead of multiplying optional columns now.

## Range evidence and validation

- `source_verified`: both numeric bounds are supported by the source, finite,
  positive, and ordered min <= max. Compare strictly below/above for extrapolation;
  exact endpoints are within range. No undocumented numerical buffer is applied.
- `partial`: exactly one source-supported numeric bound is known. Compare only
  against that bound; do not call the remaining side verified or in-range.
- `unverified_legacy`: a legacy range string exists but its empirical meaning
  has not been checked. Keep the string, leave both new numeric bounds NA, and
  expose the status. Do not treat digitized graph endpoints as verified samples.
- `unavailable`: no reported empirical range has been established; both numeric
  bounds are NA. Calculate if an equation exists under the accepted policy.

An author-stated application limit that differs from the sample range belongs
in source notes and user guidance; do not silently replace the established
sample-range meaning. Supporting separate automatic application-limit checks
would require a further contract. A range audit may correct an existing string
with source evidence and release notes; preserving compatibility is not a reason
to present an acknowledged erroneous range as verified.

For new records, sample size must be a positive whole count when reported; keep
its established storage type and NA when unavailable. Preserve source R-squared
and recurrence definitions; do not invent fit statistics or default recurrence
intervals. Inspect surprising values against the source rather than quietly
clipping them to a convenient range. Equation coefficients must produce the
published supported relationship in the declared units.

## Retrieval and reproducibility

The table accessor returns the packaged snapshot with documented column types.
Approved metadata filters combine across arguments with AND and within a supplied
selection vector with OR; empty results retain the complete schema.
Unknown filter names or invalid argument types error. Valid filters matching no
record return zero rows. Exact exported filter signatures are in the accepted
[calculation interface](calculation-interface.md).
These are discovery semantics, separate from RHG's strict positional calculations.

Migration/rebuild should preserve row identity and existing text lookups, and
generate any reviewable text copy from the same data-preparation result. A new
column is an API change requiring verification, not an instruction to add it now.

## Acceptance examples (accepted)

- Sorting and rebuilding keep each relationship's ID and coefficients associated.
- A legacy graph row with no verified sample range remains retrievable and
  calculable, while its new range fields clearly do not claim verified limits.
- A published range 0.2–42.6 is stored without loss of the decimal upper bound.
- Missing sample size remains numeric NA in data and displays as unavailable.
- No-match metadata filtering returns a typed empty table; an unfiltered call
  still returns all rows. No new column changes the numeric RHG output shape.
