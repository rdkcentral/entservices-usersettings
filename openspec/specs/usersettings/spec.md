# usersettings Specification

## Purpose

Defines the observable behavior of the org.rdk.UserSettings Thunder plugin: persistent user preferences with defaults and validation, change notifications, migration inspection, and scenario-based backup and restore.

## Overview

Scope: plugin activation and configuration, 19 persisted settings, change events, migration inspector, and backup/restore. See Purpose above; `openspec validate` requires the `## Purpose` heading.

## Description

The `org.rdk.UserSettings` plugin exposes 19 user preferences (get/set pairs and `on<Setting>Changed` events), a migration inspector, and backup/restore for the `HOSPITALITY_RESET` scenario over JSON-RPC. Values are persisted in `org.rdk.PersistentStore` (device scope, namespace `UserSettings`). The plugin runs its implementation out-of-process and activates with the `Platform` precondition.

## Requirements

### Requirement: Plugin identity and activation
The plugin SHALL register with callsign `org.rdk.UserSettings`, require the `Platform` precondition, run its implementation out-of-process, and autostart by default with startup order 51.

#### Scenario: Default activation
- **WHEN** the framework starts with default build configuration
- **THEN** `org.rdk.UserSettings` is activated automatically after the `Platform` precondition is met, at startup order 51

#### Scenario: Implementation cannot be created
- **WHEN** the out-of-process implementation fails to start within 5 seconds
- **THEN** activation fails with the message "UserSettings plugin could not be initialised"

### Requirement: Required interfaces at activation
The plugin SHALL expose the settings, inspector and backup-provider interfaces over JSON-RPC and SHALL fail activation with a descriptive message if the implementation lacks the configuration, backup-provider or inspector interface.

#### Scenario: Missing inspector interface
- **WHEN** the implementation does not provide the inspector interface
- **THEN** activation reports "UserSettings implementation did not provide a IUserSettingsInspector interface"

#### Scenario: Missing backup provider interface
- **WHEN** the implementation does not provide the backup-provider interface
- **THEN** activation reports "UserSettings implementation did not provide a IBackupProvider interface"

### Requirement: Failure on implementation connection loss
The plugin SHALL deactivate itself with a failure reason when the connection to its out-of-process implementation is lost.

#### Scenario: Implementation process dies
- **WHEN** the implementation process terminates unexpectedly
- **THEN** the plugin is deactivated with reason FAILURE

### Requirement: Persistence in the device store
The plugin SHALL persist every setting in the `org.rdk.PersistentStore` plugin, using device scope and namespace `UserSettings`, so that values survive restarts.

#### Scenario: Value written to store
- **WHEN** a client sets any supported setting successfully
- **THEN** the value is stored in device scope under namespace `UserSettings` with the setting's key

#### Scenario: Store unavailable
- **WHEN** `org.rdk.PersistentStore` is not available to the plugin
- **THEN** every get and set of a setting returns a general error

### Requirement: Supported settings and defaults
The plugin SHALL support 19 settings, each with a getter and setter, and a getter SHALL return the default when no value has been stored. Defaults: `audioDescription`, `captions`, `pinControl`, `liveWatershed`, `playbackWatershed`, `blockNotRatedContent`, `pinOnPurchase`, `highContrast`, `voiceGuidance`, `voiceGuidanceHints` are false; `voiceGuidanceRate` is 1; `preferredClosedCaptionService` is "AUTO"; `privacyMode` is "SHARE"; all other string settings are empty.

#### Scenario: Never-set boolean
- **WHEN** a client gets `highContrast` and no value was ever stored
- **THEN** the result is `enabled: false` and the call succeeds

#### Scenario: Never-set voice guidance rate
- **WHEN** a client gets `voiceGuidanceRate` and no value was ever stored
- **THEN** the result is `rate: 1` and the call succeeds

#### Scenario: Never-set closed caption service
- **WHEN** a client gets `preferredClosedCaptionService` and no value was ever stored
- **THEN** the result is `service: "AUTO"`

