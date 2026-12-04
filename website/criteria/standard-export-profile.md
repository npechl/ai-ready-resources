# Standard export profile

**SHOULD** · Principle: [Semantic interoperability](../principles/semantic-interoperability.md) · Assess: Annually, and per major schema change

## Requirement

Where a relevant community standard exists, the resource should provide data in that standard, or a documented mapping to it, and describe how closely it follows it.

## How to assess

Identify the relevant standards. Run any available validators. Document where the resource differs from or extends the standard.

## Applies to

[Resource](../objects/resource.md), [Export](../objects/export.md)

N/A when no relevant standard exists. The search and the decision must be recorded.

## Evidence

- Description of how the standard is implemented
- validator output
- document listing mappings and differences

## Examples

!!! success "Good"

    ENA distributes sequences in INSDC formats shared with GenBank and DDBJ.

!!! failure "Poor"

    A resource uses its own custom format although a community standard covers the same data.

## Related standards

- [MLCommons Croissant](https://github.com/mlcommons/croissant)

