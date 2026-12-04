# Version-controlled pipelines

**MUST** · Principle: [Infrastructure](../principles/infrastructure.md) · Assess: Per release

## Requirement

Production data processing must be done by code or workflows kept under version control.

## How to assess

For a sample of outputs, trace each processing step back to a commit/tag in a repository and its workflow definition.

## Applies to

[Pipeline / workflow](../objects/pipeline-workflow.md)

All resources that process or derive data. N/A only for resources that distribute deposits unchanged.

## Evidence

- Repository/tag
- workflow files
- build/release record
- record of change reviews

## Examples

!!! success "Good"

    Processing runs from a tagged release of a Nextflow/nf-core pipeline in Git, and the tag is recorded in the release notes.

!!! failure "Poor"

    Scripts live on one person's laptop and are edited between releases.

