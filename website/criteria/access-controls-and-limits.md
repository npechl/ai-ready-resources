# Access controls and limits

**MUST** · Principle: [Accessibility](../principles/accessibility.md) · Assess: Annually, and after any change to the access policy

## Requirement

Authentication, authorisation, rate limits, quotas and usage restrictions must be clearly stated and, where they apply, detectable by software.

## How to assess

Test access without authentication and with authentication, with insufficient permissions, and above the quota/rate limit. Check that each case returns a clear response.

## Applies to

[API](../objects/api.md), [Service](../objects/service.md)

All access routes. If no authentication or quotas apply, say so explicitly.

## Evidence

- Access policy
- examples of status/error responses
- rate-limit headers or equivalent
- test log

## Examples

!!! success "Good"

    The docs say "anonymous: 200 requests/min; above the limit you get HTTP error with a retry header".

!!! failure "Poor"

    Users that send too many requests are silently blocked or get empty results.

## Shares evidence with

- [Machine-readable API specification](../criteria/machine-readable-api-specification.md)

