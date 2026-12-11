# RegionalCurve 2026.12.11

## Maintenance and documentation

* Adopt date-based package versions (`YYYY.M.D`) in place of semantic versions.
* Add the reviewed project specification and local specification book, with
  framework updates that preserve RegionalCurve's scientific requirements.
* Build pkgdown and the specification book manually and locally; remove the
  automatic GitHub pkgdown build/deployment workflow. Existing published pages
  remain available; local rebuilds do not publish them.
* Remove oysteR from package dependencies and unit tests. Its external-service
  authentication failure prevented otherwise passing tests from reporting coverage.
* Calculate coverage locally in the CI job and upload the Cobertura report once
  through the current Codecov action using GitHub OIDC authentication, without a
  stored upload token; update checkout and artifact actions.
* Refresh the README, package site and specification book for this release.
* Correct malformed function-family markup in the generated help pages.

This maintenance release does not change published curve coefficients, data,
calculation behavior or public interfaces. Accepted future requirements, including
the recorded Bieger unit concern, remain unimplemented or unverified as documented
in their specification owners.

# RegionalCurve v0.1.7 (Release date: 2025-02-05)

## Major Changes
* None

## Bug Fixes
* Fixed broken tests. 


# RegionalCurve v0.1.6 (Release date: 2023-09-07)

## Major Changes
* Upgraded the RHG function to handle vectorized inputs and produce vectorized outputs.
* Added several new graphing functions for comparing regional curves and described them in a new vignette.
* Added a new function to calculate the hydraulic dimensions for each region at the min and max drainage areas covered by each study. This data frame is required to describe and compare regional curves.
* Added package security checks using the R package `oysteR`.

## Bug Fixes
* None



# RegionalCurve v0.1.5 (Release date: 2023-02-24)

## Major Changes
* Added the KY Bluegrass regional curves.

## Bug Fixes
* None
