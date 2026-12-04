# Quality

| Criterion | Level | Requirement |
|---|---|---|
| [Validation](../criteria/validation.md) | MUST | Every release must be checked against a versioned set of validation rules, split into critical and non-critical rules. The rules must check that values have the declared datatypes, formats, ranges and allowed values. |
| [Completeness](../criteria/completeness.md) | MUST | Completeness must be measured for every required field and every field that matters for AI use. |
| [Duplicates](../criteria/duplicates.md) | SHOULD | Duplicate entities and conflicting values should be found and handled using documented rules. |
| [Label quality](../criteria/label-quality.md) | MUST | Labels used to train or evaluate AI, or used as reference annotations, must have documented quality checks. |
| [Uncertainty](../criteria/uncertainty.md) | MUST | Measured, predicted or disputed values must show their uncertainty or strength of evidence, where this changes how the value should be read. |
| [Representativeness](../criteria/representativeness.md) | MUST | The data must be checked for how well it covers the population or cases that the declared AI use case targets. |
| [Intended use and known limitations](../criteria/intended-use-and-known-limitations.md) | MUST | Documentation must state what the data is meant for, what it should not be used for, any assumptions relevant to AI, and known quality problems with the records they affect. This information must be easy to find and versioned. |
