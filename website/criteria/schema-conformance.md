# Schema conformance

**MUST** · Principle: [Machine actionability](../principles/machine-actionability.md) · Assess: Per release

## Requirement

Outputs meant to be read by software must follow a published, versioned schema.

## How to assess

Check complete files, or a sample of API responses large enough to be meaningful, against the declared schema.

## Applies to

[File](../objects/file.md), [API payload](../objects/api-payload.md)

All machine-consumable outputs.

## Evidence

- Schema URI/version
- validation report
- typical examples of valid and invalid output

## Examples

!!! success "Good"

    mmCIF files are checked against the PDBx/mmCIF dictionary before release.

!!! failure "Poor"

    JSON outputs whose structure changes between records with no schema to validate against.

## Related standards

- [MLCommons Croissant](https://github.com/mlcommons/croissant)

## Shares evidence with

- [Validation](../criteria/validation.md)
- [Typed values](../criteria/typed-values.md)

