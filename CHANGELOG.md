# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.5] - 2026-12-08

### Changed

- Trademark notice for Oura (no logo: the official site reserves its trademarks)

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-11-19

### Security

- The OAuth tokens are now kept by Gladys (in the configuration of the
  integration, never shown on the screen) instead of `/data`. Tokens of an
  older `/data` are moved to Gladys at start, then removed from `/data`; a
  renewal is sent only while Gladys is connected and has just accepted a
  write of the session, the renewed token is saved in Gladys before it is
  used, and a failed save is tried again within seconds and at each
  reconnection, with no other renewal before. Stopping the container waits
  up to 8 s for a renewal in flight and its save.

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-21

### Added

- The Oura ring through the official Oura API v2, read only, one Gladys
  device: sleep, readiness and activity scores, sleep durations (total, deep,
  REM), lowest heart rate and heart rate variability of the night, body
  temperature deviation, SpO2, steps, active calories, latest heart rate. No
  history by default. Not a medical device.
- OAuth2 with an Oura app the user creates: Connect returning to Gladys (its
  return address shown in the status while not connected) or a pasted
  address; a state that serves once; the token renewed by a timer, one
  renewal at a time, never twice within a minute; a refused renewal or an
  access refused with a new token is a stop kept in `/data`, never retried by
  itself. Choice of the token endpoint (`moi.ouraring.com` by default, the
  live one; `api.ouraring.com` for old apps), kept by the session it issued.
  Scopes `daily heartrate spo2`.
- Rate limits: 15 minutes at least between reads (30 by default), whatever
  starts them, restarts included; 429, 5xx, 403 (membership) and a daily
  budget of 1,000 requests pause the reads, kept in `/data`. A secondary
  collection refused or failing never stops the others.
- Only recent data is published (yesterday or today; a heart rate of the last
  3 hours), each record once (no heartbeat, nothing sent again after a failed
  read), the heart rate with the time of its sample. Health values never in
  the logs, the statuses nor `/data`.
- Docs in English and French with the Oura app step by step, cover image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-oura/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/LM1LC3N7/gladys-oura/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-oura/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-oura/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-oura/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-oura/releases/tag/v0.1.1