#### Scenario: Set then get
- **WHEN** a client sets `captions` to true and then gets `captions`
- **THEN** the result is `enabled: true`

### Requirement: Voice guidance rate range
The plugin SHALL accept `voiceGuidanceRate` values from 0.1 to 10 inclusive and SHALL reject values outside that range with an invalid-parameter error without changing the stored value.

#### Scenario: Boundary values accepted
- **WHEN** a client sets `voiceGuidanceRate` to 0.1 or to 10
- **THEN** the call succeeds and the value is stored

#### Scenario: Out-of-range value
- **WHEN** a client sets `voiceGuidanceRate` to 0.05 or to 10.5
- **THEN** the call returns an invalid-parameter error and the stored value is unchanged

### Requirement: Content PIN format
The plugin SHALL accept a content PIN only if it is exactly four decimal digits or an empty string, and SHALL reject anything else with an invalid-parameter error without changing the stored value.

#### Scenario: Valid PIN
- **WHEN** a client sets `contentPin` to "1234"
- **THEN** the call succeeds and getting `contentPin` returns "1234"

#### Scenario: Empty PIN clears the PIN
- **WHEN** a client sets `contentPin` to ""
- **THEN** the call succeeds

#### Scenario: Invalid PIN
- **WHEN** a client sets `contentPin` to "12a4" or "12345"
- **THEN** the call returns an invalid-parameter error and the stored PIN is unchanged

### Requirement: Privacy mode values
The plugin SHALL accept only "SHARE" and "DO_NOT_SHARE" for `privacyMode`, SHALL reject other values with a general error without writing, and SHALL return "SHARE" from the getter when the stored value is missing or not one of the two valid values.

#### Scenario: Invalid privacy mode
- **WHEN** a client sets `privacyMode` to "MAYBE"
- **THEN** the call returns a general error and nothing is stored

#### Scenario: Unchanged privacy mode
- **WHEN** a client sets `privacyMode` to the value already stored
- **THEN** the call succeeds without writing to the store

#### Scenario: Missing or corrupt stored value
- **WHEN** a client gets `privacyMode` and the store has no valid value
- **THEN** the result is "SHARE" and the call succeeds

### Requirement: Other string settings are stored as given
The plugin SHALL store `preferredAudioLanguages`, `preferredCaptionsLanguages`, `preferredClosedCaptionService`, `presentationLanguage`, `viewingRestrictions` and `viewingRestrictionsWindow` without validating their content.

#### Scenario: Arbitrary closed caption service
- **WHEN** a client sets `preferredClosedCaptionService` to "CC3"
- **THEN** the call succeeds and getting it returns "CC3"

### Requirement: Change notifications
The plugin SHALL emit the matching `on<Setting>Changed` JSON-RPC event, carrying the new value, to registered listeners whenever the persistent store reports a changed value for a supported key in namespace `UserSettings`, whether the change came from this plugin or another store client. Events SHALL be delivered asynchronously.

#### Scenario: Change through the plugin
- **WHEN** a client sets `highContrast` to true and the store reports the change
- **THEN** `onHighContrastChanged` is emitted with `enabled: true`

#### Scenario: Change through another store client
- **WHEN** another client writes `voiceGuidanceRate` "2.5" in namespace `UserSettings`
- **THEN** `onVoiceGuidanceRateChanged` is emitted with `rate: 2.5`

#### Scenario: Unrelated store change
- **WHEN** the store reports a change in another namespace or for an unknown key
- **THEN** no event is emitted

### Requirement: Notification registration
The plugin SHALL ignore a repeated registration of the same listener and SHALL return a general error when unregistering a listener that is not registered.

#### Scenario: Duplicate registration
- **WHEN** the same listener registers twice
- **THEN** it is registered once and receives each event once

#### Scenario: Unknown listener
- **WHEN** an unregistered listener is unregistered
- **THEN** a general error is returned

