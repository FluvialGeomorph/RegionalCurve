# Regional-curve domain guidance

Status: Source-grounded scientific context and agent guidance accepted by the
maintainer on 2026-12-04, not a claim of novel methodology or validation of every
compiled record. Derived implementation requirements are in
[curve compilation](../features/curve-compilation.md); new proposals there remain
subject to their stated review status.

## Purpose and historical framing

RegionalCurve compiles published findings and makes them convenient to retrieve
and apply. It does not develop a new theory of channel form. Distinguish the
general hydraulic geometry of channel properties versus discharge, described
by Leopold and Maddock (1953), from regional bankfull relationships versus
drainage area. Use dated references rather than an unsupported claim that the
Dunne and Leopold publication is nearly a century old.
[Leopold and Maddock, USGS Professional Paper 252](https://pubs.usgs.gov/publication/pp252).

Dunne and Leopold's *Water in Environmental Planning* is from 1978, as recorded
in this package's bibliography and discussed by William Emmett. Emmett's
first-person historical account explains that similarly labeled eastern-US
datasets need not identify the same observations or a precise spatial region.
Use the actual study, figure, and region definition when tracing a legacy curve.
[Emmett, 2004, pp. 5–6](https://www.fs.usda.gov/biology/nsaec/assets/sn_01_04.pdf#page=5).

## Terms and scientific interpretation

| Term | Meaning for this package's documentation |
| --- | --- |
| Drainage area D | Contributing upstream watershed area; distinguish it from channel cross-sectional area. |
| Regional relationship | An empirical relationship for a study population and conditions, usually relating a bankfull dimension or discharge to D. |
| Bankfull width W | Channel width at the study's identified bankfull stage, not a floodplain width or an arbitrary mapped water width. |
| Bankfull cross-sectional area A | Flow cross-sectional area at that stage. |
| Mean bankfull depth d | A depth average as defined by the study; cross-sectional hydraulic mean depth is A/W. Do not silently substitute maximum depth or a different averaging method. |
| Bankfull discharge Q | Flow associated with the study's bankfull definition; preserve its measurement/estimation and frequency context. |
| Region | The study's geographic and population definition; it need not be an administrative polygon or disjoint from other studies. |

USGS regional-curve work relates drainage area to bankfull area, width, mean
depth, and discharge, and describes use as supporting evidence for field bankfull
identification. Applicability also depends on source selection conditions such
as land use, regulation, geology, and drainage area; geographic membership alone
is insufficient. These curves are not a sole method of bankfull estimation.
[Chaplin, 2005](https://pubs.usgs.gov/publication/sir20055147).

Bankfull recurrence is study-dependent. The Massachusetts study reports an
average of 1.53 years and median of 1.34 years across 33 sites; those summaries
are not a universal recurrence interval for every compiled curve or site.
Preserve reported recurrence information rather than assigning a default.
[Bent and Waite, 2013](https://pubs.usgs.gov/sir/2013/5155/).

## Power equations and coefficient meanings

For a supported single-predictor power relationship, write

`Y = a * D^b`, hence `log(Y) = log(a) + b * log(D)`.

In current fields, `intercept` stores the multiplicative coefficient a and
`slope` stores exponent b. The intercept of the straight line in log space is
log(a), not a. State the log base when transcribing a log-form equation. If
`log10(Y) = c + b*log10(D)`, then a = 10^c; for natural logs a = exp(c).
These are algebraic identities, not a new fitting method.

Two positive points on a straight power-law line give
`b = log(y2/y1) / log(x2/x1)` and `a = y1 / x1^b`, with x1 different from x2.
Using a = y1 is valid only when x1 = 1. Points read from a plotted regression
line reconstruct that line approximately; they do not recover sample size,
regression residuals, goodness of fit, or the observed drainage-area domain.

Units are part of the relationship. If D_new = cD*D_old and
Y_new = cY*Y_old, then a_new = cY*a_old*cD^(-b) and b is unchanged.
Renaming units without transforming inputs, outputs, and coefficients is wrong.
Retain published precision in curated values; round only for presentation.

Published models are not all simple two-coefficient curves. USGS Texas work
includes additional basin predictors and discusses retransformation bias
correction and the distinction between mean and median predictions. Reproduce
the published equation and correction convention; do not silently drop a
predictor, refit, or add/remove a bias factor to fit the current table.
[USGS SIR 2020–5086](https://pubs.usgs.gov/sir/2020/5086/sir20205086.pdf).

## Reliability, uncertainty, and comparisons

Sample size, sample distribution across drainage sizes, regional homogeneity,
and goodness of fit inform professional judgment, as confirmed by the maintainer.
Missing information is unavailable evidence, not zero quality and not proof of
reliability. Detailed methods remain in the source study.

A regression fit statistic describes the source model and data, not the chance
that a prediction is appropriate for a new site. A regression confidence band
and an individual prediction interval answer different questions; neither can
be reconstructed from R-squared alone. USGS Boston Mountains work explicitly
provides both kinds of interval. Preserve their reported meaning when exposed;
this does not require the current package to implement intervals.
[USGS SIR 2025–5083](https://pubs.usgs.gov/publication/sir20255083/full).

Separately fitted width, depth, and area regressions need not satisfy
A_predicted = W_predicted*d_predicted exactly. Do not force that identity by
overwriting published coefficients. Likewise, a good local match to a regional
curve is not the original model's goodness of fit. See the
[fluvgeo application review](fluvgeo-consumers.md) for that distinction.

## Evidence limits and agent conduct

This is a focused literature grounding, not a systematic review. USGS summaries
and indexed report passages were consulted; Emmett's historical discussion was
read in the available full text. Some USGS full-page requests failed. None of
this substitutes for consulting each original equation, table, figure, and
limitations before curating or correcting a record.

Use these established definitions and algebra to detect ambiguities. Keep
source findings, mathematical derivations, package decisions, and unresolved
interpretations distinct. Do not infer a precise region from its label, synthesize
missing study statistics, or silently repair a downstream semantic/unit mismatch.
