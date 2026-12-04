# Uncertainty

**MUST** · Principle: [Quality](../principles/quality.md) · Assess: Per schema change/Per release

## Requirement

Measured, predicted or disputed values must show their uncertainty or strength of evidence, where this changes how the value should be read.

## How to assess

Look at a sample of measured and predicted fields. Check that confidence scores, evidence codes or uncertainty values are present, defined and filled in.

## Applies to

[Measurement](../objects/measurement.md)

N/A for fixed administrative values with no real uncertainty.

## Evidence

- Description of how uncertainty is recorded
- definitions of evidence codes
- example records

## Examples

!!! success "Good"

    AlphaFold DB gives a per-residue confidence score (pLDDT) in every model; UniProt tags annotations with ECO evidence codes.

!!! failure "Poor"

    Predicted and measured values are in the same field with nothing to tell them apart.

## Related standards

- [W3C DQV](https://www.w3.org/TR/vocab-dqv/)