### Requirement: Migration state per setting
The plugin SHALL report, for a given settings key, that migration is required when no value for that key exists in the persistent store, and not required otherwise.

#### Scenario: Key absent from store
- **WHEN** a client calls `getMigrationState` for `AUDIO_DESCRIPTION` and the store has no value for it
- **THEN** `requiresMigration` is true

#### Scenario: Key present in store
- **WHEN** a client calls `getMigrationState` for a key that has a stored value
- **THEN** `requiresMigration` is false

#### Scenario: Unknown key
- **WHEN** `getMigrationState` receives a key that is not one of the 19 supported keys
- **THEN** a general error is returned

### Requirement: Migration state for all settings
The plugin SHALL return one migration entry for each of the 19 supported keys from `getMigrationStates`, and SHALL return a general error if the persistent store is unavailable.

#### Scenario: Full inspection
- **WHEN** a client calls `getMigrationStates`
- **THEN** the result contains 19 entries, each with a key and `requiresMigration`

### Requirement: Backup scenario and variant validation
The plugin SHALL accept backup, restore and delete only for the `HOSPITALITY_RESET` scenario, and only when the variant matches 0 to 30 letters, digits or underscores; otherwise it SHALL return an invalid-parameter error.

#### Scenario: Unsupported scenario
- **WHEN** backup is requested for a scenario other than `HOSPITALITY_RESET`
- **THEN** an invalid-parameter error is returned

#### Scenario: Unsafe variant
- **WHEN** the variant contains "../" or exceeds 30 characters
- **THEN** an invalid-parameter error is returned and no file is touched

### Requirement: Backup
The plugin SHALL write every setting that has a stored value to `<persistentPath>/HOSPITALITY_RESET_<variant>.json` as a JSON object of key to string value, omitting keys with no stored value.

#### Scenario: Successful backup
- **WHEN** backup is requested with a writable persistent path and valid variant "A1"
- **THEN** `HOSPITALITY_RESET_A1.json` is written containing the stored settings

#### Scenario: Persistent path not writable
- **WHEN** the persistent path is empty or not writable
- **THEN** an invalid-parameter error is returned and no file is written

#### Scenario: Store read failure
- **WHEN** reading a setting from the store fails for a reason other than the key not existing
- **THEN** a general error is returned and no file is written

### Requirement: Restore
The plugin SHALL restore settings from the backup file by writing every key present in it to the store and deleting from the store every supported key that is absent from it, and SHALL stop at the first store failure.

#### Scenario: Successful restore
- **WHEN** restore is requested and the backup file exists
- **THEN** keys in the file are written to the store and supported keys not in the file are deleted

#### Scenario: Backup file missing or unreadable
- **WHEN** the backup file does not exist or cannot be read
- **THEN** an invalid-parameter error is returned and the store is unchanged

#### Scenario: Corrupt backup file
- **WHEN** the backup file is not valid JSON
- **THEN** a general error is returned and the store is unchanged

### Requirement: Delete backup
The plugin SHALL remove the backup file for the given scenario and variant, and SHALL return a general error if the file cannot be removed.

#### Scenario: Existing backup deleted
- **WHEN** delete is requested and the backup file exists
- **THEN** the file is removed and the call succeeds

#### Scenario: No backup file
- **WHEN** delete is requested and the file does not exist
- **THEN** a general error is returned

## Architecture / Design

- `UserSettings` (in-process `IPlugin` + JSON-RPC) registers the settings and inspector JSON-RPC handlers and forwards calls to `UserSettingsImplementation`, which runs out-of-process.
- `UserSettingsImplementation` reads and writes `org.rdk.PersistentStore` through `IStore2` (device scope, namespace `UserSettings`) and receives `ValueChanged` callbacks from it.
- `ValueChanged` is turned into a worker-pool job that calls each registered `IUserSettings::INotification`; the plugin forwards these as JSON-RPC events.
- Backup files are written to `<persistentPath>/HOSPITALITY_RESET_<variant>.json`.
- Settings are not cached; every get reads the store, and a default is substituted when the key does not exist.

