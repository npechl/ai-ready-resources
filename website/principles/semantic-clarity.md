# Semantic clarity

| Criterion | Level | Requirement |
|---|---|---|
| [Data dictionary coverage](../criteria/data-dictionary-coverage.md) | MUST | Every public field must have a definition that software can read. |
| [Missing and null semantics](../criteria/missing-and-null-semantics.md) | MUST | Where it changes how the data should be read, it must be possible to tell apart values that are missing, unknown, not applicable, withheld or a real zero. |
| [Units and scales](../criteria/units-and-scales.md) | MUST | Numeric measurements must state their unit, scale, precision and any transformation applied, where relevant. |
| [Explicit relationships](../criteria/explicit-relationships.md) | MUST | Links between entities must state the type of relationship, its direction, and how many of each entity can be linked. |
| [Contextual metadata](../criteria/contextual-metadata.md) | MUST | Records must include, or link to, the context needed to interpret them for the declared use case. |
| [Derivation definitions](../criteria/derivation-definitions.md) | MUST | Derived (calculated) fields must state their inputs, method, parameters and how to interpret the result. |
