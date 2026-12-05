# Region geometry and spatial retrieval

Status: Future capability, policies, safeguards, spatial defaults, and acceptance
examples accepted by the maintainer on 2026-12-04, with explicit polygon-only
region representation. Explicit proposals remain pending review.
This document does not authorize implementation or establish a delivery order.

Governing purpose: [RegionalCurve purpose and requirements](../goals/project-purpose.md).

## Confirmed intent and historical context

The maintainer identifies missing polygon geometry for each region as a major
omission from the original project. The initial benefit was compiling curves
and retrieving them by textual region name. A future enhancement should associate
polygon geometry with regions to support spatial retrieval.

Regions are areal units and must be represented only by polygonal geometry.
Never use a point, centroid, line, or bounding-box center as a region's stored
representation or as a substitute for unavailable polygon geometry. A point
submitted by the user is a query location: lookup must be able to return all
region polygons it intersects. Query points and stored regions have distinct
roles. Approximate regions must also be polygons with documented uncertainty.
Existing curves without defensible polygons remain available nonspatially;
missing geometry is explicit rather than replaced with a point.

As described by the maintainer, older studies, including the original regional
curve work, often define broad areas with descriptions such as "Eastern USA."
Newer studies may specify a state or physiographic region with established GIS
geometry. These statements guide requirements elicitation; individual source
definitions and candidate GIS boundaries have not yet been investigated.

## Confirmed approximation policy

Approximate polygons are permitted where defensible. Their sources and
uncertainty must be clearly documented. Permission to approximate does not
establish that any particular historical region has a defensible approximation.
The accepted spatial defaults below define required evidence and review.
The accepted polygon-region contract defines the field layout for that evidence.

## Confirmed spatial lookup outcome

Spatial lookup must return all matching curves so users can compare them and
decide which is appropriate for their site. It must not select a single preferred
curve in place of returning the matches. This records the maintainer's explicit
direction. The accepted spatial defaults below cover point and study-area
queries and direct polygon retrieval; exported signatures are defined in the
accepted polygon-region contract.
Spatial matches do not establish suitability for a site.

## Accepted safeguards and acceptance examples

- Given a study that explicitly uses an established boundary, the associated
  polygon should be traceable to both the study definition and the GIS source,
  including the boundary version where relevant. Sharing a region name alone
  should not establish equivalence.
- Given an imprecise description such as "Eastern USA," the package should
  distinguish a source-supported boundary, an interpreted approximation, and
  unavailable geometry. When a defensible approximation is used, its source
  and uncertainty must be clearly documented under the confirmed policy.
- Given overlapping study regions, spatial retrieval should preserve the
  distinction between candidate relationships and return all matching curves,
  consistent with the confirmed lookup outcome. A spatial match should not be
  presented as evidence of study quality or site suitability.

Particular source boundaries still need evidence and reviewed construction.
No vector dataset is being created or changed in this requirements work.
Before implementation, follow the workspace's applicable vector compatibility
investigation and establish any cross-package data contracts.

## Remaining design work

The accepted [polygon-region contract](../schemas/region-polygons.md) defines
region/mapping fields, multipart representation, and region-list lookup results.
Particular GIS sources, stored CRS, and distribution format remain to be selected
when the spatial increment is prepared. The accessor names regional_lookup and
regional_regions are accepted. Keep established text lookups and RHG numeric
behavior stable.

## Implementation alignment

This is a recorded future capability, not a completed feature or a verified
contract. No geometry inventory, source-study boundary review, or implementation
verification has been performed for this specification.

## Accepted spatial defaults

Keep this a separate future increment after core data/range reconciliation.
Use an ordinary sf polygon table plus a small relationship-to-region mapping;
avoid copying the same polygon for each dimension. Geometry identity is distinct
from `relationship_id`. Several relationships may share one documented boundary,
while similarly named regions need not share geometry. Fields and accessor
signatures are defined in the [accepted polygon-region contract](../schemas/region-polygons.md).
Source GIS assets, storage CRS, and distribution format remain increment-specific
choices; no vector dataset is created by this specification work.

- **Inputs:** Initially accept one site point or one study-area polygon at a time
  as sf/sfc with a known CRS. No geocoding, guessed CRS, or implicit interpretation
  of a bare coordinate pair. Batch convenience can wait for demonstrated need.
- **Matches:** A point matches polygons covering it, including their boundaries.
  A study-area polygon matches intersecting regions, including boundary contact.
  Return all associated curves, deduplicated and ordered by relationship ID.
  Do not use centroid-only matching, nearest-region fallback, ranking, or an
  undocumented buffer. Boundary inclusion is candidate discovery, not suitability.
- **Coordinate handling:** Use CRS-aware sf operations, with an explicit closed
  boundary model where relevant, and test geographic/projected cases. Transform
  compatible inputs for the predicate rather than dropping their CRS. This
  behavior uses the mechanisms in the
  [sf predicate documentation](https://r-spatial.github.io/sf/reference/geos_binary_pred.html).
- **Return values:** Default spatial discovery returns the same curve metadata
  table, with geometry provenance recoverable by region identity. Provide a
  way to retrieve the distinct matched regions for a submitted point, and a
  separate geometry accessor returning polygon sf when geometry itself is wanted. Exact
  names/signatures are in the accepted polygon-region contract; RHG remains numeric.
- **Missing/no matches:** Missing region geometry does not remove a curve from
  the nonspatial catalog. Omit it from spatial matching and document incomplete
  spatial coverage. Return a typed zero-row result for no matches; distinguish
  this from invalid input and from evidence that no suitable curve exists.
- **Approximation evidence:** Require a source-backed boundary rationale,
  source/GIS reference and version where known, a reproducible construction note,
  and a qualitative uncertainty description. A maintainer or designated domain
  reviewer accepts the approximation. Do not invent a numeric confidence or
  buffer distance. Mark no defensible boundary as unavailable geometry.
- **Errors and repairs:** Reject empty, invalid, or missing-CRS query geometry
  with an actionable error. Fix curated region geometry through reviewed data
  preparation; do not silently repair or reshape it during lookup.

Accepted examples: a site on a shared boundary returns both regions' curves;
a study area spanning overlapping polygons returns every distinct relationship
once; a query outside coverage yields a typed empty table; an approximate match
retains its uncertainty information and receives no automatic suitability rank.
A point query can also return the distinct intersected regions, each backed by
polygon geometry; no stored point can satisfy a region match.
