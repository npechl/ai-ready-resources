# Missing and null semantics

**MUST** · Principle: [Semantic clarity](../principles/semantic-clarity.md) · Assess: Per schema change

## Requirement

Where it changes how the data should be read, it must be possible to tell apart values that are missing, unknown, not applicable, withheld or a real zero.

## How to assess

Check the schema and a sample of records for each allowed kind of missing value.

## Applies to

[Field](../objects/field.md)

All fields that can be empty or use placeholder values.

## Evidence

- Policy for missing values
- schema rules
- examples
- validation rules

## Examples

!!! success "Good"

    Different codes for "not measured", "not applicable", "withheld" and a real 0.

!!! failure "Poor"

    Blank, "NA", "-" and 0 all used to mean "no value".

