# Vocabulary versioning

**MUST** · Principle: [Semantic interoperability](../principles/semantic-interoperability.md) · Assess: Per dependency update

## Requirement

Every vocabulary and ontology the resource depends on must be identified by an identifier that can be looked up, plus a version/date.

## How to assess

Check schemas, manifests and mappings for vocabulary versions, and confirm that each declared version can be found.

## Applies to

[Vocabulary / ontology](../objects/vocabulary-ontology.md)

Whenever external or local vocabularies are used.

## Evidence

- List of vocabulary dependencies
- ontology/vocabulary URIs
- release dates

## Examples

!!! success "Good"

    The release manifest states which ontology version was used (e.g. the EFO release version as listed in OLS).

!!! failure "Poor"

    Terms are used without a version, so obsolete terms cannot be detected.

