# RegionalCurve purpose and requirements

Status: Documentation developed through the preceding review was approved by
the maintainer on 2026-12-04. Its requirements, safeguards, and acceptance examples
are the accepted baseline within their stated scope. Open questions remain open;
approval does not establish implementation conformance or authorize feature work.
The subsequent defaults and data-package recommendations were also accepted on
2026-12-04. New drafts explicitly marked proposed remain pending review.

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
eligible regardless of geography under the
[accepted publication criteria](../features/curve-compilation.md#publication-eligibility).
A method for assessing coverage completeness remains to be developed.

The project began by compiling commonly referenced CONUS regional curves in the
fluvial geomorphic literature. As an internally developed USACE project, its
focus is North America; coverage may grow to support USACE projects worldwide.
This development focus does not impose a geographic exclusion rule or claim
that the current database is globally comprehensive.

`RegionalCurve` was built specifically to support the R package
[`fluvgeo`](https://github.com/FluvialGeomorph/fluvgeo) as a module of the
FluvialGeomorph project. This relationship is part of its intended purpose.
The [fluvgeo application review](../architecture/fluvgeo-consumers.md) records
observed consumers and accepted compatibility requirements; unspecified interface
details still need review.

## Existing capabilities as evidence

RegionalCurve has been an R package from its beginning. The current effort
formalizes and maintains its requirements, rather than introducing R packaging.
The maintainer identifies evolving rOpenSci guidance and the canonical
palmerpenguins/gapminder examples as continuing references for good practice.
Apply relevant improvements through the existing R development workflow and
review material changes; external guidance does not silently amend this spec.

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
Regions are represented only by polygons. A submitted point is a query for
intersecting regions, never a stored representation of a region. Lookup must
support retrieving the distinct matched regions as well as their curves.

Accepted future enhancement: Calculate outside a study's drainage area range
with an extrapolation warning, allow automated consumers to record the diagnostic
while completing deterministic products, and require production report/export
verification before release. See
[drainage area limits and downstream outputs](../features/drainage-area-limits.md)
for the observed baseline, targeted warning probes, and implementation requirements.

Accepted defaults now cover publication types, equation support, relationship
identity, invalid inputs, typed missing values, and simple release-based table
access. The additive metadata contract and spatial defaults are also accepted.
The polygon-table layout, lookup/accessor API, diagnostic policy, and concrete
fluvgeo verification requirements are also accepted, including calculation/filter
signatures, exact warning fields, and release-readiness details. The new
[comparison-plot requirements](../features/curve-comparison.md) remain a draft.
Particular GIS assets/storage and source-backed fixtures are selected when their
implementation increment is prepared; they do not require a larger framework.

## Scientific and compatibility requirements to develop

| Owning document | Authority and remaining review |
| --- | --- |
| [Study provenance](../features/study-provenance.md) | Accepted information requirements and acceptance examples; unspecified representation and interfaces remain open. |
| [Curve compilation and retrieval](../features/curve-compilation.md) | Accepted compilation requirements, publication/equation/input defaults, identifiers, and data-package recommendations. |
| [Drainage area limits](../features/drainage-area-limits.md) | Accepted calculation/diagnostic policy, exact condition fields, and production verification. |
| [Region geometry](../features/region-geometry.md) | Accepted polygon-only regions, approximation evidence/review, point and study-area queries, and inclusive all-matches lookup. |
| [Domain guidance](../architecture/regional-curve-domain.md) | Established scientific context, algebra, and source references; not a validation of individual records. |
| [fluvgeo application review](../architecture/fluvgeo-consumers.md) | Observed use, accepted compatibility/verification matrix, and unresolved semantic/unit findings. |
| [Data-package patterns](../architecture/data-package-patterns.md) | Accepted review and recommendations; rOpenSci, palmerpenguins, and gapminder remain examples to follow. |
| [Minimal metadata contract](../schemas/curve-metadata.md) | Accepted additive fields, missing values, source/range validation, and metadata filter semantics. |
| [Polygon-region contract](../schemas/region-polygons.md) | Accepted field layout, multipart polygon representation, and regional_lookup/regional_regions API. |
| [Calculation and selection](../schemas/calculation-interface.md) | Accepted named metadata filters and direct numeric relationship-ID evaluator. |
| [Curve comparisons](../features/curve-comparison.md) | New draft plot extents, unavailable relationships, explicit display intervals, and source interpretation. |

Follow [curve curation](../workflows/curate-regional-curves.md) for source-based
additions/corrections under accepted requirements. Do not duplicate those owners
in a separate requirements catalog.

## Acceptance criteria and implementation alignment

The feature documents contain accepted examples of successful behavior within their defined
scope. The extrapolation policy includes the production report/export
verification requirement. Concrete source-backed fixtures, numerical tolerances,
and unspecified implementation details remain to be resolved. Comparison-plot
requirements contain new examples awaiting review. The calculation, condition,
release-readiness, polygon/API, and consumer verification requirements are accepted.

The remaining implementation choices are bounded: select real source/GIS assets
and their CRS/distribution when spatial support is prepared; establish small
source-backed fixtures and justified tolerances; reconcile the recorded legacy
data/help and fluvgeo semantic/unit gaps; and demonstrate the accepted checks.
These are not reasons to add further architectural layers or endlessly redraft
settled product requirements. Bring back only material new scientific/API choices
for review.

The maintainer's approval accepts the documentation developed so far; it does
not resolve choices that those documents explicitly leave open. Implementation
conformance has not been established against this baseline.
Existing behavior must not be treated as correct solely because a test preserves
it. Record specific mismatches in the owning requirement as review progresses.
