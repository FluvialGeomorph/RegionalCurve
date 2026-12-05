# Calculation and selection interface

Status: Interface and acceptance examples accepted by the maintainer on
2026-12-04. This is target behavior, not implemented functionality.

Owners: [curve compilation](../features/curve-compilation.md),
[curve metadata](curve-metadata.md), and
[spatial lookup](region-polygons.md).

## Metadata selection

Extend the existing accessor to
`regional_curves(region_name = NULL, dimension = NULL, relationship_id = NULL, region_id = NULL)`.

- No arguments returns the full packaged table in its curated order, as today.
  Filters preserve that order, columns, and classes; no geometry column is added.
- Each filter is NULL or a character vector of exact values. NULL leaves that
  field unrestricted; character(0) selects no rows. Reject NA filter values and
  non-character filters rather than guessing. Valid unmatched labels or IDs
  yield a typed empty table; this is discovery, not a numeric evaluation error.
- Combine arguments with AND and values within an argument with OR, as already
  accepted. Duplicate selections do not duplicate rows. Do not fuzzy-match,
  implicitly rank, or recycle filter vectors positionally.
- A region_id filter uses the small accepted region/relationship mapping; it
  does not load or intersect polygons. Curves without mappings remain visible
  in unrestricted and other applicable nonspatial queries.

## Direct numeric calculation by ID

Provide one helper:
`regional_dimensions(relationship_id, drainage_area)`.

Each ID selects exactly one compiled equation and therefore its dimension and
units. Require equal-length character ID and plain numeric drainage-area vectors;
return an ordered numeric vector, one value per pair. Repeated IDs are allowed.
Apply the accepted invalid-input, NA propagation, empty-vector, range-warning,
and nonfinite-result policies. Unknown/blank/NA IDs error with input positions.
Do not accept a dimension argument that could conflict with the selected ID.
Users inspect the metadata table for units before combining different dimensions.

Preserve RHG's current formal arguments, region-string meanings, established
units, and ordered numeric return contract. Keep documented RHG examples explicit
about dimensionType; changing its legacy multi-value formal default is outside
this increment. New validation and warning policies remain intentional target
changes requiring the accepted downstream checks and release notes.

Both numeric accessors must evaluate the same curated equation and use the same
range/condition policy. Share the necessary internal calculation rather than
implementing two competing evaluators. No formula language, custom result class,
new model fitting, or automatic unit inference is needed.

## Acceptance examples (accepted)

- An old no-argument regional_curves call still returns every curve in the same
  order; a filter does not silently convert factor fields or drop metadata.
- Spatial lookup returns IDs that can be passed directly to regional_dimensions;
  calculation agrees with the corresponding unambiguous RHG text request.
- Repeating one ID at two drainage areas returns two positional numeric results.
- A valid but unmatched metadata filter yields zero rows; asking to evaluate an
  unknown relationship ID errors. These are intentionally different operations.
- Nonspatial metadata and calculation work without loading sf or polygon assets.

Exact help text, source-backed numeric fixtures, and implementation organization
remain normal development work after review and authorization.
