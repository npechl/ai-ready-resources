# Infrastructure

| Criterion | Level | Requirement |
|---|---|---|
| [Version-controlled pipelines](../criteria/version-controlled-pipelines.md) | MUST | Production data processing must be done by code or workflows kept under version control. |
| [Environment capture](../criteria/environment-capture.md) | MUST | For production processing, the software versions, reference datasets and settings used must be recorded. |
| [Reproduction test](../criteria/reproduction-test.md) | MUST | A typical production processing step must be re-run at least once a year and after major pipeline changes, and its output compared with the published output within agreed tolerances. |
| [Capacity and scalability](../criteria/capacity-and-scalability.md) | SHOULD | Capacity limits and how the system copes with growth should be measured against the expected data volume and automated use. |
| [Monitoring and reliability](../criteria/monitoring-and-reliability.md) | MUST / SHOULD | Critical components for loading, processing and serving data must report their health, failures and how up to date the data is. Production services should set and monitor targets for availability, response time and error rate. |
| [Recovery and continuity](../criteria/recovery-and-continuity.md) | MUST | Critical data and metadata must have a defined and tested procedure for backup, restore or rebuild. |
