# Validation

**MUST** · Principle: [Quality](../principles/quality.md) · Assess: Per release

## Requirement

Every release must be checked against a versioned set of validation rules, split into critical and non-critical rules. The rules must check that values have the declared datatypes, formats, ranges and allowed values.

## How to assess

Run the declared validator on the exact release. Record the versions of the validator, rule set and schema. Report failures by rule, field and source, and review all of them.

## Applies to

[Dataset](../objects/dataset.md), [Release](../objects/release.md)

All distributed datasets. N/A is not normally allowed.

## Evidence

- Machine-readable validation report
- list of rules
- constraint definitions
- counts of invalid values
- release manifest
- log of accepted exceptions

## Examples

!!! success "Good"

    wwPDB publishes a validation report (PDF and XML) for every PDB entry, made with a stated software version.

!!! failure "Poor"

    Checks run by hand before release, with no record of which rules were used.

## Related standards

- [W3C DQV](https://www.w3.org/TR/vocab-dqv/)
- [RDA FAIR indicators](https://www.rd-alliance.org/groups/fair-data-maturity-model-wg/outputs/fair-data-maturity-model-specification-and-guidelines/)

## Shares evidence with

- [Schema conformance](../criteria/schema-conformance.md)
- [Typed values](../criteria/typed-values.md)
- [Vocabulary use](../criteria/vocabulary-use.md)

