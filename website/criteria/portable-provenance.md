# Portable provenance

**SHOULD** · Principle: [Provenance](../principles/provenance.md) · Assess: Per export/schema change

## Requirement

Bulk downloads and APIs should keep provenance, or link to it, rather than dropping it when data is converted to another format.

## How to assess

Compare the provenance held internally or at the source with what each download format and API actually includes.

## Applies to

[Export](../objects/export.md), [API](../objects/api.md)

N/A where source records hold no provenance beyond the release itself.

## Evidence

- Table mapping provenance fields across formats
- export tests
- examples of provenance in each format

## Examples

!!! success "Good"

    Evidence codes and source references appear in both the API JSON and the flat-file downloads.

!!! failure "Poor"

    The TSV export drops the evidence column.

## Related standards

- [W3C PROV-O](https://www.w3.org/TR/prov-o/)
- [RO-Crate](https://www.researchobject.org/ro-crate/)