### Component map

| Component | Responsibility | Code |
| :-- | :-- | :-- |
| `UserSettings` | Thunder plugin front-end: lifecycle, JSON-RPC registration of the settings and inspector interfaces, failure on connection loss | plugin/UserSettings.cpp, plugin/UserSettings.h |
| `UserSettings::Notification` | Receives implementation notifications and remote-connection events; forwards them as JSON-RPC events or plugin deactivation | plugin/UserSettings.h |
| `UserSettingsImplementation` | Out-of-process implementation of `IUserSettings`, `IUserSettingsInspector`, `IBackupProvider`, `IConfiguration`; owns the listener list and store access | plugin/UserSettingsImplementation.cpp, plugin/UserSettingsImplementation.h |
| `Store2Notification` | Receives `IStore2::ValueChanged` and hands it to the implementation | plugin/UserSettingsImplementation.h |
| `Job` | Worker-pool job that delivers one event to all listeners | plugin/UserSettingsImplementation.h |
| `org.rdk.PersistentStore` | External dependency holding all values | not in this repository |
| Plugin configuration | Callsign, precondition, autostart, startup order, out-of-process root and locator | plugin/UserSettings.conf.in, plugin/UserSettings.config, plugin/CMakeLists.txt |
| `Module` | Thunder module name declaration; no behavior | plugin/Module.cpp, plugin/Module.h |

### Component diagram

```
+--------+  JSON-RPC   +--------------+   COM-RPC    +---------------------------+
| Client | ----------> | UserSettings | -----------> | UserSettingsImplementation|
|        | <---------- | (in-process) | <----------- | (out-of-process)          |
+--------+   events    |  Notification|  INotification|  Store2Notification, Job  |
                       +--------------+              +-------------+-------------+
                                                                   |  IStore2 (DEVICE, ns "UserSettings")
                                                                   v
                                                       +-----------------------+
                                                       | org.rdk.PersistentStore|
                                                       +-----------------------+
```

### Activation sequence

```
UserSettings::Initialize
  -> Root<IUserSettings>("UserSettingsImplementation", 5000 ms)      [fail: "could not be initialised"]
  -> IConfiguration::Configure(service)
        -> QueryInterfaceByCallsign<IStore2>("org.rdk.PersistentStore")
        -> IStore2::Register(Store2Notification)   [store missing: logged, activation continues]
  -> QueryInterface<IBackupProvider>                                [missing: error message]
  -> IUserSettings::Register(Notification); JUserSettings::Register
  -> QueryInterface<IUserSettingsInspector>; JUserSettingsInspector::Register [missing: error message]
```

### Event flow

```
IStore2::ValueChanged(ns, key, value) -> Store2Notification -> UserSettingsImplementation::ValueChanged
  -> dispatchEvent -> worker pool Job -> Dispatch -> each INotification::On<Setting>Changed
  -> UserSettings::Notification -> JUserSettings::Event::On<Setting>Changed -> JSON-RPC event
```

## External Interfaces

- JSON-RPC under callsign `org.rdk.UserSettings`: `IUserSettings` (get/set for 19 settings, 19 `on<Setting>Changed` events) and `IUserSettingsInspector` (`getMigrationState`, `getMigrationStates`).
- `IBackupProvider` (Backup, Restore, Delete) and `IConfiguration` (Configure) are exposed by the implementation.
- Dependency: `org.rdk.PersistentStore` via `IStore2`.
- Full method and event reference: `UserSettings.md` (generated from `IUserSettings.h` in `entservices-apis`).
- Errors: calls return a general error, an invalid-parameter error, or success; no other codes are produced by this plugin.

### Settings interface

For each setting `X`, JSON-RPC provides `getX`, `setX` and the event `onXChanged`. The named field is the result of `getX`, the parameter of `setX`, and the payload of `onXChanged`.

