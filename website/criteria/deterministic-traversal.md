# Deterministic traversal

**MUST** · Principle: [Machine actionability](../principles/machine-actionability.md) · Assess: Per API release

## Requirement

Paging, filtering and sorting must always give the same results for the same request, and must be documented, so software can reliably go through all records.

## How to assess

Download the full result set several times. Check the first and last pages, the default sort order, what happens when data changes during the download, and how cursors behave.

## Applies to

[API](../objects/api.md)

N/A for static files that are not split into pages.

## Evidence

- API documentation
- automated download test
- report of duplicated or missing records

## Examples

!!! success "Good"

    The UniProt REST API pages results with a cursor in the Link: rel="next" header, so a full download returns each record exactly once.

!!! failure "Poor"

    Offset-based pages shift when entries are added during the download, so records are skipped or repeated.

## Related standards

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)

