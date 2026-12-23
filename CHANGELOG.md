# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.0.8] - 2026-12-23

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.3](https://github.com/bfren/docker-alpine-s6/blob/v7.1.3/CHANGELOG.md),
  which includes `tzdata`, so setting `BF_TZ` no longer needs network access when the container starts.

## [6.0.7] - 2026-12-21

### Changed

- The Node.js 26 image moves from Alpine 3.24 to 3.25, which updates `npm` from 11.12.1 to 12.2.3 - a new major version
  with breaking changes. For example, `npm install` and `npm ci` no longer run dependencies' install scripts unless your
  `package.json` allows them, so packages that compile or download something when installed may need approving with
  `npm install-scripts approve`. Read the [npm 12 release notes](https://github.com/npm/cli/releases/tag/v12.0.0) before
  updating. The other Node.js images keep the same Alpine, Node.js and `npm` versions.
- Base image updated to `bfren/alpine-s6` [7.1.2](https://github.com/bfren/docker-alpine-s6/blob/v7.1.2/CHANGELOG.md),
  which moves to Nushell 0.118.0. Your own Nushell scripts may need changes - see that changelog.

### Security

- Node.js 26 is updated to [26.15.1](https://github.com/nodejs/node/releases/tag/v26.15.1) (was 26.13.1). This includes
  the security fixes in [26.15.0](https://github.com/nodejs/node/releases/tag/v26.15.0), four of them high severity
  (CVE-2026-143941, CVE-2026-143942, CVE-2026-143943 and CVE-2026-143948), which 6.0.6 could not include.

## [6.0.6] - 2026-12-16

### Security

- Node.js is updated to [22.24.0](https://github.com/nodejs/node/releases/tag/v22.24.0) and
  [24.24.0](https://github.com/nodejs/node/releases/tag/v24.24.0), which fix several vulnerabilities, four of them high
  severity (CVE-2026-143941, CVE-2026-143942, CVE-2026-143943 and CVE-2026-143948). When this version was released,
  Alpine had not yet packaged the matching Node.js 26 release (26.15.0), so the Node.js 26 image stays on 26.13.1.
- Base image updated to `bfren/alpine-s6` [7.1.1](https://github.com/bfren/docker-alpine-s6/blob/v7.1.1/CHANGELOG.md),
  which fixes a use-after-free in BusyBox `awk` (CVE-2026-38753). Each Node.js version stays on the same Alpine
  version.

## [6.0.5] - 2026-12-06

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.0](https://github.com/bfren/docker-alpine-s6/blob/v7.1.0/CHANGELOG.md),
  which moves to `bfren/alpine` 4.1.0 and BusyBox 1.38.0. Each Node.js version stays on the same Alpine version.

## [6.0.4] - 2026-12-03

### Changed

- Base image updated to `bfren/alpine-s6` [7.0.4](https://github.com/bfren/docker-alpine-s6/blob/v7.0.4/CHANGELOG.md),
  which adds `bf pkg install --fallback-revision` and `bf pkg installed`.

## [6.0.3] - 2026-11-25

### Added

- `docker-compose.yml` - the Quickstart example as a file you can copy.

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.3, which rebuilds BusyBox, figlet and Nushell without changing
  their versions - see the [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
- Node.js updated to 22.23.5, 24.22.3 and 26.13.1.

## [6.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.2, which updates Nushell to 0.117.0 (your own Nushell scripts may
  need changes), keeps the container starting when `BF_TZ` cannot be set, and no longer hides `CURRENT_FILE` and
  `FILE_PWD` from services - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

## [6.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.1, which moves to Alpine 3.22.8 and 3.24.4 (with security fixes) and
  rebuilds BusyBox, figlet and Nushell - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

## [6.0.0] - 2026-11-05

### Added

- Images for `linux/arm/v7` are built again.

### Changed

- **Breaking:** base image updated to `bfren/alpine-s6` 7.0.0 - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

### Removed

- **Breaking:** the `latest` and bare version (e.g. `6.0.0`) tags are no longer published - choose a Node.js version
  instead, e.g. `node24` or `node24-6`.

### Fixed

- The Node.js 24 image builds again - it now installs Alpine's `nodejs` package `24.22.1-r1`, which replaced
  `24.22.1-r0`.

[6.0.8]: https://github.com/bfren/docker-node/compare/v6.0.7...v6.0.8
[6.0.7]: https://github.com/bfren/docker-node/compare/v6.0.6...v6.0.7
[6.0.6]: https://github.com/bfren/docker-node/compare/v6.0.5...v6.0.6
[6.0.5]: https://github.com/bfren/docker-node/compare/v6.0.4...v6.0.5
[6.0.4]: https://github.com/bfren/docker-node/compare/v6.0.3...v6.0.4
[6.0.3]: https://github.com/bfren/docker-node/compare/v6.0.2...v6.0.3
[6.0.2]: https://github.com/bfren/docker-node/compare/v6.0.1...v6.0.2
[6.0.1]: https://github.com/bfren/docker-node/compare/v6.0.0...v6.0.1
[6.0.0]: https://github.com/bfren/docker-node/compare/v5.0.0...v6.0.0
