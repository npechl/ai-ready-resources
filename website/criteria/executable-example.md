# Executable example

**MUST** · Principle: [Documentation](../principles/documentation.md) · Assess: Per release/interface change

## Requirement

Documentation must include a small working example for each main access route. At least one example must show the whole automated process: finding the data, downloading it, validating it and recording its version.

## How to assess

Run each example on a clean, supported setup using the current release. It must work without any manual steps that are not documented.

## Applies to

[Resource](../objects/resource.md), [Interface / access route](../objects/interface-access-route.md)

All main supported access routes. The end-to-end example may use bulk files instead of an API.

## Evidence

- Versioned examples
- dependency/environment notes
- execution logs

## Examples

!!! success "Good"

    A notebook in the docs repository finds, downloads and validates a dataset and records its release, and it runs automatically on each release.

!!! failure "Poor"

    A code snippet in the docs no longer works with the current API.

## Related standards

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [RO-Crate](https://www.researchobject.org/ro-crate/)

