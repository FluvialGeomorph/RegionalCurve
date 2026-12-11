# Curate a published regional curve

Status: Procedure and linked governing contracts accepted by the maintainer on
2026-12-04. Follow each owner for its current scope and evidence needs. The
comparison-plot requirements remain draft and require acceptance before use;
this procedure does not authorize implementation by itself.

## Trigger and authority

Use when adding, correcting, rebuilding, or documenting study relationships.
Start with the [purpose](../goals/project-purpose.md),
[compilation requirements](../features/curve-compilation.md),
[domain guide](../architecture/regional-curve-domain.md), and
[consumer context](../architecture/fluvgeo-consumers.md).
Respect each document's distinction between accepted policy and proposals.
This procedure supports a convenience compilation; it does not require a new
scientific model, custom runtime, or full reanalysis of every source study.

## Procedure

1. Establish the request and governing accepted requirements. If publication
   eligibility, equation support, units, or selection semantics are unresolved
   for the task, draft that choice in its owning feature and obtain review
   before implementation. Read-only source assessment may continue.
   After acceptance or a newly discovered source conflict, use
   [specification consistency](maintain-specification-consistency.md) to reconcile
   the owning requirement and affected summaries; keep unresolved scientific
   issues explicit rather than silently selecting one interpretation.
2. Inspect the actual source equation/table/figure and study limitations, existing
   compiled record and preparation steps, help, tests, and consumers. Keep exact
   page/table/figure references where available. If access is incomplete, state
   which findings remain unverified; do not reconstruct a source from memory.
3. Identify study, region/subgroup, dimension, predictor, units, coefficients,
   extraction method, and available sample size, fit, and drainage-area domain.
   Preserve missing attributes as unavailable. Distinguish graph coordinates
   from the empirical sample range and precise polygons from approximations.
4. Check the transformation algebra, including multiplicative versus log
   intercept, graph recovery, unit conversions, and source bias corrections.
   Do not refit or simplify an unsupported equation silently. Record unresolved
   source inconsistencies and proposed corrections for review.
5. Before authorized changes, assess stable text lookups, uniqueness, numeric
   output shape, missing dimensions, repeated/vector inputs, and units against
   fluvgeo consumers. Any vector dataset work must also follow the workspace's
   applicable legacy compatibility and FGDB investigation requirements.
6. Implement only within reviewed requirements using the existing R package
   workflow. Keep preparation inputs and curated outputs reproducibly connected;
   update help/vignette sources and derive generated documentation as appropriate.
   Explain source corrections and their numeric/consumer impact in release notes.
7. Verify source examples or reconstructed graph points with defensible precision,
   relevant API behavior, and affected downstream products. For the future
   extrapolation feature, the accepted policy explicitly requires production
   report/export verification before release; the earlier warning probe is not
   release qualification. Follow the ordinary package checks proportionate to
   the actual change.
8. Update the owning requirements with verification evidence and remaining
   mismatches. Review Git status/diff and preserve unrelated work. Do not claim
   scientific correctness from structural checks, an existing coefficient test,
   or successful report generation alone.

## Representative failure cases

- A source omits sample size: retain the curve and mark the attribute unavailable.
- A source has no discharge relationship: do not synthesize one from width or
  replace an unavailable result with zero.
- A new study reuses a region name: resolve identity and compatibility before
  admitting an ambiguous calculation lookup.
- A historical label is vague: use the confirmed approximation policy, with
  defensibility, source, and uncertainty reviewed; do not invent precise extent.
- A reported equation has additional predictors: return to the support decision
  rather than discard those terms to fit the current table.
- A source correction changes estimates: retain its evidence and assess consumers;
  do not silently refresh tests merely to match the new output.

## Completion evidence

Report which source and requirement governed the change, what was changed,
which source/API/downstream checks actually ran, and unresolved limitations.
Update the maintained owner rather than creating a routine completion report.
