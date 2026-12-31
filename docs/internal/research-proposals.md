# Research Proposals

## Purpose

This internal document serves as a living research backlog for the MH370 Evidence Dependency Analysis (MEDA) project.

The inclusion of a research proposal does not imply endorsement of a hypothesis, validation of its supporting evidence or a commitment to conduct the proposed investigation.

Its purpose is to capture potential research questions, hypotheses, methodological considerations and areas of interest that may warrant further investigation.

Research proposals may be added, revised, assigned different priorities or closed as the project progresses and new information becomes available.

## Conventions

Research proposals are assigned unique identifiers using the format `RP-YYMMDD-N`, where:

- `RP` denotes Research Proposal.
- `YYMMDD` represents the date of introduction.
- `N` is a sequential number for that date, starting at 1.

Each proposal should have a matching register row, which is the
authoritative source for its priority, effort and status.

### Priority

| Priority | Classification |
| -------- | -------------- |
| P1       | Foundational   |
| P2       | High           |
| P3       | Medium         |
| P4       | Low            |
| P5       | Exploratory    |

Priorities reflect the anticipated relevance and value of an investigation to MEDA. They do not represent scientific credibility, confidence in a hypothesis or the probability of a proposed aircraft location.

### Effort

The effort classification represents the intended depth of an
investigation rather than its technical complexity or estimated duration.

| Effort | Description |
| ------ | ----------- |
| LOW    | Preliminary literature review, evidence identification and feasibility assessment. |
| MEDIUM | Structured methodological assessment, comparative analysis and selected independent calculations. |
| HIGH   | Extensive investigation, original data analysis, reproducible implementation and sensitivity analysis where feasible. |

Effort classifications may be revised as research progresses. Neither
priority nor effort constitutes a commitment to undertake or complete
an investigation.

### Status

| Status        | Description                             |
| ------------- | --------------------------------------- |
| PROPOSED      | Identified as a potential investigation |
| DISCUSSING    | Under preliminary consideration         |
| INVESTIGATING | Subject to active research              |
| REVIEWED      | Findings and limitations documented     |
| CLOSED        | Investigation concluded or discontinued |

Closed proposals may be reopened when new evidence or relevant information becomes available.

## Research Proposal Register

| ID | Research area | Priority | Effort | Status |
| -- | ------------- | -------- | ------ | ------ |
| RP-261228-1 | Anderson Java site hypothesis | P5 | LOW | PROPOSED |
| RP-261229-1 | Southwestern search corridor — Route ensemble and search coverage | P2 | HIGH | DISCUSSING |
| RP-261230-1 | Historical underwater search coverage and detection confidence | P2 | HIGH | DISCUSSING |
| RP-261231-1 | Inmarsat evidence foundations | P1 | HIGH | PROPOSED |
| RP-261231-2 | Northern flight-path reconstruction uncertainty | P2 | HIGH | PROPOSED |
| RP-261231-3 | Satellite optical observation — Candidate Suomi Light | P3 | MEDIUM | PROPOSED |
| RP-261231-4 | WSPR methodology and flight-path validation | P3 | LOW | PROPOSED |
| RP-261231-5 | Debris drift and satellite evidence integration | P1 | HIGH | PROPOSED |
| RP-261231-6 | Northern extent of the seventh arc | P2 | HIGH | PROPOSED |
| RP-261231-7 | Comparative flight-path analysis | P2 | MEDIUM | PROPOSED |
| RP-261231-8 | End-of-flight dynamics and search-width uncertainty | P2 | HIGH | PROPOSED |
| RP-261231-9 | Satellite-detected floating objects | P3 | MEDIUM | PROPOSED |
| RP-261231-10 | Radar evidence provenance and reconstruction uncertainty | P3 | MEDIUM | PROPOSED |
| RP-270101-1 | Flight simulator data — Forensic provenance and evidential relevance | P3 | MEDIUM | PROPOSED |

### RP-261228-1: Anderson Java site hypothesis

#### Research Question

To what extent is the proposed Java site supported by the available
scientific evidence?

#### Motivation

Ed Anderson proposes an alternative hypothesis based partly on the
interpretation of seismic observations.

The hypothesis warrants exploratory investigation to better understand
its supporting evidence, scientific assumptions, methodological
dependencies and compatibility with other available evidence.

#### Sources

