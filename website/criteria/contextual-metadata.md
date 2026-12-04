# Contextual metadata

**MUST** · Principle: [Semantic clarity](../principles/semantic-clarity.md) · Assess: Per release

## Requirement

Records must include, or link to, the context needed to interpret them for the declared use case.

## How to assess

Decide which context is needed. Measure how many records have it and whether the links work.

## Applies to

[Record](../objects/record.md), [Dataset](../objects/dataset.md)

Use-case dependent; N/A requires a documented rationale.

## Evidence

- List of required context fields
- completeness report
- examples of linked metadata

## Examples

!!! success "Good"

    ENA/BioSamples sample checklists require context such as organism, tissue and collection date.

!!! failure "Poor"

    Expression values come with no record of tissue, condition or protocol.

## Related standards

- [MLCommons Croissant](https://github.com/mlcommons/croissant)

## Shares evidence with

- [Completeness](../criteria/completeness.md)

