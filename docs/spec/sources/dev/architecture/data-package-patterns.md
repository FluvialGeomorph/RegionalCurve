# Established data-package patterns for RegionalCurve

Status: Comparative evidence and recommendations accepted by the maintainer on
2026-12-04. Behavioral requirements are owned by
[curve compilation](../features/curve-compilation.md). This acceptance is not
rOpenSci certification or an authorization to change installed behavior.

## Scope and method

Reviewed first-party project documentation, reference pages, and standard package
guidance. This is a focused design comparison, not a comprehensive survey,
runtime benchmark, code audit, or certification that every exemplar follows every
recommended practice. The projects solve different distribution problems.
rOpenSci-hosted examples are identified below; palmerpenguins and gapminder are
independent examples, not presented as rOpenSci packages.

## Examples worth following

| Example | Observed pattern | Suggested use in RegionalCurve |
| --- | --- | --- |
| [palmerpenguins](https://allisonhorst.github.io/palmerpenguins/) (independent) | Provides a simplified `penguins` table and fuller `penguins_raw`, with explanations of the source data. | Make the useful curated table easy to inspect; retain extraction/source information without turning every use into a data-ingestion task. A second public raw table is optional. |
| [palmerpenguins dataset help](https://allisonhorst.github.io/palmerpenguins/reference/penguins.html) | Documents variable types/units and separate source dataset DOIs and original publication. | Treat field definitions and source-study references as first-class documentation. Distinguish compilation credit from credit for the underlying science. |
| [gapminder](https://jennybc.github.io/gapminder/) (independent) | Centers use on an ordinary table/tibble, with an explicitly described excerpt and larger unfiltered data available. | Keep the public table and honest coverage statement central. Users can filter and join familiar tables without a new framework. This is a teaching-data exemplar, not a model for scientific eligibility decisions. |
| [rnaturalearth](https://docs.ropensci.org/rnaturalearth/) (rOpenSci) | Offers a pre-downloaded subset, simple geographic selection, a documented data-preparation path, and distinct downloads for additional data. | Keep a bundled reproducible core and clearly separate optional expansion. Its source naming and scale distinctions inform future geometry support; country boundaries are not automatically study boundaries. |
| [USAboundaries](https://docs.ropensci.org/USAboundaries/reference/us_states.html) (rOpenSci) | `us_states()` documents date, resolution, state filtering, an sf return value, and references for underlying boundaries. | Use explicit boundary provenance/version and familiar sf objects for the future geometry API. Its historical-date support need not be copied. |
| [rfishbase fb_tbl](https://docs.ropensci.org/rfishbase/reference/fb_tbl.html) (rOpenSci) | Exposes tables from static database snapshots, with an explicit version choice, and warns snapshots may differ from the live website. | Make the exact data snapshot recoverable. Package release version suffices initially here; remote tables, database connections, and snapshot downloads are unnecessary. |

The [USAboundaries project documentation](https://docs.ropensci.org/USAboundaries/)
also distinguishes code licensing from different source-data terms and citations.
This supports documenting source attribution/terms clearly; it does not determine
the legal status of RegionalCurve's individual sources.

## General guidance and its limits

The [rOpenSci Packaging Guide](https://devguide.ropensci.org/pkg_building.html)
advocates consistent APIs and input checking, returning objects rather than
assigning to the global environment, documented datasets and examples, and
considered dependency costs. Apply those principles with the current package's
compatibility obligations. The guide does not prescribe RegionalCurve's source
eligibility, opaque ID format, or exact NA/error policy. Nor does this review
imply an application for software review or a claim of rOpenSci approval.

The [R Packages data chapter](https://r-pkgs.org/data.html), recommended as part
of the rOpenSci guide's broader package-development reading, describes exported
data, preparation code in `data-raw/`, field/unit/source documentation, and
optional plain-text copies. These are sufficient building blocks here. Keep
preparation separate from installed calculations and make changes reviewable.

## Recommended direction

Use a small curated table, explicit source references, a reproducible preparation
step, a stable numeric evaluator, and a few documented selectors. Existing
`regional_curve`, `regional_curves()`, and RHG already supply the basic shape;
develop their documentation and contracts before expanding their interface.
Add stable relationship identity for source attribution and future joins, not
as the start of an enterprise data model.

Keep data updates explicit and release-based. Retain established region names,
field meanings, return classes, and downstream numeric behavior. Future spatial
lookup should return all matching curves with their source/uncertainty information.
Use standard tools for filtering, plotting, package checks, and data preparation.

These recommendations are inferred from the comparison and project needs.
They do not establish that every exemplar implements every proposed RegionalCurve
rule. None of the examples justifies a formula interpreter, automatic study
ranking, cloud service, custom result framework, or new database for the current
248 relationships.

## Relationship to the accepted defaults

- Broad attributable publication eligibility and defensible graph recovery are
  domain-specific choices, not established by these software examples.
- Restricting evaluation to supported power curves keeps the package small.
- Stable IDs help distinguish source relationships, but existing names remain
  useful display/compatibility fields; no external registry is needed.
- Numeric input/error rules should be explicit and consistent, but their exact
  semantics require project-specific decisions and downstream verification rather than
  claiming all data packages behave the same way.

See the owning [accepted recommendations](../features/curve-compilation.md#accepted-recommendations-from-the-data-package-review)
for behavioral consequences and acceptance examples.
