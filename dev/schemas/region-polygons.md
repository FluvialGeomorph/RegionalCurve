# Polygon regions and spatial lookup

Status: Field/API contract and acceptance examples accepted by the maintainer
on 2026-12-04. This defines target behavior, not implemented functionality.
Specific GIS assets, storage CRS, and distribution format remain open.

Owners: [spatial policies](../features/region-geometry.md) and
[curve metadata](curve-metadata.md).

## Region representation

Use one ordinary sf region table. Normalize areal shapes to MULTIPOLYGON so a
single region can include disconnected pieces and holes without splitting its
identity. POLYGON inputs may be converted without changing their area or shape.
Reject POINT, MULTIPOINT, line, and mixed GEOMETRYCOLLECTION region representations;
never convert a point to an arbitrary buffered region. Multipart polygons still
represent areas; they are not collections of representative points.

| Field | Accepted meaning |
| --- | --- |
| `region_id` | Persistent nonmissing character ID, for example reg000001; independent of curve IDs, names, row order, and polygon coordinates. |
| `region_name` | Source-defined region label; may repeat across different region IDs. Does not rename existing curve lookup strings. |
| `geometry_status` | `source_defined`, `approximate`, or `unavailable`; these are evidence categories, not suitability rankings. |
| `geometry_source` | Source-study boundary and GIS citation/URL where available; typed NA when unavailable. |
| `boundary_version` | Identifiable GIS edition/date when known; typed NA otherwise. |
| `construction_notes` | Reproducible derivation, including any interpretation or reviewed repair; required for an approximation. |
| `uncertainty_notes` | Meaningful qualitative limits, required for an approximation; no invented confidence percentage. |
| `geometry` | Polygonal sf geometry with known CRS. A documented empty MULTIPOLYGON represents unavailable geometry only. |

For source_defined and approximate records require valid nonempty polygonal
geometry and source evidence. Unavailable geometry never participates in spatial
matching. Empty polygon geometry retains a catalog row without pretending a
boundary exists. No centroid or point placeholder is permitted.

Use one small mapping with `relationship_id` and `region_id`. Each mapped
relationship references one source-defined areal region; multiple dimensions
and studies may reference a region when the definition genuinely agrees. Missing
mapping remains explicit during legacy reconciliation. Combine disconnected
pieces belonging to the same region into its multipart shape. Name equality or
identical coordinates alone is insufficient evidence to merge region identities.
Exact source/GIS assets, storage CRS, and distribution format are still open.

## Accepted small public interface

- `regional_lookup(location, result = c("curves", "regions"))`: one known-CRS
  sf/sfc site point or study-area polygon. Preserve accepted curve-discovery
  default; `result = "regions"` explicitly returns the distinct intersected
  regions requested by the maintainer. Both modes share the same polygon match.
- Curve mode returns the accepted curve metadata table, deduplicated and ordered
  by relationship ID. Region mode returns a plain metadata table, excluding the
  geometry column, ordered by region ID. No matches return the respective typed
  zero-row table. Neither mode selects a preferred result.
- `regional_regions(region_id = NULL)`: retrieve the polygon sf table, optionally
  selected by region ID. Unavailable shapes remain explicitly flagged. No region
  ID returns a point geometry.

These accepted accessors add discovery without changing RHG's signature,
numeric output, or text-region selection. Nonspatial catalog access and numeric
evaluation must remain usable without loading polygons or requiring GIS inputs.
Do not add implicit downloads or installs to make a lookup work.

## Acceptance examples (accepted)

- A point inside two overlapping polygons returns two distinct region IDs in
  region mode and all associated relationship IDs in curve mode.
- A shared boundary point includes both bordering regions under the accepted
  closed-boundary rules. A point inside a polygon hole does not match its area.
- A multipart region returns one region row even if more than one component
  intersects the query. Its width, depth, and area equations can share that ID.
- A region represented by POINT is rejected during data preparation; it cannot
  satisfy lookup simply because a query shares that point's coordinates.
- An unavailable polygon remains in the nonspatial catalog and is never offered
  as a spatial match. Zero matches do not imply no suitable curve exists.