| Setting | Field | Type | Default | Constraint |
| :-- | :-- | :-- | :-- | :-- |
| AudioDescription | `enabled` | bool | false | |
| PreferredAudioLanguages | `preferredLanguages` | string | "" | none |
| PresentationLanguage | `presentationLanguage` | string | "" | none |
| Captions | `enabled` | bool | false | |
| PreferredCaptionsLanguages | `preferredLanguages` | string | "" | none |
| PreferredClosedCaptionService | `service` | string | "AUTO" | none |
| PrivacyMode | `privacyMode` | string | "SHARE" | `SHARE` or `DO_NOT_SHARE` |
| PinControl | `pinControl` | bool | false | |
| ViewingRestrictions | `viewingRestrictions` | string | "" | none |
| ViewingRestrictionsWindow | `viewingRestrictionsWindow` | string | "" | none |
| LiveWatershed | `liveWatershed` | bool | false | |
| PlaybackWatershed | `playbackWatershed` | bool | false | |
| BlockNotRatedContent | `blockNotRatedContent` | bool | false | |
| PinOnPurchase | `pinOnPurchase` | bool | false | |
| HighContrast | `enabled` | bool | false | |
| VoiceGuidance | `enabled` | bool | false | |
| VoiceGuidanceRate | `rate` | double | 1 | 0.1 to 10 inclusive |
| VoiceGuidanceHints | `hints` | bool | false | |
| ContentPin | `contentPin` | string | "" | exactly 4 digits, or empty |

### Inspector interface

| Method | Parameters | Result |
| :-- | :-- | :-- |
| `getMigrationState` | `key`: one of the 19 settings keys (for example `AUDIO_DESCRIPTION`, `CONTENT_PIN`, `PRIVACY_MODE`) | `requiresMigration`: bool |
| `getMigrationStates` | none | `states`: array of `{ key, requiresMigration }`, one per key |

### Backup provider interface

| Method | Input | Result |
| :-- | :-- | :-- |
| Backup | `BackupContext { scenario, persistentPath, variant }` | success, invalid-parameter or general error |
| Restore | same | success, invalid-parameter or general error |
| Delete | same | success, invalid-parameter or general error |

## Performance

No measured benchmarks exist. The following constraints are taken from the implementation and are the defined performance characteristics:

| Metric | Defined value | Source |
| :-- | :-- | :-- |
| Activation: time allowed to create the out-of-process implementation | 5000 ms | `UserSettings::Initialize` |
| Setter latency | One store write; does not wait for listeners (events are dispatched on the worker pool) | `SetUserSettingsValue`, `dispatchEvent` |
| Getter latency | One store read; no cache | `GetUserSettingsValue` |
| `getMigrationStates` and Backup cost | 19 store reads | `GetMigrationStates`, `Backup` |
| Concurrency | Store access and listener delivery are serialized by one lock | `_adminLock` |
| Resource use | One in-memory listener list; one JSON file per backup, at most 19 string values | `Register`, `Backup` |

No performance tests exist and no results are tracked (see Open Queries).

## Security

### Security requirements

- Backup variant is restricted to 0 to 30 letters, digits or underscores to keep backup file names safe (see "Backup scenario and variant validation").
- Backup scenario is restricted to an allow-list containing only `HOSPITALITY_RESET`.
- Content PIN format is validated (see "Content PIN format").
- Privacy mode is restricted to `SHARE` and `DO_NOT_SHARE` (see "Privacy mode values").
- Voice guidance rate is range-checked (see "Voice guidance rate range").
- The plugin does not authenticate callers; access control is left to the Thunder framework.

### Threat analysis

Assets: user preferences, the content PIN, the privacy mode, and backup files.

