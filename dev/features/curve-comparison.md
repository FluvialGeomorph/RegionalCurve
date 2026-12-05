# Curve comparison and plot interpretation

Status: New draft for maintainer review. This completes the existing comparison
capability's requirements; it does not authorize a new plotting framework or
change implemented plot behavior.

Owners: [project purpose](../goals/project-purpose.md),
[curve compilation](curve-compilation.md), and
[verified range metadata](../schemas/curve-metadata.md).

## Existing evidence

`region_graph` and `region_dimension_graph` use `region_min_max` and produce
ggplot-based comparisons with drainage area and dimension axes. `region_min_max`
currently parses range strings. The earlier review identified decimal parsing
and graph-endpoint provenance as issues requiring verification; neither has been
corrected by this specification work.

## Proposed requirements

- Retain existing plotting functions and their established ggplot-compatible
  return behavior. Improve those functions and their documentation rather than
  create a parallel plotting API or visualization dependency stack.
- Use accepted numeric, source-verified range bounds for default curve extents.
  A partial, unavailable, or unverified legacy range does not supply a complete
  default plotting interval. Do not infer endpoints from a broad region label,
  digitization coordinates, or another study's range.
- Permit a caller to supply an explicit finite positive plotting interval through
  a compatible additive option, with lower < upper. Select the exact option name
  during implementation review. This is a display/calculation domain, not a
  replacement for the study's reported range or evidence of site applicability.
- For default comparisons, omit relationships lacking a verified complete
  interval and issue a concise, controllable message identifying them and how to
  supply an explicit interval. If none can be plotted, error clearly instead of
  returning a misleading blank plot. Keep omitted curves available in the table.
- Apply the accepted evaluator and warning policy when an explicit interval
  evaluates beyond known bounds. Clearly identify extrapolated portions in the
  plot or caption; label range evidence as unavailable/partial when it cannot be
  fully assessed. Do not imply that a quiet or suppressed warning establishes
  source support for a plotted extent.
- Label drainage area separately from channel cross-sectional area, with the
  established units. Separate dimensions into appropriate axes/facets, retain
  source/lookup identity in legends or recoverable metadata, and document log
  axes. Do not make numerical comparisons across incompatible units.
- Missing equations are unavailable, not zero-valued curves. Identify unavailable
  requested dimensions rather than silently synthesizing them. Source goodness
  of fit, interval uncertainty, and local fluvgeo RMSE/MAE remain different ideas.
- Plotting multiple relationships is comparison support, not an automatic rank
  or recommendation. Do not add confidence ribbons unless the underlying study
  supplies enough information for the stated interval and its meaning is reviewed.

These are intentional target changes where current helpers rely on unverified
range strings. They require source/data reconciliation, updated examples and
release notes, and the accepted fluvgeo plot/report checks before delivery.
Existing regional numeric calculations remain independently available.

## Proposed acceptance examples

- A verified range 0.2–42.6 produces those exact data endpoints before display
  rounding; the upper endpoint does not become 6 through string parsing.
- An unverified graph-derived range is identified as such and is not displayed
  as the study's verified sample domain.
- A mixture of plottable and unknown-range curves returns the comparison and
  identifies omitted relationships. An explicit interval can include those
  curves without silently changing their stored metadata.
- A requested dimension with no source equation never becomes a zero line.
- Existing report composition still accepts the returned plot object, and
  original source references remain recoverable for every displayed curve.
