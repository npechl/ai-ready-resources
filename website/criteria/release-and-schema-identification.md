# Release and schema identification

**MUST** · Principle: [Machine actionability](../principles/machine-actionability.md) · Assess: Per release

## Requirement

Software using the data must be able to tell which release and which schema version it received.

## How to assess

Check manifests, HTTP headers and response content for release and schema versions, and follow any linked metadata.

## Applies to

[File](../objects/file.md), [API payload](../objects/api-payload.md)

All downloads and API responses, either directly or through linked metadata.

## Evidence

- Version fields/headers
- release manifest
- metadata record

## Examples

!!! success "Good"

    UniProt REST responses carry release headers (X-UniProt-Release), and AlphaFold DB file names include the model version.

!!! failure "Poor"

    The release is only shown in the website footer.

## Related standards

- [RDA FAIR indicators](https://www.rd-alliance.org/groups/fair-data-maturity-model-wg/outputs/fair-data-maturity-model-specification-and-guidelines/)
- [MLCommons Croissant](https://github.com/mlcommons/croissant)

