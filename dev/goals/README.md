# Goals

## Project specification

Start with [RegionalCurve purpose and requirements](project-purpose.md).
The maintainer approved the documentation developed so far on 2026-12-04.
It records accepted purpose, requirements, future policies, domain guidance,
fluvgeo application context, and the curation workflow, with open choices and
implementation gaps preserved. The subsequent
[package defaults and recommendations](../features/curve-compilation.md#accepted-defaults)
are also accepted. The [metadata contract](../schemas/curve-metadata.md) and
[spatial defaults](../features/region-geometry.md#accepted-spatial-defaults) are
accepted with polygon-only region representation. The
[polygon-region API](../schemas/region-polygons.md), diagnostic policy, and
concrete fluvgeo verification requirements are also accepted, including the
calculation interface, condition fields, and release-readiness details. The new
[comparison-plot requirements](../features/curve-comparison.md) await review.

## Maintaining goals

Help project experts express and review the written specification that governs
the work. Tooling supports their authorship; experts retain authority over intent.

Record maintained project scope, desired outcomes, constraints, and success criteria here. Update these artifacts when the repository's intended outcomes change.

Before feature implementation, populate purpose-named goal/requirement artifacts
and link them here. State the project's core problem, users, desired outcomes,
scope, design boundaries, and acceptance criteria; distinguish confirmed intent,
observed legacy behavior, proposals, and unknowns. Present the governing documents
for human acceptance. Creating this scaffold does not populate or accept them.

Keep stable purpose distinct from the current increment. Subsequent agents must
read the linked governing purpose and requirements before selecting feature
workflows; those workflows must not silently weaken the project's goals.
