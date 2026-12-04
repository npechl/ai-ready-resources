# Vocabulary use

**MUST** · Principle: [Semantic interoperability](../principles/semantic-interoperability.md) · Assess: Per release

## Requirement

Fields that describe concepts must use declared controlled vocabularies, ontologies or documented lists of allowed values.

## How to assess

Extract the values actually used and compare them with the declared vocabulary/value list and its version.

## Applies to

[Field](../objects/field.md), [Vocabulary / ontology](../objects/vocabulary-ontology.md)

N/A only for fields that are genuinely free text.

## Evidence

- Versioning policy
- deprecation notices
- migration guides
- compatibility tests

## Examples

!!! success "Good"

    Expression Atlas and the GWAS Catalog annotate traits and conditions with EFO terms.

!!! failure "Poor"

    A disease field with "breast ca", "Breast cancer" and "BRCA" for the same concept.

## Shares evidence with

- [Version and change history](../criteria/version-and-change-history.md)
- [Documentation versioning](../criteria/documentation-versioning.md)