| # | Threat | Current behavior | Status |
| :-- | :-- | :-- | :-- |
| 1 | Path traversal through the backup variant | Variant regex and scenario allow-list | Mitigated |
| 2 | Caller-supplied `persistentPath` points to an unintended location | Checked for existence and write access only; not canonicalized or restricted | Gap |
| 3 | Content PIN disclosure | PIN is stored in plain text, returned by `getContentPin`, broadcast to every listener in `onContentPinChanged`, and written to the log at INFO level on set | Gap (see Open Queries) |
| 4 | PIN disclosure through backup files | Backup writes every stored value, including the PIN, in plain text; file mode is the process default | Gap |
| 5 | Invalid values injected through Restore | Restore writes file values straight to the store without the set-time validation (PIN format, rate range, privacy mode) | Gap |
| 6 | Crash on non-numeric stored voice guidance rate | The rate is parsed with `std::stod` without error handling when read or when its change event is raised | Gap |
| 7 | Unbounded string settings | No length limit on string settings | Accepted |
| 8 | Tampering with privacy mode | Value validated; getter falls back to `SHARE` on invalid stored value | Mitigated |
| 9 | Unauthorized JSON-RPC callers | No in-plugin check; relies on Thunder access control | Accepted |

### Security validation

- L1 tests cover invalid content PIN input and out-of-range voice guidance rate.
- No tests exist for backup variant or scenario validation, privacy mode validation, restore of invalid values, or non-numeric stored rates.

## Versioning & Compatibility

### Versioning scheme

- The plugin API version is a three-part `Major.Minor.Patch` triple, currently 2.3.0 (`UserSettings.cpp`); the implementation is registered as version 1.0.
- Every version change is recorded in `plugin/CHANGELOG.md` with the labels Added, Changed, Deprecated, Removed, Fixed and Security, and the `update changelog and api version` CI workflow checks that the changelog was updated.
- History shows the practice in use: a major bump for renamed JSON-RPC parameters (2.0.0), minor bumps for added settings or interfaces (1.2.0, 2.1.0, 2.2.0, 2.3.0), and patch bumps for fixes (1.1.2). The exact bump rules are defined in the rdkservices README, not in this repository.

### Compatibility

- JSON-RPC method, event and field names are the compatibility surface; renaming them is a breaking change (as in 2.0.0).
- Persistent-store keys are part of compatibility, because renaming a key makes existing values unreadable. Three keys differ in spelling from their setting names and must keep their spelling: `liveWaterShed`, `playbackWaterShed` and `preferredClosedCaptionsService`.
- A missing key always reads as its default, so adding a new setting is backward compatible with existing stores.
- Backup files contain the same keys; a key absent from a backup is deleted from the store on restore.

### Migration path

- `getMigrationState` and `getMigrationStates` report which keys have no stored value (`requiresMigration` true) so a client can migrate legacy values into the store. A setting that requires migration is not valid and should not be used.

## Conformance Testing & Validation

### Test suites

- L1 tests: `Tests/L1Tests/tests/test_UserSettings.cpp` (get/set success and failure per setting, registered methods, voice guidance rate and content PIN validation, migration state).
- L2 tests: `Tests/L2Tests/tests/UserSettings_L2Test.cpp` (event notifications, default values, store failure cases, migration state, set/get over COM-RPC).

### Requirement to test traceability

