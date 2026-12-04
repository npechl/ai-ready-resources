# Criteria

All 51 criteria. Use search (top right) to find a criterion by any word in its text, or browse by [principle](../principles/index.md) or [assessment object](../objects/index.md).

| Criterion | Principle | Level | Applies to | Assess |
|---|---|---|---|---|
| [Validation](validation.md) | [Quality](../principles/quality.md) | MUST | Dataset/release | Per release |
| [Completeness](completeness.md) | [Quality](../principles/quality.md) | MUST | Fields/records | Per release |
| [Duplicates](duplicates.md) | [Quality](../principles/quality.md) | SHOULD | Entities/records | Per release |
| [Label quality](label-quality.md) | [Quality](../principles/quality.md) | MUST | Labels/annotations; Fields | Per release, when the guidelines change, and at least annually |
| [Uncertainty](uncertainty.md) | [Quality](../principles/quality.md) | MUST | values/measurements | Per schema change/Per release |
| [Representativeness](representativeness.md) | [Quality](../principles/quality.md) | MUST | Dataset/release | Per major release or use-case change |
| [Intended use and known limitations](intended-use-and-known-limitations.md) | [Quality](../principles/quality.md) | MUST | Resource/dataset | Per major release, and when the use case changes |
| [Supported access](supported-access.md) | [Accessibility](../principles/accessibility.md) | MUST | Resource/interface | Quarterly and after interface change |
| [Bulk retrieval and integrity](bulk-retrieval-and-integrity.md) | [Accessibility](../principles/accessibility.md) | MUST | Files/release | Per release |
| [Machine-readable API specification](machine-readable-api-specification.md) | [Accessibility](../principles/accessibility.md) | MUST | API | Per API release |
| [Access controls and limits](access-controls-and-limits.md) | [Accessibility](../principles/accessibility.md) | MUST | API/service | Annually, and after any change to the access policy |
| [Long-term access](long-term-access.md) | [Accessibility](../principles/accessibility.md) | MUST | Release/archive | Annually |
| [Schema conformance](schema-conformance.md) | [Machine actionability](../principles/machine-actionability.md) | MUST | Files/API payloads | Per release |
| [Typed values](typed-values.md) | [Machine actionability](../principles/machine-actionability.md) | MUST | Fields | Per schema change |
| [Deterministic traversal](deterministic-traversal.md) | [Machine actionability](../principles/machine-actionability.md) | MUST | API | Per API release |
| [Release and schema identification](release-and-schema-identification.md) | [Machine actionability](../principles/machine-actionability.md) | MUST | Files/API payloads | Per release |
| [Vocabulary use](vocabulary-use.md) | [Semantic interoperability](../principles/semantic-interoperability.md) | MUST | Fields/concepts | Per release |
| [Vocabulary versioning](vocabulary-versioning.md) | [Semantic interoperability](../principles/semantic-interoperability.md) | MUST | Vocabularies/ontologies | Per dependency update |
| [Resolvable external links](resolvable-external-links.md) | [Semantic interoperability](../principles/semantic-interoperability.md) | MUST | Cross-references | Per release |
| [Mapping semantics and provenance](mapping-semantics-and-provenance.md) | [Semantic interoperability](../principles/semantic-interoperability.md) | MUST | Mappings | Per mapping release |
| [Identifier namespaces](identifier-namespaces.md) | [Semantic interoperability](../principles/semantic-interoperability.md) | MUST | Identifiers | Per schema change |
| [Standard export profile](standard-export-profile.md) | [Semantic interoperability](../principles/semantic-interoperability.md) | SHOULD | Resource/export | Annually, and per major schema change |
| [Data dictionary coverage](data-dictionary-coverage.md) | [Semantic clarity](../principles/semantic-clarity.md) | MUST | Fields | Per schema change |
| [Missing and null semantics](missing-and-null-semantics.md) | [Semantic clarity](../principles/semantic-clarity.md) | MUST | Fields | Per schema change |
| [Units and scales](units-and-scales.md) | [Semantic clarity](../principles/semantic-clarity.md) | MUST | Measurements | Per schema change |
| [Explicit relationships](explicit-relationships.md) | [Semantic clarity](../principles/semantic-clarity.md) | MUST | Entities/relationships | Per schema change |
| [Contextual metadata](contextual-metadata.md) | [Semantic clarity](../principles/semantic-clarity.md) | MUST | Records/dataset | Per release |
| [Derivation definitions](derivation-definitions.md) | [Semantic clarity](../principles/semantic-clarity.md) | MUST | Derived fields | Per algorithm/schema change |
| [Version-controlled pipelines](version-controlled-pipelines.md) | [Infrastructure](../principles/infrastructure.md) | MUST | Pipeline | Per release |
| [Environment capture](environment-capture.md) | [Infrastructure](../principles/infrastructure.md) | MUST | Runtime/dependencies | Per release |
| [Reproduction test](reproduction-test.md) | [Infrastructure](../principles/infrastructure.md) | MUST | Pipeline/output | At least annually and after major pipeline change |
| [Capacity and scalability](capacity-and-scalability.md) | [Infrastructure](../principles/infrastructure.md) | SHOULD | Service/pipeline | At least annually |
| [Monitoring and reliability](monitoring-and-reliability.md) | [Infrastructure](../principles/infrastructure.md) | MUST / SHOULD | Service/pipeline | Quarterly |
| [Recovery and continuity](recovery-and-continuity.md) | [Infrastructure](../principles/infrastructure.md) | MUST | Storage/service | At least annually |
| [Source attribution](source-attribution.md) | [Provenance](../principles/provenance.md) | MUST | Records/assertions | Per release |
| [Processing lineage](processing-lineage.md) | [Provenance](../principles/provenance.md) | MUST | Derived values | Per release |
| [Version and change history](version-and-change-history.md) | [Provenance](../principles/provenance.md) | MUST | Release/resource | Per release |
| [Release immutability](release-immutability.md) | [Provenance](../principles/provenance.md) | MUST | Release/files | Per release |
| [Citation and attribution](citation-and-attribution.md) | [Provenance](../principles/provenance.md) | MUST | Resource/records | Per release |
| [Portable provenance](portable-provenance.md) | [Provenance](../principles/provenance.md) | SHOULD | Exports/API | Per export/schema change |
| [Licence clarity](licence-clarity.md) | [Governance, legal and ethics](../principles/governance-legal-and-ethics.md) | MUST | Resource/files/records | At least annually and per policy change |
| [Use restrictions](use-restrictions.md) | [Governance, legal and ethics](../principles/governance-legal-and-ethics.md) | MUST | Dataset/records | Per policy/release change |
| [Sensitivity and access review](sensitivity-and-access-review.md) | [Governance, legal and ethics](../principles/governance-legal-and-ethics.md) | MUST | Dataset/service | At least annually and on scope change |
| [AI-use risk and harm analysis](ai-use-risk-and-harm-analysis.md) | [Governance, legal and ethics](../principles/governance-legal-and-ethics.md) | MUST | Declared AI use case | At least annually and on use-case change |
| [Retention and deletion](retention-and-deletion.md) | [Governance, legal and ethics](../principles/governance-legal-and-ethics.md) | MUST | Data lifecycle | At least annually |
| [Accountability](accountability.md) | [Governance, legal and ethics](../principles/governance-legal-and-ethics.md) | MUST | Resource/criterion | Quarterly |
| [Issue, correction and appeal route](issue-correction-and-appeal-route.md) | [Governance, legal and ethics](../principles/governance-legal-and-ethics.md) | MUST | Resource/service | Annually |
| [Executable example](executable-example.md) | [Documentation](../principles/documentation.md) | MUST | Resource/interface | Per release/interface change |
| [Documentation versioning](documentation-versioning.md) | [Documentation](../principles/documentation.md) | MUST | Documentation set | Per release |
| [Change and deprecation policy](change-and-deprecation-policy.md) | [Documentation](../principles/documentation.md) | MUST | Schema/API | Per change and annually |
| [Findability and support](findability-and-support.md) | [Documentation](../principles/documentation.md) | SHOULD | Documentation/support | Quarterly |
