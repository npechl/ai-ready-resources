# Bulk retrieval and integrity

**MUST** · Principle: [Accessibility](../principles/accessibility.md) · Assess: Per release

## Requirement

Bulk downloads must let users retrieve the complete release and check that the files arrived intact.

## How to assess

Download a release on a clean machine. Compare the file list, file sizes and checksums with the release manifest/metadata.

## Applies to

[File](../objects/file.md), [Release](../objects/release.md)

N/A where bulk download is not allowed for a valid reason and this is documented.

## Evidence

- Download instructions
- manifest
- checksums
- test log
- README file

## Examples

!!! success "Good"

    ENA file reports list an MD5 checksum for each read file.

!!! failure "Poor"

    A download page with no file list or checksums, where a half-downloaded file looks complete.

## Related standards

- [RDA FAIR indicators](https://www.rd-alliance.org/groups/fair-data-maturity-model-wg/outputs/fair-data-maturity-model-specification-and-guidelines/)

