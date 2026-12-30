# Proposal

## Why

The UserSettings plugin has no OpenSpec capability spec. Its behavior (defaults, validation, event semantics, migration, backup/restore) lives only in code and in a generated API reference that disagrees with the code in places.

## What Changes

- Add a single `usersettings` capability spec describing the plugin's observable behavior, derived from the implementation.
- Record mismatches between `UserSettings.md` and the code as open items instead of requirements.
- No code changes.

## Capabilities

### New Capabilities
- `usersettings`: Persistent user preference get/set, change notifications, migration inspection, backup/restore, and plugin lifecycle/configuration for `org.rdk.UserSettings`.

### Modified Capabilities

## Impact

- Adds `openspec/specs/usersettings/spec.md` once synced.
- No impact on plugin code, JSON-RPC API, or build.
