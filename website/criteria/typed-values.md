# Typed values

**MUST** · Principle: [Machine actionability](../principles/machine-actionability.md) · Assess: Per schema change

## Requirement

Values must have stable datatypes and a structured form, so software does not have to extract them from text written for people.

## How to assess

Review the schema and a sample of records for dates, numbers, true/false values, lists, identifiers and coded values.

## Applies to

[Field](../objects/field.md)

All AI-relevant fields.

## Evidence

- Schema
- data dictionary
- results of the sample check

## Examples

!!! success "Good"

    Dates as ISO 8601 ("2026-10-09"), numbers as numbers, lists as arrays.

!!! failure "Poor"

    A free-text field like "approx. 12th Jan 2023, 3 replicates" that a program would have to parse.

## Related standards

- [W3C Data](https://www.w3.org/TR/dwbp/)

## Shares evidence with

- [Validation](../criteria/validation.md)
- [Schema conformance](../criteria/schema-conformance.md)

