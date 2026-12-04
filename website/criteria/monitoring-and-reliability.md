# Monitoring and reliability

**MUST / SHOULD** · Principle: [Infrastructure](../principles/infrastructure.md) · Assess: Quarterly

## Requirement

Critical components for loading, processing and serving data must report their health, failures and how up to date the data is. Production services should set and monitor targets for availability, response time and error rate.

## How to assess

Review which components are monitored, where alerts go, the runbooks, and monitoring data for a typical reporting period. Trigger a test alert and test the public status/help route.

## Applies to

[Service](../objects/service.md), [Pipeline / workflow](../objects/pipeline-workflow.md)

N/A only for preserved static releases without operational components.

## Evidence

- List of monitored components
- alert definitions
- runbooks
- data-freshness measures
- SLO/SLA
- monitoring dashboard/export
- incident history
- status page

## Examples

!!! success "Good"

    Dashboards and alerts for availability, error rate and data freshness, plus a public status page.

!!! failure "Poor"

    Users are the first to notice the API is down or the data is three months stale.

## Shares evidence with

- [Findability and support](../criteria/findability-and-support.md)
- [Issue, correction and appeal route](../criteria/issue-correction-and-appeal-route.md)

