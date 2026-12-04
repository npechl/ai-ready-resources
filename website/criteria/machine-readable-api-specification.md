# Machine-readable API specification

**MUST** · Principle: [Accessibility](../principles/accessibility.md) · Assess: Per API release

## Requirement

Production APIs must publish a versioned specification that describes requests, responses and errors. Errors must have a fixed structure, stay stable over time and be documented.

## How to assess

Check a representative set of successful and failed responses against the published specification. Cause each type of error on purpose: invalid input, missing record, unauthorised access, rate limit and temporary service failure.

## Applies to

[API](../objects/api.md)

N/A where no API is offered.

## Evidence

- OpenAPI/GraphQL/schema specification
- error schema
- list of error codes
- report of the check against the specification
- example requests

## Examples

!!! success "Good"

    An OpenAPI document lists every endpoint, parameter and response, including error responses in a fixed JSON structure (code, message, details).

!!! failure "Poor"

    The API is described only in prose on a help page, and errors come back as HTML pages.

## Related standards

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)

## Shares evidence with

- [Access controls and limits](../criteria/access-controls-and-limits.md)

