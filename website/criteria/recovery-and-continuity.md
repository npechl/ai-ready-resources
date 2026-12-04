# Recovery and continuity

**MUST** · Principle: [Infrastructure](../principles/infrastructure.md) · Assess: At least annually

## Requirement

Critical data and metadata must have a defined and tested procedure for backup, restore or rebuild.

## How to assess

Review the recovery targets. Restore or rebuild one typical release/component and compare the result with the targets.

## Applies to

[Storage](../objects/storage.md), [Service](../objects/service.md)

All authoritative or curated resources.

## Evidence

- Backup/rebuild policy
- RPO/RTO
- record of a restore test
- list of dependencies

## Examples

!!! success "Good"

    Backups are restored in a yearly test, and the time to recover is recorded against the target.

!!! failure "Poor"

    Backups exist but have never been restored.

