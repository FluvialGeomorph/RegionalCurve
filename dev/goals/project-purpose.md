# RegionalCurve purpose and requirements

Status: Working specification. Purpose, users, and responsibility boundaries below
record explicit maintainer statements from 2026-12-04. Detailed requirements and
acceptance examples remain drafts for review; this is not a complete, accepted
implementation baseline.

## Confirmed direction

The maintainer has requested iterative development of a written specification
and supporting documentation before further package development. These documents
are intended to govern ongoing agentic development of this established R package.

Develop the specification through conversation with the maintainer. Record
confirmed intent, proposals, observed behavior, and unresolved questions distinctly.
Present substantive requirements for acceptance before implementing them, following
[the onboarding workflow](../workflows/conversational-onboarding.md).

## Purpose and project role

Maintainer-confirmed intent: Assemble the findings of widely dispersed published
regional-curve studies into a single database to streamline their use in analysis.
This is a convenience compilation of widely available public findings with simple
retrieval/application functions, not a novel scientific method or model-development
project. Preserve the established scientific meanings rather than inventing them.
Comprehensive compilation is the goal. Published regional-curve studies are
eligible regardless of geography. Publication-type criteria and a method for
assessing completeness remain unresolved.

The project began by compiling commonly referenced CONUS regional curves in the
fluvial geomorphic literature. As an internally developed USACE project, its
focus is North America; coverage may grow to support USACE projects worldwide.
This development focus does not impose a geographic exclusion rule or claim
that the current database is globally comprehensive.

`RegionalCurve` was built specifically to support the R package
[`fluvgeo`](https://github.com/FluvialGeomorph/fluvgeo) as a module of the
FluvialGeomorph project. This relationship is part of its intended purpose.
The [fluvgeo application review](../architecture/fluvgeo-consumers.md) records
observed consumers and proposed compatibility requirements; the detailed contract
still needs review.

## Existing capabilities as evidence

The following describes documented or inspected implementation, not an accepted
requirement to preserve every current behavior:

- `R/regional_curve.R` documents a North American regional-curve dataset with
  coefficients, study references, and supporting metadata.
- `R/RHG.R` calculates area, depth, width, or discharge from a selected region's
  power relationship. It documents drainage area in square miles and results
  in square feet, feet, or cubic feet per second, depending on dimension.
- `NAMESPACE` exports functions for discovering, calculating, and plotting
  regional relationships, including functions supporting graph-derived curves.
- `data-raw/Regional_Curve_Database.Rmd` describes combining published equations
  with coefficients recovered from older graphs. Its methods description still
  has an unfinished intercept-method section.
- `NEWS.md` records vectorized calculations and comparison plots as established
  capabilities. Tests and vignettes are available as further behavioral evidence.

These observations come from repository inspection. Runtime behavior, scientific
correctness, source-study fidelity, and completeness have not yet been verified.

## Users and desired outcomes

Maintainer-confirmed intent: Primary users are fluvial geomorphologists and
engineers. They should be able to find, compare, and apply published regional
curves confidently in their analyses.

Users retain responsibility for deciding whether a curve is appropriate for
their site. A computed estimate is only as strong as the underlying study.
Users need to investigate the methods of the individual study supplying a
region's parameters and evaluate applicability in light of the broader
regional-curve literature.

Study quality considerations identified by the maintainer include regional
homogeneity, sample size, sample distribution across watershed drainage sizes,
and goodness of fit. The maintainer's example of hundreds of well-distributed
samples in a relatively homogeneous region with strong fit illustrates possible
reliability; it does not establish a minimum sample count, a numerical fit
threshold, an automatic quality score, or a guarantee of site applicability.

See [study provenance and informed application](../features/study-provenance.md)
for the emerging supporting requirements and unresolved design choices.

## Scope and boundaries

Confirmed scope: Compile published regional curves and support finding,
comparing, and applying them, with access to the underlying studies needed for
informed professional judgment.

Maintainer-confirmed information scope: Expose the source, sample size, goodness
of fit, and drainage area range. Users consult the original study for detailed
methods. The owning requirements are in
[study provenance and informed application](../features/study-provenance.md).
Curves remain available when study metadata are missing, with missing attributes
explicitly marked as unavailable.

Maintainer-confirmed future direction: Associate polygon geometry with regions
to support spatial retrieval. This is a high-value future enhancement; the
initial benefit came from compiling curves retrievable by textual region name.
Defensible approximate polygons are allowed, with their sources and uncertainty
clearly documented. See
[region geometry and spatial retrieval](../features/region-geometry.md) for the
owning requirements and unresolved criteria for defensibility.
Spatial lookup must return all matching curves for user comparison and selection.

Accepted future enhancement: Calculate outside a study's drainage area range
with an extrapolation warning, allow automated consumers to record the diagnostic
while completing deterministic products, and require production report/export
verification before release. See
[drainage area limits and downstream outputs](../features/drainage-area-limits.md)
for the observed baseline, targeted warning probes, and implementation requirements.

Unresolved: Publication-type and other inclusion criteria, representation of
unavailable metadata, and the intended limits of calculation and visualization
capabilities. Spatial data sources, criteria and review for defensible
approximations, uncertainty representation, and retrieval behavior also remain
to be specified.

## Scientific and compatibility requirements to develop

| Owning document | Authority and remaining review |
| --- | --- |
| [Study provenance](../features/study-provenance.md) | Confirmed required attributes and missing-metadata policy; detailed representation and interfaces remain draft. |
| [Curve compilation and retrieval](../features/curve-compilation.md) | Confirmed convenience-package scope, with proposed extraction, equation, unit, API, documentation, and reproducibility requirements. |
| [Drainage area limits](../features/drainage-area-limits.md) | Accepted future calculation/diagnostic policy and production verification requirement; implementation and diagnostic interfaces remain future work. |
| [Region geometry](../features/region-geometry.md) | Confirmed future polygon capability, defensible approximations with documented sources/uncertainty, and all-matches lookup; matching rules and schema remain unresolved. |
| [Domain guidance](../architecture/regional-curve-domain.md) | Established scientific context, algebra, and source references; not a validation of individual records. |
| [fluvgeo application review](../architecture/fluvgeo-consumers.md) | Observed use and unresolved semantic/unit findings; proposed compatibility requirements. |

Follow [curve curation](../workflows/curate-regional-curves.md) for source-based
additions/corrections under accepted requirements. Do not duplicate those owners
in a separate requirements catalog.

## Acceptance criteria and implementation alignment

The feature documents contain emerging acceptance examples. The extrapolation
policy includes an accepted production report/export verification requirement.
Concrete source-backed fixtures, numerical tolerances, detailed interfaces, and
most feature acceptance criteria remain to be reviewed.

The high-level intent above records the maintainer's explicit answers; the
detailed written requirements and acceptance examples still need review.
Implementation conformance has not been assessed against that emerging spec.
Existing behavior must not be treated as correct solely because a test preserves
it. Record specific mismatches in the owning requirement as review progresses.
