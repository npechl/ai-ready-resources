# Reproduction test

**MUST** · Principle: [Infrastructure](../principles/infrastructure.md) · Assess: At least annually and after major pipeline change

## Requirement

A typical production processing step must be re-run at least once a year and after major pipeline changes, and its output compared with the published output within agreed tolerances.

## How to assess

Re-run the step from the stored inputs on a clean setup. Compare the outputs for meaning, and byte by byte where the process should give identical results.

## Applies to

[Pipeline / workflow](../objects/pipeline-workflow.md), [Output](../objects/output.md)

All derived/processed resources.

## Evidence

- Description of how the test is done
- run logs
- report of differences
- reason for the chosen tolerances

## Examples

!!! success "Good"

    Once a year, a step from a past release is re-run from stored inputs on a clean setup and the outputs are compared with the published ones.

!!! failure "Poor"

    The pipeline has never been re-run since it was written.

## Related standards

- [RO-Crate](https://www.researchobject.org/ro-crate/)

## Shares evidence with

- [Environment capture](../criteria/environment-capture.md)

