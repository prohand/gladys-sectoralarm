# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [1.0.5] - 2026-12-22

- Maintenance release, no functional change.

## [1.0.4] - 2026-11-18

### Changed

- Declared for the Sector Alarm countries only (`countries: ["NO", "SE", "FI", "IE", "ES", "FR"]`): the Gladys
  catalog of an instance located elsewhere no longer lists it in its browse
  views (the search still finds it). Requires Gladys 5.3.0 or later.

## [1.0.3] - 2026-11-16

- Maintenance release, no functional change.

## [1.0.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.0.1] - 2026-11-15

- Maintenance release, no functional change.

## [1.0.0] - 2026-11-15

First release.

### Added

- Sector Alarm account (email, password) read through the Sector Alarm cloud API;
  every panel of the account, or only the ones chosen by id.
- Panel device: alarm mode (disarmed, partially armed, armed) shown and set from
  Gladys; partial mode only on panels that support it.
- Smart locks (lock / unlock, battery low), smart plugs (on / off).
- Sensors: doors and windows, smoke, water leaks, temperature, humidity, battery low.
- Cloud transport badge on every device: `unreachable` while the panel is offline
  or Sector Alarm does not answer.
- Dashboard widget "Sector Alarm": mode, connection, open doors and windows,
  unlocked locks, smoke and water alerts; Arm, Partial, Disarm and Refresh buttons.
- Scene triggers: `alarm_mode_changed` (with who and how, from the event log),
  `panel_connection_changed`, `lock_operated`.
- Scene actions: `set_alarm_mode`, `refresh_now`.
- Configuration buttons: Test the connection, Refresh now.
- English, French, German and Spanish for every text and the documentation.

### Security

- The password and the panel code are secret fields, never logged; the email is
  logged masked.
- The Disarm button of the dashboard widget never uses the stored code: it asks
  for the code every time.

[Unreleased]: https://github.com/prohand/gladys-sectoralarm/compare/v1.0.5...HEAD
[1.0.5]: https://github.com/prohand/gladys-sectoralarm/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/prohand/gladys-sectoralarm/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/prohand/gladys-sectoralarm/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/prohand/gladys-sectoralarm/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/prohand/gladys-sectoralarm/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/prohand/gladys-sectoralarm/releases/tag/v1.0.0
