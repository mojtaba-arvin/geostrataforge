# Product scope and boundaries

## Scope statement

GeoStrataForge focuses on mineral-exploration intelligence that integrates geological, geophysical, drilling, satellite, and remote-sensing evidence to identify subsurface patterns, model prospectivity and uncertainty, and prioritize targets for expert review and field validation.

The scope below describes capability areas and product requirements to validate. It is not an architecture or implementation decision.

## Included capability areas

### Geoscience evidence

- Work with authorized geological, geophysical, drilling, satellite, and remote-sensing datasets.
- Preserve source provenance and permitted-use constraints.
- Represent coverage, resolution, acquisition time, and relevant limitations.
- Distinguish direct observations from derived or interpreted evidence.

### Spatial and temporal context

- Preserve coordinate reference system information.
- Make units, acquisition times, and relevant transformations traceable.
- Identify missing, malformed, stale, or incompatible inputs.
- Avoid combining layers without recording the assumptions needed to interpret them.

### Prospectivity analysis

- Analyze individual and combined evidence layers for subsurface patterns.
- Produce prospectivity hypotheses with explicit uncertainty.
- Show which evidence layers contribute to an output.
- Distinguish model-derived indicators from geological conclusions.

### Target prioritization and validation

- Organize candidate areas for expert review.
- Support prioritization for further field investigation.
- Compare hypotheses with appropriate historical drilling outcomes and known evidence where permitted.
- Preserve qualified geologist review and field validation as explicit steps.

## Explicit exclusions and boundaries

- **Confirmed deposits:** a prospectivity hypothesis is not proof of a mineral deposit.
- **Autonomous exploration decisions:** model outputs do not authorize drilling, land acquisition, or exploration expenditure.
- **Replacement of experts:** the product does not replace qualified geologists, field teams, or formal technical assessment.
- **Unsupported accuracy claims:** no validated model performance, calibration, discovery rate, or exploration improvement is claimed.
- **Unlicensed data:** datasets must not be ingested or used without verified rights and permitted use.
- **Untraceable outputs:** prospectivity outputs should not be treated as reliable when source provenance or material transformations cannot be understood.

## Data rights, provenance, and quality requirements to validate

- Licensing and permitted use for every dataset.
- Source identity, acquisition time, coordinate reference systems, units, and transformations.
- Source hashes or equivalent integrity evidence where appropriate.
- Spatial coverage, resolution, missing data, and quality limitations.
- Authorization, customer-data separation, retention, and deletion.
- Reproducibility of transformations and the evidence layers contributing to each output.

These are product requirements to investigate, not claims that a particular control or compliance posture has already been implemented.

## Evaluation and uncertainty requirements

- Validate against suitable known deposits and historical drilling outcomes where data rights permit.
- Obtain qualified geologist review of representative cases.
- Report calibration, uncertainty, and limitations rather than only a ranked target list.
- Record false positives, missed targets, and disagreement among reviewers.
- Ensure that missing, stale, malformed, or unauthorized inputs fail explicitly and do not produce fabricated evidence or prospectivity scores.

## Open boundaries

The initial geological setting, mineral types, geography, dataset availability, user segment, evaluation methodology, and commercial model remain unresolved. They should be narrowed through direct discovery rather than assumed in product documentation.
