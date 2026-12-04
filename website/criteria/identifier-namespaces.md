# Identifier namespaces

**MUST** · Principle: [Semantic interoperability](../principles/semantic-interoperability.md) · Assess: Per schema change

## Requirement

Every identifier field must state which namespace it belongs to, its format, whether it is case-sensitive and how to turn it into a working link.

## How to assess

Compare the schema/data dictionary with the identifiers actually used and with their registry entries.

## Applies to

[Identifier](../objects/identifier.md)

All fields that hold identifiers.

## Evidence

- Identifier policy
- regex/pattern
- namespace URI/prefix
- documentation on how to resolve identifiers

## Examples

!!! success "Good"

    UniProt publishes the regular expression that valid accessions must match, and the namespace is registered in identifiers.org/Bioregistry.

!!! failure "Poor"

    An ID column mixing internal and external IDs with no prefix.

## Shares evidence with

- [Resolvable external links](../criteria/resolvable-external-links.md)

