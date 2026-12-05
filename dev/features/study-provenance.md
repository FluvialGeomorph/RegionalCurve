# Study provenance and informed application

Status: Requirements and acceptance examples accepted by the maintainer on
2026-12-04. Field and calculation interfaces are defined by the linked accepted
contracts. Source-backed verification and methods metadata beyond the agreed
information scope remain open; approval does not imply implementation conformance.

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
Typed NA in data and "Unavailable" in user-facing summaries are accepted.
The accepted additive field layout is in the
[metadata contract](../schemas/curve-metadata.md); unspecified interfaces and
fit statistics beyond what the source reports remain open.

Published regional-curve studies are eligible regardless of geography, with
North America the development focus as described in the governing purpose.

## Accepted requirements derived from confirmed intent

- A user must be able to trace a compiled relationship and the parameters used
  in an estimate to the individual study that supplied them. The accepted metadata
  and calculation interfaces provide IDs and source fields for that purpose.
- The package's documentation must explain that source-study quality constrains
  the strength of estimates and that users must examine the individual methods.
- Guidance must address the maintainer-identified considerations: regional
  homogeneity, sample size, distribution of samples across drainage sizes, and
  goodness of fit. The four attributes in the confirmed information scope must
  be exposed; detailed methods remain in the original study. Whether additional
  structured methods information should be curated is not yet decided.
- Guidance must place individual studies in the context of the broader
  regional-curve literature. Further literature coverage remains open. The
  accepted focused grounding is recorded in the
  [domain guide](../architecture/regional-curve-domain.md); it is not a systematic
  review or a source audit of every compiled relationship.
- Finding a curve in the database or obtaining a numeric estimate must not be
  presented as establishing that the curve is appropriate for the user's site.
  That judgment remains the user's responsibility.

No numerical quality thresholds, automatic rankings, exclusion rules, or
site-selection algorithms are established by these requirements.

## Acceptance examples (accepted)

- Given an estimate for a selected relationship, the user can identify its source
  study and locate the methods needed to assess its applicability.
- Given a relationship whose source reports sample size, goodness of fit, and
  drainage area range, the user can retrieve those attributes and its source
  reference from the package.
- Given a compiled curve with unavailable study metadata, the curve remains
  available and each missing attribute is explicitly identified as unavailable.
  Use the accepted field types and selector/calculation semantics; choose
  source-backed fixtures and concrete test assertions for the implementation increment.
- Given two candidate relationships, guidance helps the user consider their
  study methods and quality rather than infer equal reliability from their
  common inclusion in the database.
- Given a study with a large sample, a relatively homogeneous region, broad
  sample coverage across drainage sizes, and strong fit, guidance allows those
  factors to inform judgment without claiming applicability to every site.

These examples require source-backed fixtures and verification against the
accepted metadata and calculation contracts before delivery.

## Related decisions and remaining evidence

- Publication eligibility, graph-only/unsupported forms, relationship identity,
  and typed missing values are resolved by the
  [accepted defaults](curve-compilation.md#accepted-defaults).
  The additive field layout is also accepted in the
  [metadata contract](../schemas/curve-metadata.md).
- Out-of-range calculation and downstream compatibility are owned by
  [drainage area limits and downstream outputs](drainage-area-limits.md).
  For new records the curator must inspect the relevant source content under
  accepted eligibility rules; missing metadata does not automatically remove
  an existing curve. Exact review and recovery of individual legacy gaps remains.
- Relationship IDs and qualified labels resolve overlapping study identity at
  the policy level. Lookup-by-ID is defined in the accepted
  [calculation interface](../schemas/calculation-interface.md). Spatial
  lookup must return all matches under the
  [confirmed spatial lookup outcome](region-geometry.md).

## Existing evidence and reconciliation

`R/regional_curve.R` documents `reference`, `no_sites`, `r_squared`, and
`drainage_area_range`. The source CSV `data-raw/regional_curve_equations.csv`
has these columns. Their presence alone does not demonstrate sufficient source
traceability, complete metadata, or reliable methods information.

Implementation has not been evaluated against these accepted requirements. No
package code, data, or public interfaces have been changed for this specification.