| Requirement | Tests | Status |
| :-- | :-- | :-- |
| Plugin identity and activation | L1 `RegisteredMethods` | Partial |
| Required interfaces at activation | none | Not covered |
| Failure on implementation connection loss | none | Not covered |
| Persistence in the device store | L2 `SetAndGetMethodsUsingComRpcConnectionSuccessCase`, `NoDBFileInPersistentstoreErrorCase`, `PersistentstoreIsDeactivatedErrorCase`, `PersistentstoreIsNotActivatedWhileUserSettingsActivatingErrorCase`; L1 `*_Failure` cases | Covered |
| Supported settings and defaults | L1 `Get*_Success`, `Set*_Success`; L2 `VerifyDefaultValues` | Covered |
| Voice guidance rate range | L1 `SetVoiceGuidanceRate_FailureOutOfRangeMin`, `_FailureOutOfRangeMax`, `_Success` and the invalid-input cases | Covered |
| Content PIN format | L1 `SetContentPin_Success`, `_SuccessWithEmptyString`, `_Failure`, `_FailureWithAlphanumericInput`, `GetContentPin_*` | Covered |
| Privacy mode values | none | Not covered |
| Other string settings are stored as given | L1 `Set*Languages_*`, `SetPreferredClosedCaptionService_*`, `SetViewingRestrictions*_*` | Covered |
| Change notifications | L2 `on<Setting>ChangedEvent` for 18 of 19 settings (all except privacy mode) | Partial |
| Notification registration | none | Not covered |
| Migration state per setting | L1 `GetMigrationState_*`; L2 `getMigrationStatecase` | Covered |
| Migration state for all settings | L1 `GetMigrationStates_*`; L2 `getMigrationStatecase` | Covered |
| Backup scenario and variant validation | none | Not covered |
| Backup | none | Not covered |
| Restore | none | Not covered |
| Delete backup | none | Not covered |

### How to run

- Tests run in GitHub Actions through `.github/workflows/tests-trigger.yml`, which calls `L1-tests.yml`, `L2-tests.yml` and `L2-tests-oop.yml`.
- Locally, install `act` and run `./bin/act -W .github/workflows/tests-trigger.yml -s GITHUB_TOKEN=<token>` from the repository root (see `Tests/README.md`). Remove the other triggers from the workflow file to run one suite only.
- Mocks live in the `entservices-testframework` repository, not here.

### Pass criteria

- Every L1 and L2 test passes in the workflow run; a failed workflow job is a failed conformance check.
- Results are available only as GitHub Actions run logs; they are not stored in this repository.

## Covered Code

- plugin/UserSettings.cpp:
    - UserSettings::UserSettings
    - UserSettings::~UserSettings
    - UserSettings::Initialize
    - UserSettings::Deinitialize
    - UserSettings::Information
    - UserSettings::Deactivated
- plugin/UserSettings.h:
    - UserSettings::Notification::Notification
    - UserSettings::Notification::~Notification
    - UserSettings::Notification::Activated
    - UserSettings::Notification::Deactivated
    - UserSettings::Notification::On*Changed (19 methods, one per setting, forwarding to JSON-RPC events)
- plugin/UserSettingsImplementation.cpp:
    - UserSettingsImplementation::UserSettingsImplementation
    - UserSettingsImplementation::~UserSettingsImplementation
    - UserSettingsImplementation::instance
    - UserSettingsImplementation::Configure
    - UserSettingsImplementation::registerEventHandlers
    - UserSettingsImplementation::Register
    - UserSettingsImplementation::Unregister
    - UserSettingsImplementation::dispatchEvent
    - UserSettingsImplementation::Dispatch
    - UserSettingsImplementation::ValueChanged
    - UserSettingsImplementation::SetUserSettingsValue
    - UserSettingsImplementation::GetUserSettingsValue
    - UserSettingsImplementation::SetAudioDescription / GetAudioDescription
    - UserSettingsImplementation::SetPreferredAudioLanguages / GetPreferredAudioLanguages
    - UserSettingsImplementation::SetPresentationLanguage / GetPresentationLanguage
    - UserSettingsImplementation::SetCaptions / GetCaptions
    - UserSettingsImplementation::SetPreferredCaptionsLanguages / GetPreferredCaptionsLanguages
    - UserSettingsImplementation::SetPreferredClosedCaptionService / GetPreferredClosedCaptionService
    - UserSettingsImplementation::SetPrivacyMode / GetPrivacyMode
    - UserSettingsImplementation::SetPinControl / GetPinControl
    - UserSettingsImplementation::SetViewingRestrictions / GetViewingRestrictions
    - UserSettingsImplementation::SetViewingRestrictionsWindow / GetViewingRestrictionsWindow
    - UserSettingsImplementation::SetLiveWatershed / GetLiveWatershed
    - UserSettingsImplementation::SetPlaybackWatershed / GetPlaybackWatershed
    - UserSettingsImplementation::SetBlockNotRatedContent / GetBlockNotRatedContent
    - UserSettingsImplementation::SetPinOnPurchase / GetPinOnPurchase
    - UserSettingsImplementation::SetHighContrast / GetHighContrast
    - UserSettingsImplementation::SetVoiceGuidance / GetVoiceGuidance
    - UserSettingsImplementation::SetVoiceGuidanceRate / GetVoiceGuidanceRate
    - UserSettingsImplementation::SetVoiceGuidanceHints / GetVoiceGuidanceHints
    - UserSettingsImplementation::SetContentPin / GetContentPin
    - UserSettingsImplementation::GetMigrationState
    - UserSettingsImplementation::GetMigrationStates
    - UserSettingsImplementation::IsValidVariant
    - UserSettingsImplementation::Backup
    - UserSettingsImplementation::Restore
    - UserSettingsImplementation::Delete