- E. Anderson, ["A Consistent MH370 Waypoint Path to a Specific 7th Arc Location"](https://370location.org/2019/02/a-consistent-mh370-waypoint-path-to-a-specific-7th-arc-location/), 370Location.org, 23 February 2019.
- ["What Happened to MH370? The Last Night, the Evidence, the Theories"](https://mh370map.com/what-happened-to-mh370), MH370 Map, accessed 28 December 2026.

#### Dependencies

- Understanding of Inmarsat BTO and BFO measurements.
- Understanding of seismic and underwater acoustic evidence.
- Access to relevant source data and publications.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261229-1: Southwestern search corridor — Route ensemble and search coverage

#### Research Question

To what extent does the available scientific evidence support the
southwestern region of the seventh arc as a potential search area
for MH370?

In particular:

- What scientific and operational considerations account for the
  historical selection or exclusion of this region?
- How does the scientific support for this region compare with
  other proposed search areas?
- What underlying assumptions, evidence dependencies and
  uncertainties influence the candidate endpoint distribution?
- What evidence challenges this candidate area, and what operational obstacles might affect a search there?

#### Motivation

Five candidate endpoints selected from the MH370 Map route ensemble
appear to form a cluster southwest of the principal historical
underwater search areas.

The following coordinates were manually transcribed from the
interactive MH370 Map route ensemble on 29 December 2026 and
remain subject to verification against the underlying model output.

| Route ID | Latitude | Longitude |
| -------- | -------- | --------- |
| 10       | 39.59°S  | 85.38°E   |
| 16       | 39.81°S  | 85.07°E   |
| 6        | 39.92°S  | 84.62°E   |
| 20       | 40.13°S  | 84.57°E   |
| 14       | 40.31°S  | 84.03°E   |

Whether this apparent cluster is scientifically meaningful, compatible
with the available evidence or outside historical search coverage
remains to be established.

The route rankings and candidate endpoints must be independently
assessed. Agreement between models does not necessarily constitute
independent scientific corroboration.

#### Research Objectives

- Record the route IDs, ranking metric, tool settings and endpoint coordinates from a dated export or reproducible configuration.
- Determine how route scores are defined and whether they indicate relative fit or can be interpreted probabilistically.
- Independently reproduce the endpoint cluster and test its sensitivity to route-model assumptions and shared inputs.
- Compare the candidate corridor with historical underwater search coverage, including coverage confidence and gaps.
- Evaluate evidence that challenges the candidate area and identify operational obstacles to searching it.

#### Sources

- [MH370 Map flight-path article](https://mh370map.com/mh370-flight-path),
  including its description of the route ensemble, accessed 29 December 2026.
- [MH370 Map research page](https://mh370map.com/research), historical
  search coverage and endpoint comparison, accessed 29 December 2026.

#### Dependencies

- Understanding of Inmarsat BTO and BFO measurements.
- Understanding of aircraft performance and fuel constraints.
- Understanding of debris drift modelling.
- Understanding of end-of-flight scenarios and their implications
  for search width.
- Access to the route ensemble methodology and underlying data.
- Access to historical underwater search coverage data.
- Understanding of statistical inference and evidence dependencies.

#### Findings

MEDA has not independently established findings for this proposal.

The candidate endpoints, route rankings and apparent absence of
historical search coverage remain subject to independent verification.
MH370 Map's flight-path article gives an approximate fitted endpoint
range of 32.1°S to 40.1°S; the listed endpoints at 40.13°S and 40.31°S
are slightly south of that approximate limit and require checking.

#### Resolution

Pending investigation.

### RP-261230-1: Historical underwater search coverage and detection confidence

#### Research Question

How should unsuccessful underwater searches update the probability
that MH370 wreckage lies within previously surveyed areas?

In particular, how do mapped coverage, seabed terrain, survey geometry,
sensor performance, target characteristics, data quality and shared
limitations between surveys affect the probability that wreckage would
have been detected?

#### Motivation

Historical underwater searches constitute an important source of
evidence when evaluating proposed MH370 wreckage locations.

However, mapped or nominal survey coverage does not by itself establish
the probability that a wreckage target would have been detected
throughout an area.

Detection may vary with seabed terrain, sonar shadows, survey geometry,
sensor performance, target properties and data quality. The effect of
an unsuccessful search therefore depends on the evidence available about
those conditions and the area actually observed.

Repeated surveys may share methods, data or environmental blind spots.
Their non-detections should not automatically be treated as independent
evidence that a target is absent.

Understanding these considerations is important when comparing
previously surveyed areas with alternative candidate search areas.

#### Research Objectives

- Establish the provenance, resolution and limitations of available
  historical survey footprints and coverage data.
- Distinguish geometric coverage from the conditional probability of
  detecting a wreckage target within each surveyed area.
- Identify how terrain, survey geometry, sensor performance, target
  properties and data quality inform detection assumptions.
- Assess whether repeated surveys share inputs or limitations, and how
  those dependencies affect the combined evidential weight of
  non-detections.
- Test how plausible detection assumptions change comparisons between
  previously surveyed areas and alternative candidate search areas.

#### Sources

- Australian Transport Safety Bureau, [*The Operational Search for
  MH370*](https://www.atsb.gov.au/sites/default/files/media/5773565/operational-search-for-mh370_final_3oct2017.pdf),
  final report, 3 October 2017.
- Australian Transport Safety Bureau, [*MH370 – First Principles
  Review*](https://www.atsb.gov.au/sites/default/files/media/5772107/ae2014054_final-first-principles-report.pdf),
  20 December 2016.
- [MH370 Map research page](https://mh370map.com/research), including
  its searched-area layers and model assumptions; accessed
  30 December 2026. Treat this as a secondary, model-based resource
  whose inputs and assumptions require independent assessment.

#### Dependencies

- Access to historical underwater search coverage data.
- Understanding of sonar technology and survey methodology.
- Understanding of seabed terrain and target detection limitations.
- Understanding of aircraft wreckage characteristics.
- Understanding of Bayesian inference and evidence dependencies.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.
### RP-261231-1: Inmarsat evidence foundations

#### Research Question

What constraints on aircraft position and motion can be established
from publicly available Inmarsat satellite communications measurements,
independently of subsequent flight-path modelling assumptions?

#### Motivation

Satellite communications data underpin much published research
concerning MH370. Understanding the measurements and their
interpretation is necessary to assess subsequent analyses.

#### Research Objectives

- Catalogue publicly available BTO and BFO measurements and document
  their provenance.
- Explain the physical basis of the timing and frequency measurements,
  distinguishing observations from calibration parameters, derived
  values and model estimates.
- Assess measurement uncertainties and modelling assumptions.
- Reproduce selected foundational calculations where sufficient data
  are available.
- Identify which constraints follow from the measurements and which
  depend on additional assumptions.

#### Preliminary Sources

- Ashton et al., *The Search for MH370*.
- DST Group, *Bayesian Methods in the Search for MH370*.
- Malaysian Safety Investigation Report, 2018.

#### Dependencies

Foundational investigation. No dependency on a preferred flight-path
or search-area hypothesis.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261231-2: Northern flight-path reconstruction uncertainty

#### Research Question

How strongly do available observations constrain published
reconstructions of MH370's northern flight path, and how does
uncertainty in those reconstructions affect subsequent location
estimates?

#### Motivation

Published reconstructions differ in their treatment of the southward
turn and navigation assumptions. These differences may contribute to
geographical uncertainty in later location estimates.

#### Research Objectives

- Examine the provenance and assumptions of published reconstructions,
  including relevant historical navigation data and aircraft
  performance constraints.
- Assess their compatibility with available radar and satellite
  communications evidence.
- Test how reconstruction and modelling uncertainty affects
  geographical conclusions.
- Assess whether published route rankings support probabilistic
  interpretations.

#### Dependencies

- RP-261231-1 — Inmarsat evidence foundations.
- RP-261231-10 — Radar evidence provenance and reconstruction
  uncertainty (investigate first despite its P3 priority).

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261231-3: Satellite optical observation — Candidate Suomi Light

#### Research Question

What can be established from the Candidate Suomi Light observation,
and to what extent could it provide independent geographical
constraints concerning MH370?

#### Motivation

A point of light in Suomi NPP satellite imagery has been proposed as a
possible observation of MH370. Its interpretation may depend on
flight-path models and assumptions about the source of the light.

#### Research Objectives

- Examine the original imagery, sensor characteristics and published
  detection and attribution methods.
- Assess alternative sources of illumination and the statistical
  significance of the observation.
- Review assumptions about aircraft exterior lighting and reported
  potential visual encounters.
- Separate recorded observations from interpretations that depend on
  existing flight-path models.
- Assess any geographical constraints if attribution is justified.

#### Preliminary Sources

- Ulich and Bodin, *Technical Analysis of the Candidate Suomi Light*,
  17 December 2026.
- Relevant published analyses by Marchand and Blelly.

#### Dependencies

- RP-261231-1 — Inmarsat evidence foundations.
- RP-261231-2 — Northern flight-path reconstruction uncertainty.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261231-4: WSPR methodology and flight-path validation

#### Research Question

To what extent can historical WSPR observations support independently
validated aircraft tracking, and how compatible are published
WSPR-based flight-path reconstructions with other available evidence?

#### Motivation

WSPR-based research has proposed flight-path reconstructions that
differ from other published models. The methodology and resulting
reconstructions warrant assessment.

#### Research Objectives

- Review the physical basis of WSPR-based aircraft detection and
  published methods, validation experiments and technical criticisms.
- Assess the feasibility of blinded validation against known
  historical aircraft trajectories.
- Examine uncertainty, false-positive rates and potential selection
  effects.
- Assess the complexity and physical consistency of published
  reconstructions.
- Identify dependencies on satellite data, performance models and
  earlier research.

#### Preliminary Sources

- Godfrey, Coetzee and Maskell, *MH370 Flight Path Analysis*,
  31 August 2023.
- Subsequent methodological publications and technical responses
  concerning WSPR-based aircraft tracking.

#### Dependencies

- RP-261231-1 — Inmarsat evidence foundations.
- RP-261231-7 — Comparative flight-path analysis.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

A preliminary methodological and feasibility assessment will determine
whether further investigation is warranted.

### RP-261231-5: Debris drift and satellite evidence integration

#### Research Question

How can satellite communications and oceanographic debris drift
evidence be evaluated and combined while accounting for uncertainty,
assumptions and dependencies?

#### Motivation

Satellite communications analysis and debris drift modelling provide
different geographical constraints on MH370's possible location.
Published analyses may disagree, while apparent agreement may depend
on shared assumptions or previously proposed search regions.

#### Research Objectives

- Examine the provenance and uncertainty of debris observations and
  satellite communications measurements.
- Review published drift studies, their validation methods and the
  effects of debris properties, currents, waves, winds and discovery
  processes on location estimates.
- Compare geographical agreement and disagreement between drift and
  satellite-based analyses.
- Examine drift estimates published or reported by Professor Charitha
  Pattiaratchi and the University of Western Australia as a case study.
- Identify shared assumptions and evidence dependencies.
- Assess methods for combining geographical constraints without
  double-counting evidence.

#### Preliminary Sources

- CSIRO, *The Search for MH370 and Ocean Surface Drift*, Parts I–IV.
- ATSB, *MH370 — First Principles Review*.
- Relevant University of Western Australia drift research.
- Published Inmarsat and DST Group analyses.

#### Dependencies

- RP-261231-1 — Inmarsat evidence foundations.
- RP-261230-1 — Historical underwater search coverage and detection
  confidence, where search non-detections are used.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261231-6: Northern extent of the seventh arc

#### Research Question

What evidence and modelling assumptions constrain the northern extent
of plausible search locations along the seventh arc?

#### Motivation

Historical search-area definitions have changed as evidence and
analyses have developed. Understanding why northern regions received
lower priority may clarify geographical constraints and remaining
uncertainty.

#### Research Objectives

- Review historical definitions of the seventh arc and associated
  search regions, including the evidence and assumptions behind their
  prioritisation or exclusion.
- Assess published flight-path models, debris drift analyses and
  historical surface-search evidence relevant to northern regions.
- Test how geographical exclusions depend on underlying assumptions.
- Distinguish regions that are physically incompatible, statistically
  disfavoured or insufficiently investigated.

#### Dependencies

- RP-261231-1 — Inmarsat evidence foundations.
- RP-261231-5 — Debris drift and satellite evidence integration.
- RP-261230-1 — Historical underwater search coverage and detection
  confidence.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261231-7: Comparative flight-path analysis

#### Research Question

What differences in evidence, modelling assumptions and statistical
interpretation explain geographical discrepancies between published
MH370 flight-path and location estimates?

#### Motivation

Published analyses propose substantially different geographical
regions despite relying, in part, on the same satellite
communications measurements. Explaining these differences is central
to MEDA's research objectives.

#### Research Objectives

- Compare the DST Group Bayesian analysis with the 2020 Ulich,
  Godfrey, Iannello and Banks analysis.
- Examine selected candidate flight paths and research by Marchand
  and Blelly.
- Record the provenance and version of each model.
- Distinguish best-fitting trajectories, probability distributions,
  estimated airborne positions, predicted impact locations and
  recommended search regions.
- Compare assumptions, measurement residuals, uncertainty estimates
  and validation methods, and identify shared data and dependencies.
- Assess whether methodological differences explain the geographical
  discrepancies.

#### Dependencies

- RP-261231-1 — Inmarsat evidence foundations.
- RP-261231-2 — Northern flight-path reconstruction uncertainty.
- RP-261231-5 — Debris drift and satellite evidence integration,
  where applicable.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261231-8: End-of-flight dynamics and search-width uncertainty

#### Research Question

What evidence constrains MH370's possible end-of-flight dynamics and
the distance between the seventh arc and the possible location of the
main wreckage?

#### Motivation

End-of-flight models imply different widths and geographical
distributions for potential underwater search areas. Uncertainty in
these models may affect conclusions drawn from historical searches.

#### Research Objectives

- Review interpretations of the final satellite communications
  observations and relevant aircraft performance and simulator
  studies.
- Assess recovered-debris evidence relevant to aircraft configuration
  and impact conditions.
- Compare published glide and high-energy descent models.
- Distinguish inferred vertical motion, impact conditions and final
  wreckage location.
- Assess geographical implications of model uncertainty and its effect
  on interpreting historical underwater search coverage.

#### Dependencies

- RP-261231-1 — Inmarsat evidence foundations.
- RP-261230-1 — Historical underwater search coverage and detection
  confidence.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261231-9: Satellite-detected floating objects

#### Research Question

What evidential significance can reasonably be attributed to floating
objects detected in satellite imagery during or following the search
for MH370?

#### Motivation

Satellite imagery acquired during the search contains objects
classified as potentially or probably man-made. Their origin and
relationship to MH370 remain uncertain and may depend on image
resolution, classification methods and drift modelling.

#### Research Objectives

- Catalogue relevant imagery observations, including the Pléiades
  object PHR3-7, and assess image resolution, classification and
  identification uncertainty.
- Investigate alternative sources and any later identification or
  exclusion of observed objects.
- Review associated drift estimates and possible explanations for
  subsequent non-detection, including dispersion, degradation or
  sinking.
- Assess whether these observations provide meaningful independent
  geographical constraints on MH370.

#### Preliminary Sources

- Geoscience Australia, satellite imagery analysis published by the
  ATSB.
- CSIRO, *The Search for MH370 and Ocean Surface Drift*, Part III.

#### Dependencies

- RP-261231-5 — Debris drift and satellite evidence integration.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-261231-10: Radar evidence provenance and reconstruction uncertainty

#### Research Question

What constraints can reliably be established from publicly available
radar observations concerning MH370, and how do processing and
reconstruction uncertainties affect their interpretation?

#### Motivation

Radar observations inform published flight-path reconstructions.
Presentations of radar evidence may include original measurements,
digitised records, interpolations and derived estimates, which need to
be distinguished.

#### Research Objectives

- Identify public radar datasets and document their provenance.
- Distinguish original observations from processed, interpolated and
  reconstructed data.
- Examine available metadata on measurement accuracy, coverage and
  uncertainty, and compare independently published representations.
- Establish which reconstructed quantities the available data support
  and assess the effects of radar uncertainty on geographical analyses.

#### Preliminary Sources

- Malaysian Safety Investigation Report, 2018.
- Relevant ATSB and DST Group publications.
- Public radar datasets, subject to provenance and licensing
  verification.

#### Dependencies

No dependency on a preferred flight-path hypothesis.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.

### RP-270101-1: Flight simulator data — Forensic provenance and evidential relevance

#### Research Question

What can reliably be established from recovered home flight simulator
data, and to what extent can these digital artefacts provide
scientifically defensible information relevant to the investigation
of MH370?

#### Motivation

Digital material recovered from the pilot-in-command's home flight
simulator has been examined by official investigators and discussed
by independent researchers. Published assessments differ in
presentation and interpretation, so the material's provenance,
completeness and limitations need to be established before assessing
its evidential significance.

#### Research Objectives

- Catalogue public forensic reports, recovered datasets and relevant
  publications, documenting the material's provenance and examination
  history.
- Investigate relevant simulator software, file formats and parameter
  meanings.
- Distinguish recovered artefacts from extracted simulator states,
  derived values and reconstructed trajectories.
- Examine uncertainty about the chronology and relationships between
  recovered simulator states.
- Compare the Malaysian authorities' and ATSB's findings and
  investigative objectives.
- Assess whether published interpretations can be reproduced and what
  evidential relevance the data have alongside independently
  established evidence concerning MH370.

#### Preliminary Sources

- Ministry of Transport Malaysia, *MH370 Safety Investigation Report*,
  2018, Section 1.5, page 27.
- Australian Transport Safety Bureau, *The Operational Search for
  MH370*, 2017, page 98.
- Relevant digital forensic reports and simulator documentation,
  subject to availability and provenance verification.

#### Dependencies

- RP-261231-1 — Inmarsat evidence foundations.
- RP-261231-7 — Comparative flight-path analysis, where applicable.

#### Findings

MEDA has not independently established findings for this proposal.

#### Resolution

Pending investigation.
