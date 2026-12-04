# Explicit relationships

**MUST** · Principle: [Semantic clarity](../principles/semantic-clarity.md) · Assess: Per schema change

## Requirement

Links between entities must state the type of relationship, its direction, and how many of each entity can be linked.

## How to assess

Compare the intended data model with the schema. Follow a sample of links between records to check they behave as described.

## Applies to

[Entity](../objects/entity.md)

N/A for flat resources that genuinely hold only one type of entity.

## Evidence

- Entity-relationship model
- definitions of relationship types
- schema rules on how many links are allowed
- examples

## Examples

!!! success "Good"

    SIFTS maps PDB residues to UniProt residues, with explicit, typed links between structure and sequence.

!!! failure "Poor"

    Related entries are only mentioned in free-text comments.