- plugin/UserSettingsImplementation.h:
    - UserSettingsImplementation (class declaration, key macros, Event enum)
    - Store2Notification::Store2Notification
    - Store2Notification::~Store2Notification
    - Store2Notification::ValueChanged
    - Job::Job
    - Job::~Job
    - Job::Create
    - Job::Dispatch
- plugin/UserSettings.conf.in, plugin/UserSettings.config, plugin/CMakeLists.txt:
    - callsign, precondition, autostart, startup order, root mode and locator
- Tests/L1Tests/tests/test_UserSettings.cpp
- Tests/L2Tests/tests/UserSettings_L2Test.cpp

---

## Open Queries

- `UserSettings.md` says setters trigger "Events Triggered: None"; in code, events fire from the persistent store `ValueChanged` callback. Should the docs change?
- `UserSettings.md` shows `contentPin` as a number and `viewingRestrictions` as an object; the code treats both as strings (`contentPin` must be 4 digits or empty).
- `UserSettings.md` lists valid values for `preferredClosedCaptionService` (`CC[1-4]`, `TEXT[1-4]`, `SERVICE[1-64]`); the code does not validate them. Should it?
- `UserSettings.md` gives locator `libWPEFrameworkUserSettings.so`; the build produces `lib${NAMESPACE}UserSettingsImplementation.so` for the implementation. Is the documented value correct?
- `getMigrationState` returns a general error for an unknown key. Should it be an invalid-parameter error?
- The Requirements section keeps full requirement and scenario blocks (not a bullet list), and a `## Purpose` heading is kept, because `openspec validate` and `openspec archive` require that format. Should the template allow this?
- Content PIN is stored as plain text in the persistent store, returned to any caller, broadcast in `onContentPinChanged`, logged at INFO level on set, and written to backup files in plain text; is that intended, and should it be masked or protected?
- `persistentPath` for Backup is accepted as given (checked for write access only); should it be restricted to a known directory?
- Restore writes file values to the store without the set-time validation; should it validate PIN format, rate range and privacy mode?
- A non-numeric stored `voiceGuidanceRate` makes `std::stod` throw when read or when the change event is raised; should the value be validated or the parse guarded?
- No `onPrivacyModeChanged` L2 test, and no tests for backup, restore, delete, privacy mode or listener registration (see the traceability table); should they be added?
- No measured performance targets or tests exist; the Performance section records only constraints visible in the code. Which latency targets apply?
- Version bump rules are defined in the rdkservices README, not here; should this repository link to them directly?

## References

- `UserSettings.md` (API reference generated from `IUserSettings.h`)
- https://github.com/rdkcentral/entservices-apis/tree/main/apis/UserSettings/IUserSettings.h
- `openspec/changes/add-usersettings-spec/`

## Change History

- 2026-12-23 - openspec-templater - Restructured to match spec template.
- 2026-12-23 - openspec-coverage - Added component map and diagrams, interface tables, performance constraints, threat analysis, versioning rules, test traceability, and explicit Covered Code entries for all methods.
