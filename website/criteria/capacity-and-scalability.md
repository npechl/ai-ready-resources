# Capacity and scalability

**SHOULD** · Principle: [Infrastructure](../principles/infrastructure.md) · Assess: At least annually

## Requirement

Capacity limits and how the system copes with growth should be measured against the expected data volume and automated use.

## How to assess

Run or review load tests based on stated assumptions about data volume and parallel users. Look for bottlenecks and spare capacity.

## Applies to

[Service](../objects/service.md), [Pipeline / workflow](../objects/pipeline-workflow.md)

N/A for small static resources with no material scaling risk.

## Evidence

- Capacity model
- load-test report
- growth forecast
- policy for scaling up/queuing requests

