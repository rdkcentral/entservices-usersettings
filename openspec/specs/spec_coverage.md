# Openspec Coverage Report

Generated: 2026-12-23 by openspec-coverage (second run, after spec improvements). This is a report, not a capability spec, and is excluded from the analysis below.

## Total Score: 87.5 / 100 (previous run: 69.8)

| Category | Weight | Previous | Score |
| :-- | --: | --: | --: |
| Code to Spec Coverage | 40 | 37.3 | 40.0 |
| Architecture HLA Specification | 10 | 7.5 | 9.5 |
| Performance Specification | 10 | 0.0 | 4.5 |
| External Interface Specification | 10 | 7.5 | 9.0 |
| Security Specification | 10 | 5.0 | 8.5 |
| Versioning & Compatibility Specification | 10 | 6.0 | 9.0 |
| Conformance Testing Automation and Validation | 10 | 6.5 | 7.0 |
| **Total** | **100** | **69.8** | **87.5** |

Only `openspec/specs/usersettings/spec.md` was changed; no code or tests were changed. Scores that depend on missing tests or measurements are unchanged by design and are not raised by documentation alone.

## Inputs

- Specs analysed: `openspec/specs/usersettings/spec.md` (only capability spec).
- Code analysed: `plugin/UserSettings.cpp`, `plugin/UserSettings.h`, `plugin/UserSettingsImplementation.cpp`, `plugin/UserSettingsImplementation.h`. `Module.cpp` and `Module.h` contain no methods, only a macro. Tests are not counted as code.
- `// Spec: <spec_name>` comments: none found, so there is no supplementary coverage.
- Primary signal: the `## Covered Code` section of the spec. Every method is now listed by name; `On*Changed` stands for the 19 notification forwarders and is counted as such.

## Code to Spec Coverage: 40.0 / 40

| Sub-criterion | Weight | Result | Score |
| :-- | --: | :-- | --: |
| Reference Coverage | 20 | 92 / 92 methods (100%) | 20.0 |
| Spec Existence | 10 | 1 / 1 referenced specs exist (100%) | 10.0 |
| Spec Completeness | 5 | 1 / 1 specs have Overview, Description, Requirements (100%) | 5.0 |
| No Orphaned Code | 5 | 92 / 92 methods covered (100%) | 5.0 |

| File | Methods | Covered |
| :-- | --: | --: |
| plugin/UserSettings.cpp | 6 | 6 |
| plugin/UserSettings.h (`Notification`) | 23 | 23 |
| plugin/UserSettingsImplementation.cpp | 56 | 56 |
| plugin/UserSettingsImplementation.h (`Store2Notification`, `Job`) | 7 | 7 |
| **Total** | **92** | **92** |

### Orphaned code (not covered by any spec)

- None. The 10 methods orphaned in the previous run (`Notification` constructor, destructor, `Activated`, `Deactivated`; `Store2Notification` constructor, destructor, `ValueChanged`; `UserSettingsImplementation` constructor, destructor, `instance`) are now listed in the spec's Covered Code.

### Missing or mismatched specs

- None: the only referenced spec exists and has all required sections.

## Architecture HLA Specification: 9.5 / 10

| Sub-criterion | Weight | Score | Note |
| :-- | --: | --: | :-- |
| Presence of HLA spec | 3 | 3.0 | `## Architecture / Design` exists |
| Clarity of diagrams | 3 | 2.5 | Component diagram, activation sequence and event flow (ASCII); no failure-path diagram |
| Component/module mapping | 2 | 2.0 | Component map covers plugin, notification, implementation, store notification, job, store, configuration and `Module` |
| Traceability to code | 2 | 2.0 | Each component is mapped to its files |

## Performance Specification: 4.5 / 10

| Sub-criterion | Weight | Score | Note |
| :-- | --: | --: | :-- |
| Presence of performance spec | 3 | 3.0 | Dedicated section with defined constraints |
| Defined metrics | 3 | 1.5 | One numeric value (5000 ms activation) plus structural cost constraints; no latency or throughput targets exist in the code |
| Test coverage for performance | 2 | 0.0 | No performance tests |
| Results & validation | 2 | 0.0 | No results |

This category cannot reach full score without measured targets and tests; none were invented.

## External Interface Specification: 9.0 / 10

| Sub-criterion | Weight | Score | Note |
| :-- | --: | --: | :-- |
| Presence of interface spec | 3 | 3.0 | `## External Interfaces` plus `UserSettings.md` |
| Defined inputs/outputs | 3 | 3.0 | Tables define field, type, default and constraint for all 19 settings, the inspector, and the backup provider |
| Documentation completeness | 2 | 1.5 | The spec is complete; `UserSettings.md` (generated, outside this repository) still has the five mismatches listed in Open Queries |
| Validation/examples | 2 | 1.5 | Scenarios and L1/L2 tests cover the interface; some `UserSettings.md` examples do not match the code |

## Security Specification: 8.5 / 10

| Sub-criterion | Weight | Score | Note |
| :-- | --: | --: | :-- |
| Presence of security spec | 3 | 3.0 | `## Security` exists |
| Threat model/analysis | 3 | 3.0 | Nine-row threat table with current behavior and status |
| Security requirements | 2 | 1.5 | Mitigations specified; four gaps (PIN exposure, backup path, unvalidated restore, unguarded rate parse) are recorded but not yet resolved in code |
| Validation/testing | 2 | 1.0 | PIN and rate validation tested; variant, privacy mode and restore validation untested |

## Versioning & Compatibility Specification: 9.0 / 10

| Sub-criterion | Weight | Score | Note |
| :-- | --: | --: | :-- |
| Presence of versioning spec | 3 | 3.0 | Section exists |
| Versioning scheme defined | 3 | 2.5 | `Major.Minor.Patch`, changelog labels and CI check documented; exact bump rules live in the rdkservices README |
| Backward/forward compatibility | 2 | 2.0 | Compatibility surface, store key spelling and default-on-missing behavior stated |
| Migration/upgrade path | 2 | 1.5 | Migration inspector described; no step-by-step upgrade procedure |

## Conformance Testing Automation and Validation: 7.0 / 10

| Sub-criterion | Weight | Score | Note |
| :-- | --: | --: | :-- |
| Presence of conformance tests | 3 | 3.0 | L1 (`test_UserSettings.cpp`) and L2 (`UserSettings_L2Test.cpp`) |
| Test coverage | 3 | 1.5 | Traceability table: 7 of 16 requirements covered, 2 partial, 7 not covered (about 50%) |
| Test documentation | 2 | 2.0 | Spec documents suites, local run steps and pass criteria |
| Validation results | 2 | 0.5 | Results exist only as GitHub Actions logs |

Test coverage is scored lower than in the previous run (2.0 to 1.5) because the traceability table now measures it per requirement instead of estimating it.

## Suggestions (remaining gaps)

1. Add L1 tests for Backup, Restore, Delete (including invalid variant and scenario), privacy mode, and listener registration; add an `onPrivacyModeChanged` L2 test. This is the largest remaining gain (up to about +1.5 in Conformance and +1 in Security).
2. Resolve the four security gaps in the spec's threat table: plain-text and logged content PIN, unrestricted `persistentPath`, unvalidated Restore, and unguarded `std::stod`.
3. Agree latency targets and add a performance test so the Performance category can score above 4.5.
4. Fix or confirm the five `UserSettings.md` mismatches in the upstream `entservices-apis` source.
5. Add a short upgrade procedure for migration, and link the rdkservices versioning rules.