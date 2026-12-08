# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for Airstage and FGLair (unofficial, not affiliated)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-03

### Fixed

- Adding a unit failed with "HTTP 422 … t_device_feature.min cannot be null":
  the vertical position list (`text`/`select`, units with 6 or 8 positions)
  and the error code (`text`/`text`, Airstage) had no `min` and `max`, which
  Gladys requires, so Gladys refused the whole unit. They now have 0 and 0,
  like the other text integrations, and a test checks every feature of every
  device the module can build against the Gladys model. Gladys saves a device
  in one transaction, so nothing of the refused unit was kept: update, then
  add the unit again from the Discovery tab.

### Changed

- Integration SDK 0.16 (`^0.16.0`). The module sets no `poll_frequency`, so
  Gladys 5.3 does not poll its devices. The test script stops a stuck test
  after 60 s (`node --test --test-timeout=60000`).

## [0.1.1] - 2026-10-16

### Added

- Airstage cloud (Europe and United States): sign-in with the e-mail, password
  and country of the Airstage app, tokens kept in `/data` and refreshed, the
  units read every 2 minutes, commands sent as requests and followed until the
  unit took them.
- Airstage Wi-Fi adapters on the LAN (IP address + MAC address in the
  configuration): read every 30 seconds, commands sent directly, HTTPS when
  HTTP is refused. A unit of the Airstage account with its adapter in the list
  is one device, driven locally while the adapter answers (the "Prefer the
  local connection" toggle), the cloud taking over when it fails.
- FGLair cloud (Europe and the other regions): sign-in with the account of the
  FGLair app, the units read every 5 minutes and a few seconds after a
  command, commands sent as datapoints.
- One Gladys air conditioner per indoor unit, with the features the unit has:
  on/off, mode (auto, cool, heat, dry, fan), setpoint (half degrees), fan
  speed, vertical swing and positions, horizontal swing, economy, powerful,
  outdoor unit low noise, energy saving fan, minimum heat (10 °C), indoor and
  outdoor temperatures, error code.
- Connection status per source, local/cloud/unreachable transport badges
  (degraded when a unit falls back to its other way), "Test the connection"
  button.
- A refused password is never retried on its own; HTTP 429 waits what the
  service asks (up to one hour).

[Unreleased]: https://github.com/LM1LC3N7/gladys-fujitsu/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-fujitsu/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-fujitsu/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-fujitsu/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-fujitsu/releases/tag/v0.1.1
