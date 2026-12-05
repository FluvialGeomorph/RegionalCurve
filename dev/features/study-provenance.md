# Study provenance and informed application

Status: Maintainer-confirmed information scope and missing-metadata policy, with
draft operational requirements and acceptance examples for review. Intent comes from the
maintainer's 2026-12-04 explanations; detailed interfaces are not yet accepted.

Governing purpose: [RegionalCurve purpose and requirements](../goals/project-purpose.md).

## User task and intended outcome

A fluvial geomorphologist or engineer finds, compares, or applies a compiled
regional curve. They must be able to investigate the source study's methods and
quality to inform their own decision about applicability to a site. Confidence
depends on both that study and the broader regional-curve literature.

## Confirmed information scope

The package must expose the source, sample size, goodness of fit, and drainage
area range for the compiled relationships. Users consult the original study
for detailed methods.

Maintainer-confirmed missing-metadata policy: Keep curves available when study
metadata are missing, and explicitly mark the missing attributes as unavailable.
Missing metadata alone must not exclude a curve. This policy does not authorize
inventing values or treating an unavailable statistic as evidence of quality.
Field types, interfaces, the exact missing-value representation, and fit
statistics beyond what the source reports remain to be specified.

Published regional-curve studies are eligible regardless of geography, with
North America the development focus as described in the governing purpose.

## Proposed requirements derived from confirmed intent

- A user must be able to trace a compiled relationship and the parameters used
  in an estimate to the individual study that supplied them. The exact mechanism
  for doing so through data, functions, and documentation remains to be designed.
- The package's documentation must explain that source-study quality constrains
  the strength of estimates and that users must examine the individual methods.
- Guidance must address the maintainer-identified considerations: regional
  homogeneity, sample size, distribution of samples across drainage sizes, and
  goodness of fit. The four attributes in the confirmed information scope must
  be exposed; detailed methods remain in the original study. Whether additional
  structured methods information should be curated is not yet decided.
- Guidance must place individual studies in the context of the broader
  regional-curve literature. The literature to cite and the scope of synthesis
  require review. A focused grounding is now recorded in the
  [domain guide](../architecture/regional-curve-domain.md); it is not a systematic
  review or a source audit of every compiled relationship.
- Finding a curve in the database or obtaining a numeric estimate must not be
  presented as establishing that the curve is appropriate for the user's site.
  That judgment remains the user's responsibility.

No numerical quality thresholds, automatic rankings, exclusion rules, or
site-selection algorithms are established by these draft requirements.

## Proposed acceptance examples

- Given an estimate for a selected relationship, the user can identify its source
  study and locate the methods needed to assess its applicability.
- Given a relationship whose source reports sample size, goodness of fit, and
  drainage area range, the user can retrieve those attributes and its source
  reference from the package.
- Given a compiled curve with unavailable study metadata, the curve remains
  available and each missing attribute is explicitly identified as unavailable.
  Concrete interface checks remain to be specified.
- Given two candidate relationships, guidance helps the user consider their
  study methods and quality rather than infer equal reliability from their
  common inclusion in the database.
- Given a study with a large sample, a relatively homogeneous region, broad
  sample coverage across drainage sizes, and strong fit, guidance allows those
  factors to inform judgment without claiming applicability to every site.

These examples require review and concrete source-backed cases before they
become a verification contract.

## Open questions

- Which publication types qualify, and how should studies with equations versus
  graph-only relationships be handled? Geography is not an exclusion criterion.
- What data representation and user-facing presentation should explicitly mark
  unavailable metadata? What constitutes a sufficient source reference, and
  what source identity must be established before a new curve can be admitted?
  Retaining curves with missing metadata does not by itself resolve these
  provenance requirements.
- Out-of-range calculation and downstream compatibility are owned by
  [drainage area limits and downstream outputs](drainage-area-limits.md).
  What should happen when the underlying study cannot be accessed?
- How should multiple studies or relationships for overlapping regions be
  identified in the database and calculation interfaces? Spatial lookup must
  return all matches under the
  [confirmed spatial lookup outcome](region-geometry.md).

## Existing evidence and reconciliation

`R/regional_curve.R` documents `reference`, `no_sites`, `r_squared`, and
`drainage_area_range`. The source CSV `data-raw/regional_curve_equations.csv`
has these columns. Their presence alone does not demonstrate sufficient source
traceability, complete metadata, or reliable methods information.

Implementation has not been evaluated against these draft requirements. No
package code, data, or public interfaces have been changed for this specification.
