# Source attribution

**MUST** · Principle: [Provenance](../principles/provenance.md) · Assess: Per release

## Requirement

Every imported value or claim must record where it came from, as precisely as is practical.

## How to assess

Take sample records from each type of source. Trace each value back to its source record, publication or submission.

## Applies to

[Record](../objects/record.md), [Assertion](../objects/assertion.md)

All data not created by the resource itself, and all claims supported by outside sources.

## Evidence

- Source fields
- accession/citation
- import manifest
- results of tracing a sample

## Examples

!!! success "Good"

    GO annotation files record who made each annotation (assigned_by) and the supporting reference.

!!! failure "Poor"

    Imported values have no record of which source they came from.

## Related standards

- [W3C PROV-O](https://www.w3.org/TR/prov-o/)

