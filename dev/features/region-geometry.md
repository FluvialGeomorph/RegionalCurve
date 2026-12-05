# Region geometry and spatial retrieval

Status: Maintainer-confirmed high-value future capability, approximation
policy, and all-matches lookup policy. Detailed requirements, acceptance examples, and further precision
safeguards below are proposals for review.
This document does not authorize implementation or establish a delivery order.

Governing purpose: [RegionalCurve purpose and requirements](../goals/project-purpose.md).

## Confirmed intent and historical context

The maintainer identifies missing polygon geometry for each region as a major
omission from the original project. The initial benefit was compiling curves
and retrieving them by textual region name. A future enhancement should associate
polygon geometry with regions to support spatial retrieval.

As described by the maintainer, older studies, including the original regional
curve work, often define broad areas with descriptions such as "Eastern USA."
Newer studies may specify a state or physiographic region with established GIS
geometry. These statements guide requirements elicitation; individual source
definitions and candidate GIS boundaries have not yet been investigated.

## Confirmed approximation policy

Approximate polygons are permitted where defensible. Their sources and
uncertainty must be clearly documented. Permission to approximate does not
establish that any particular historical region has a defensible approximation.
Criteria for defensibility, review responsibility, and the representation of
uncertainty remain to be specified.

## Confirmed spatial lookup outcome

Spatial lookup must return all matching curves so users can compare them and
decide which is appropriate for their site. It must not select a single preferred
curve in place of returning the matches. This records the maintainer's explicit
direction; it does not yet define the spatial matching predicate or result schema.

Whether lookup inputs should be a site point, study-area geometry, or both, and
whether direct polygon retrieval is also required remain unresolved. Spatial
matches do not establish suitability for a site.

## Proposed safeguards and acceptance examples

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

These are draft safeguards, not accepted geometry construction or selection
rules. No vector dataset is being created or changed in this requirements work.
Before implementation, follow the workspace's applicable vector compatibility
investigation and establish any cross-package data contracts.

## Open choices

- What evidence makes an approximate boundary defensible, who reviews it, and
  how should its source and uncertainty be recorded and displayed? What should
  happen when no defensible approximation can be established?
- What spatial inputs and matching rules must be supported, and what should
  happen for missing geometry, boundary points, or no matches? All matching
  curves must be returned when more than one matches; ordering and identifying
  those results remain to be specified.
- What GIS sources, versions, licensing, coordinate reference systems, precision,
  and maintenance procedures are appropriate?
- How should polygons relate to studies, named regions, and individual curves,
  including multiple studies using the same name or changing boundaries?
- What compatibility must future spatial support maintain for textual region
  lookup and existing `fluvgeo` consumers?

## Implementation alignment

This is a recorded future capability, not a completed feature or a verified
contract. No geometry inventory, source-study boundary review, or implementation
verification has been performed for this specification.
