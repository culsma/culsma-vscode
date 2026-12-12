# Changelog

## 0.4.3 — 2026-12-12

- Highlight `gas_medium`, `liquid_medium`, `composition`, and `medium_component`
  calls introduced in Culsma 1.0.11.
- Recognize the enum types and members of `CompositionBasis`, `CompositionCoverage`,
  and Culsma 1.0.12's `MembraneType`.

## 0.4.2 — 2026-11-09

- Highlight typed enums, material selectors and replacement, current contents
  volume, and named tail returns from the recent Culsma releases.
- Recognize electrical current and motion frequency unit suffixes.
- Align with Culsma 1.0.10 concentration declarations, concentration
  reads, mass concentration literals, and `print`.
- Cover scoped `with sep(...)` and `with frac(...)` blocks and environment
  oxygen arguments with regression tests.

## 0.4.1

- Highlight named arguments and record-property keys according to their syntax
  roles, including the canonical `kind`, `type`, and `role` classification
  fields and their unquoted symbol values.
- Publish the extension on the regular stable channel.

## 0.4.0

- Establish the standalone Culsma VS Code extension repository.
- Rename the language identifier and TextMate scope from LabWord to Culsma.
- Register `.culs` as the canonical file extension while retaining `.lw`
  compatibility.
- Synchronize current keywords, quantity units, constructors, program
  constructors, container views, and member methods.
- Add automated TextMate grammar tests and standard VSIX packaging.
- Adopt the Culsma Apache-2.0 license and include the Culsma icon and wordmark.
- Include the Orbitron SIL Open Font License attribution used by the wordmark.
- Add Marketplace metadata, support guidance, and a maintainer publishing
  checklist.
- Add a manually approved GitHub Release workflow that rebuilds and verifies an
  existing version tag without storing a publisher PAT.
