# Change and deprecation policy

**MUST** · Principle: [Documentation](../principles/documentation.md) · Assess: Per change and annually

## Requirement

Changes that break existing use, and the retirement of features, must follow a published process with advance notice and guidance on how to switch.

## How to assess

Review the policy. Check a sample of past breaking changes: was notice given, was the old version supported for the promised time, and was a migration guide published?

## Applies to

[Schema](../objects/schema.md), [API](../objects/api.md)

All evolving schemas, formats and APIs.

## Evidence

- Versioning policy
- deprecation notices
- migration guides
- compatibility tests

## Examples

!!! success "Good"

    A breaking API change is announced 6 months ahead, both versions run in parallel, and a migration guide is published.

!!! failure "Poor"

    A field is renamed overnight and downstream pipelines fail.

## Related standards

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)

## Shares evidence with

- [Version and change history](../criteria/version-and-change-history.md)
- [Documentation versioning](../criteria/documentation-versioning.md)

