# Machine actionability

| Criterion | Level | Requirement |
|---|---|---|
| [Schema conformance](../criteria/schema-conformance.md) | MUST | Outputs meant to be read by software must follow a published, versioned schema. |
| [Typed values](../criteria/typed-values.md) | MUST | Values must have stable datatypes and a structured form, so software does not have to extract them from text written for people. |
| [Deterministic traversal](../criteria/deterministic-traversal.md) | MUST | Paging, filtering and sorting must always give the same results for the same request, and must be documented, so software can reliably go through all records. |
| [Release and schema identification](../criteria/release-and-schema-identification.md) | MUST | Software using the data must be able to tell which release and which schema version it received. |
