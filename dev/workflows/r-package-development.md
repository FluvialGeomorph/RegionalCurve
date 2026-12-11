# R package development

## Trigger and evidence

Read this workflow before changing R package code, dependencies, tests,
documentation, build/check tooling or development automation. Inspect the relevant
`DESCRIPTION`, `NAMESPACE`, `R/`, `tests/testthat/`, roxygen/`man/`,
`README.md` or `README.Rmd`, vignettes and pkgdown configuration.

## Establish what governs the change

Read the project purpose and owning, accepted requirements before selecting R
tools. If the spec is missing or incomplete, use `conversational-onboarding.md`
to help the expert write and review it first. Derive code, data, documentation,
and tests from the accepted spec; do not infer intended scientific behavior from
legacy code alone. A spec change requires affected implementation to catch up.

## Choose the standard facility first

Use the [rOpenSci Packaging Guide](https://devguide.ropensci.org/pkg_building.html)
and the accepted [data-package examples](../architecture/data-package-patterns.md)
as continuing references for maintaining this established R package. For a
release or material API/tooling change, check relevant current guidance and
identify useful changes in the owning documentation. Do not turn that review
into a package rename, wholesale rewrite, new infrastructure, or a requirement
to reread every guideline for each small task. Material contract changes still
need review under the project specification; an external update does not
automatically override accepted behavior.

| Task | Usual entry point |
| --- | --- |
| Load development code | `devtools::load_all()` or `pkgload::load_all()` |
| Test behavior | `devtools::test()` or `testthat::test_local()` |
| Generate function documentation | `devtools::document()` or `roxygen2::roxygenise()` |
| Build/check the package | `devtools::check()` or standard `R CMD build` / `R CMD check` |
| Build the documentation site | `pkgdown::build_site()` |

Before adding or retaining a wrapper, inspect the existing tool's supported
options. Use metadata and configuration when they meet the need. Custom code must
address a demonstrated gap; record the standard facility considered, the gap and
when the workaround can be removed in a short code comment or existing workflow.
A script's existence or successful execution is not justification for keeping it.
Keep installation and workstation setup explicit and independently usable.

## Placement and verification

- Keep installed behavior in `R/`; regression assertions and controlled fixtures
  in the standard package test workflow. Use temporary outputs and scoped cleanup.
- Evaluate explicit opt-in conditions for live integration tests. Do not use real
  analyst data as automatic fixtures. Retain separate diagnostics only where
  their inputs or execution requirements warrant it.
- `dev/` may hold necessary developer tools; it must not become a parallel test
  suite or a replacement package-management interface. Do not add frameworks or
  dependencies solely to reorganize existing scripts.
- Keep implementation, exports, help, examples and tests aligned. Run focused
  tests first, then broader checks proportionate to the change; do not rebuild
  every artifact for dev-only prose edits.

Use [specification consistency](maintain-specification-consistency.md) when an
accepted decision or source/code finding affects requirements, contracts, help,
or examples. Search affected references, consolidate current authority, and
regenerate derived documentation within the authorized scope before continuing.

## Completion

Natural-language requirements and agent instructions are behavior-defining
engineering artifacts. For their changes, review the full authority/route/action
chain and representative failure scenarios. R tests and documentation builds
check only part of that chain; report separately whether agent behavior was
actually exercised. Do not claim effective instruction behavior from structural
or prose checks alone.

Review the diff for duplicate responsibilities, implicit side effects and
superseded wrappers. Update the existing workflow to describe the current
procedure, removing conflicting instructions. Verify that the AGENTS route and
this workflow suffice to choose the normal commands without reading a dated
report. Report relevant verification and remaining exceptions in the response;
do not create a routine completion narrative. Review generated changes separately.

## Accepted release-readiness details

Status: Accepted by the maintainer on 2026-12-04, supplementing package and
downstream verification requirements. The maintainer authorized the maintenance
release preparation, date versioning, local documentation builds, and removal of
the oysteR test on 2026-12-11. This does not authorize the future scientific/data
or API enhancements described elsewhere in the specification.

- Use calendar versions `YYYY.M.D` (for example, `2026.12.11`) rather than semantic
  versions. Keep DESCRIPTION, NEWS and generated package documentation aligned.
  Describe compatibility changes explicitly in NEWS; a date does not encode them.
  Keep historical version identifiers and dated verification evidence unchanged.

- Keep package code and bundled data on one release version. Record material
  data corrections, affected relationship IDs, and changed public behavior in
  NEWS. Consumers record the package version; no second version service is needed.
- Before the first new data/API release, assign and verify persistent IDs,
  reconcile dataset help/counts with the actual data, and explicitly label
  unverified legacy ranges. Do not require recovery of every missing statistic
  or a wholesale source audit to make routine maintenance possible.
- Rebuild from the maintained preparation inputs, confirm reproducibility of
  the compiled values and ID mapping, and compare the generated text copy with
  the packaged R table. Publish honest counts of included studies/relationships
  and a brief note on known unsupported/deferred coverage; make no claim of
  complete global coverage without evidence.
- Run focused source/API tests, package tests/checks, and affected examples/docs
  under the standard R workflow. Test supported platforms through ordinary CI
  as appropriate; do not invent an additional test runner or a fixed coverage
  percentage as a scientific acceptance criterion.
- Apply the accepted [fluvgeo verification matrix](../architecture/fluvgeo-consumers.md#accepted-concrete-compatibility-evidence-for-release).
  The warning feature specifically requires actual production report/export
  qualification. A polygon-only increment also verifies spatial boundary,
  overlap, hole, multipart, CRS, and unavailable-geometry cases while leaving
  nonspatial calculation usable without geometry loading.
- State unresolved failures and the tested version/runtime in the owning
  requirement or normal release evidence. Code/data/API conformance must be
  demonstrated; accepted prose and passing structural checks alone do not
  establish release readiness. Documentation-only updates need proportional
  documentation checks and do not trigger the whole release suite.

## Coverage and dependency security

Run package tests and calculate coverage without a live vulnerability service.
The coverage workflow calculates with `covr::package_coverage()`, writes a
Cobertura report, and uploads that report once through the Codecov action.
Authenticate that upload with GitHub's short-lived OIDC identity; no stored
Codecov upload token is required. The coverage job needs `id-token: write`.
Keep third-party upload failures distinguishable from test failures and retain
test logs when the job fails. oysteR is no longer a package dependency or test.
Keep Codecov's project regression gate; add meaningful tests for uncovered
accepted behavior rather than lowering its target to hide a failing comparison.
Local covr and hosted Codecov percentages can differ; report each with its source.

Dependency vulnerability review is a separate maintenance concern, not a claim
established by passing tests. GitHub Dependabot supports GitHub Actions updates
but does not currently support R DESCRIPTION dependencies; it is not a drop-in
replacement R vulnerability audit. Any future R scanner requires review of its
coverage, service/authentication requirements and maintenance burden before
adoption. No replacement scanner or security-service account is required here.


## Specification book

The optional specification book exposes the current dev artifacts for detailed
SME review; it complements the package reference and developer articles.
Setup/build/check use the installed reproducibleai functions use_spec_book(),
build_spec_book(), and check_spec_book(). The presentation files are owned here.

Build both sites manually and locally; no GitHub workflow builds or deploys
pkgdown on pushes, pull requests or releases. Render README.md from README.Rmd
after metadata or example edits. Build the main site with pkgdown first, then rebuild the owned
docs/spec subtree with reproducibleai::build_spec_book("."). Check freshness
with reproducibleai::check_spec_book(".", strict = TRUE) after source edits.
The Specification book navbar entry points to spec/index.html. Local builds do
not publish, upgrade existing agent instructions, or change scientific behavior.
Track the reviewed generated `docs/` tree, including `docs/spec/`, on `main`.
Keep `docs/` excluded from R source builds through `.Rbuildignore` and preserve
its exact bytes through `.gitattributes`, because the book hashes its output.
Publishing is a deliberate commit/push of the prebuilt site; configure GitHub
Pages to serve branch `main`, folder `/docs`. The retired `gh-pages` branch and
pkgdown build/deployment workflow are not part of this workflow.
Keep an empty tracked `docs/.nojekyll` so Pages serves generated HTML and source
snapshots without applying Jekyll/Liquid. GitHub's Pages deployment run still
appears in Actions; it serves the committed site without running R or Quarto.

For a publishing increment: render README.md, build pkgdown, then build/check the
specification book; review the resulting pages and Git diff, commit the sources
and generated outputs, and push `main`. Verify the deployed package homepage and
`/spec/` entry point. Use meaningful test and source changes for coverage review;
generated documentation must not become package runtime data or an alternate
specification owner. Never publish temporary previews or private source material.

This repository and its book function independently of sibling checkouts/books.
Cross-repository relationships remain labeled unbundled/unassessed reference
records; no sibling build or publication order is required. Preserve drafts,
accepted scope, source authority, and known implementation gaps. Condensation
or deduplication is separate expert-reviewed maintenance.
