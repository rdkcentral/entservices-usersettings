# Spec Delta

## Purpose

Defines the observable behavior of the org.rdk.UserSettings Thunder plugin: persistent user preferences with defaults and validation, change notifications, migration inspection, and scenario-based backup and restore.

## ADDED Requirements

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
