# Duplicates

**SHOULD** · Principle: [Quality](../principles/quality.md) · Assess: Per release

## Requirement

Duplicate entities and conflicting values should be found and handled using documented rules.

## How to assess

Run exact and domain-specific duplicate checks. Look at a sample of conflicts and check how they were resolved.

## Applies to

[Entity](../objects/entity.md), [Record](../objects/record.md)

All resources, except where repeated records are real repeated observations and not errors.

## Evidence

- Duplicate-rate report
- rules for merging records and resolving conflicts
- check of a sample

## Examples

!!! success "Good"

    UniParc gives identical sequences one identifier, and UniRef groups sequences at 100/90/50% identity so users can remove redundancy.

!!! failure "Poor"

    The same entity appears under two accessions with conflicting annotations and no rule for merging them.

## Related standards

- [W3C DQV](https://www.w3.org/TR/vocab-dqv/)
- [AI-readiness Criteria for Biomedical Data](https://doi.org/10.1101/2024.10.23.619844)

