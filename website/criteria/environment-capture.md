# Environment capture

**MUST** · Principle: [Infrastructure](../principles/infrastructure.md) · Assess: Per release

## Requirement

For production processing, the software versions, reference datasets and settings used must be recorded.

## How to assess

Rebuild one typical processing step using only the recorded environment and reference data.

## Applies to

[Runtime / dependencies](../objects/runtime-dependencies.md)

All computed/processed resources.

## Evidence

- Container digest/lockfile
- configuration files
- reference-data versions
- hardware notes where they affect results

## Examples

!!! success "Good"

    Each step runs in a container identified by digest (e.g. a BioContainers image), with reference-data versions in a lockfile.

!!! failure "Poor"

    "It works on our cluster", with no record of tool versions.

## Shares evidence with

- [Reproduction test](../criteria/reproduction-test.md)

