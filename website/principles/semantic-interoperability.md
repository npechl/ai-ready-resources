# Semantic interoperability

| Criterion | Level | Requirement |
|---|---|---|
| [Vocabulary use](../criteria/vocabulary-use.md) | MUST | Fields that describe concepts must use declared controlled vocabularies, ontologies or documented lists of allowed values. |
| [Vocabulary versioning](../criteria/vocabulary-versioning.md) | MUST | Every vocabulary and ontology the resource depends on must be identified by an identifier that can be looked up, plus a version/date. |
| [Resolvable external links](../criteria/resolvable-external-links.md) | MUST | Cross-references must say which database they point to and use correctly formatted persistent identifiers that can be looked up, where these exist. |
| [Mapping semantics and provenance](../criteria/mapping-semantics-and-provenance.md) | MUST | Mappings between schemas or ontologies must state the type of match (exact, broader, narrower or related), how the mapping was made, the target version, who made it and whether it was reviewed or how confident it is. |
| [Identifier namespaces](../criteria/identifier-namespaces.md) | MUST | Every identifier field must state which namespace it belongs to, its format, whether it is case-sensitive and how to turn it into a working link. |
| [Standard export profile](../criteria/standard-export-profile.md) | SHOULD | Where a relevant community standard exists, the resource should provide data in that standard, or a documented mapping to it, and describe how closely it follows it. |
