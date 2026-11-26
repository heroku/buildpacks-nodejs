# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Yarn is now configured with build environment variables instead of `yarn config set`, so the app's `.yarnrc.yml` is no longer modified. ([#1512](https://github.com/heroku/buildpacks-nodejs/pull/1512))
- Yarn 2+ apps that don't commit their Yarn cache now keep downloaded packages in a build-only mirror, and Plug'n'Play apps no longer ship package archives that aren't needed at runtime, such as dev dependencies and unplugged packages. ([#1513](https://github.com/heroku/buildpacks-nodejs/pull/1513))
- Archives of packages that a Yarn 2+ app no longer depends on are now removed from the Yarn mirror in the build cache. ([#1514](https://github.com/heroku/buildpacks-nodejs/pull/1514))
- Yarn 2+ apps that commit their Yarn cache no longer ship package archives that aren't needed at runtime. Plug'n'Play apps drop the archives of dev dependencies and unplugged packages, and apps that install packages into `node_modules` drop every archive. ([#1515](https://github.com/heroku/buildpacks-nodejs/pull/1515))
- Yarn 4 now prunes using the built-in `yarn workspaces focus` command. ([#1515](https://github.com/heroku/buildpacks-nodejs/pull/1515))

### Fixed

- The Yarn dependency cache is now cleared after 30 builds. Previously, its usage count was never incremented after the first build, so the cache was never cleared. ([#1511](https://github.com/heroku/buildpacks-nodejs/pull/1511))

## [5.9.3] - 2026-12-01

### Added

- 26.14.0 (linux-amd64, linux-arm64)
- 24.23.0 (linux-amd64, linux-arm64)

## [5.9.2] - 2026-11-19

### Changed

- Download failure debug info now lists the error from each attempt, and errors writing the downloaded file are no longer retried. ([#1493](https://github.com/heroku/buildpacks-nodejs/pull/1493))
- Instrumented HTTP requests with spans for each request and each attempt. ([#1494](https://github.com/heroku/buildpacks-nodejs/pull/1494))
- Download retries now back off exponentially (1s, 2s, 4s, …) instead of waiting a fixed 500ms, and stop once 120s have passed. ([#1495](https://github.com/heroku/buildpacks-nodejs/pull/1495))
- Download attempts now time out after 120s, so a slow but steady transfer can no longer run indefinitely. ([#1496](https://github.com/heroku/buildpacks-nodejs/pull/1496))
- Download attempts now fail and retry when the transfer stays below 512 KiB/s for 15s. ([#1497](https://github.com/heroku/buildpacks-nodejs/pull/1497))

## [5.9.1] - 2026-11-11

### Changed

- Download failures now include most recent response headers and links to upstream status pages. ([#1489](https://github.com/heroku/buildpacks-nodejs/pull/1489))

### Fixed

- Ensure `npm ci` installs devDependencies and `npm prune` removes them regardless of npm configuration. ([#1488](https://github.com/heroku/buildpacks-nodejs/pull/1488))
- `WEB_CONCURRENCY` and `WEB_MEMORY` defaults now detect the dyno memory limit when it's set via cgroup v2 `memory.high` (as on Cedar dynos). ([#1468](https://github.com/heroku/buildpacks-nodejs/pull/1468))

### Added

- 26.13.1 (linux-amd64, linux-arm64)
- 24.22.3 (linux-amd64, linux-arm64)
- 22.23.5 (linux-amd64, linux-arm64)

## [5.9.0] - 2026-11-05

### Changed

- The default Node.js version is now 26.x, the current Active LTS release line. ([#1486](https://github.com/heroku/buildpacks-nodejs/pull/1486))

## [5.8.5] - 2026-10-29

### Added

- 26.13.0 (linux-amd64, linux-arm64)
- 24.22.2 (linux-amd64, linux-arm64)

## [5.8.4] - 2026-10-21

### Added

- 26.12.1 (linux-amd64, linux-arm64)
- 24.22.1 (linux-amd64, linux-arm64)
- 22.23.4 (linux-amd64, linux-arm64)

## [5.8.3] - 2026-10-15

### Added

- 26.12.0 (linux-amd64, linux-arm64)
- 24.22.0 (linux-amd64, linux-arm64)

## [5.8.2] - 2026-10-08

### Added

- 26.11.1 (linux-amd64, linux-arm64)
- 26.11.0 (linux-amd64, linux-arm64)

## [5.8.1] - 2026-10-06

### Changed

- Apps with a `pnpm-lock.yaml` that don't declare a pnpm version now install pnpm `12.x` instead of falling back to npm. ([#1464](https://github.com/heroku/buildpacks-nodejs/pull/1464))
- Disabled npm audit and funding notices using npm's global config. These can be re-enabled via a project `.npmrc` or by setting `npm_config_audit`/`npm_config_fund` environment variables. ([#1463](https://github.com/heroku/buildpacks-nodejs/pull/1463))

## [5.8.0] - 2026-10-02

### Added

- Support for pnpm 12, which distributes its native binary as a separate platform-specific package. ([#1438](https://github.com/heroku/buildpacks-nodejs/pull/1438))

### Changed

- Updated libcnb to 0.32.0, which improves tarball decompression performance by switching to the `zlib-rs` backend, and includes OpenTelemetry crate upgrades. ([#1462](https://github.com/heroku/buildpacks-nodejs/pull/1462))

### Fixed

- Restored hardware-accelerated CRC32 checksums when extracting Node.js and package manager downloads. ([#1459](https://github.com/heroku/buildpacks-nodejs/pull/1459))

## [5.7.20] - 2026-09-24

### Added

- 22.23.3 (linux-amd64, linux-arm64)

## [5.7.19] - 2026-09-22

### Added

- 26.10.0 (linux-amd64, linux-arm64)

## [5.7.18] - 2026-09-18

### Added

- 26.9.0 (linux-amd64, linux-arm64)

## [5.7.17] - 2026-09-10

### Added

- 26.8.2 (linux-amd64, linux-arm64)

## [5.7.16] - 2026-09-09

### Added

- 24.21.0 (linux-amd64, linux-arm64)

## [5.7.15] - 2026-08-27

### Added

- 26.8.1 (linux-amd64, linux-arm64)

## [5.7.14] - 2026-08-26

### Added

- 26.8.0 (linux-amd64, linux-arm64)
- 24.20.0 (linux-amd64, linux-arm64)

## [5.7.13] - 2026-08-07

### Added

- 26.7.0 (linux-amd64, linux-arm64)

## [5.7.12] - 2026-08-03

### Added

- 26.6.0 (linux-amd64, linux-arm64)
- 24.19.0 (linux-amd64, linux-arm64)

## [5.7.11] - 2026-07-29

### Added

- 26.5.1 (linux-amd64, linux-arm64)
- 24.18.1 (linux-amd64, linux-arm64)
- 22.23.2 (linux-amd64, linux-arm64)

## [5.7.10] - 2026-07-09

### Added

- 26.5.0 (linux-amd64, linux-arm64)

## [5.7.9] - 2026-06-25

### Added

- 26.4.0 (linux-amd64, linux-arm64)
- Clearer build errors when npm blocks install scripts (`ESTRICTALLOWSCRIPTS`), git dependencies (`EALLOWGIT`), or remote-URL dependencies (`EALLOWREMOTE`). ([#1401](https://github.com/heroku/buildpacks-nodejs/pull/1401))

## [5.7.8] - 2026-06-24

### Added

- 24.18.0 (linux-amd64, linux-arm64)
- 22.23.1 (linux-amd64, linux-arm64)

## [5.7.7] - 2026-06-18

### Added

- 26.3.1 (linux-amd64, linux-arm64)
- 24.17.0 (linux-amd64, linux-arm64)
- 22.23.0 (linux-amd64, linux-arm64)

## [5.7.6] - 2026-06-11

### Changed

- Deprecated Node.js 25.x (reached end-of-life). ([#1394](https://github.com/heroku/buildpacks-nodejs/pull/1394))

## [5.7.5] - 2026-06-03

### Added

- 26.3.0 (linux-amd64, linux-arm64)

## [5.7.4] - 2026-05-21

### Added

- 24.16.0 (linux-amd64, linux-arm64)

## [5.7.3] - 2026-05-21

### Added

- 26.2.0 (linux-amd64, linux-arm64)

## [5.7.2] - 2026-05-14

### Added

- 22.22.3 (linux-amd64, linux-arm64)

## [5.7.1] - 2026-05-08

### Added

- 26.1.0 (linux-amd64, linux-arm64)

## [5.7.0] - 2026-05-05

### Added

- Node.js 26.0.0 (linux-amd64, linux-arm64)

### Changed

- Deprecated Node.js 20.x ([#1374](https://github.com/heroku/buildpacks-nodejs/pull/1374))

## [5.6.0] - 2026-04-30

### Added

- Support for pnpm 11. ([#1369](https://github.com/heroku/buildpacks-nodejs/pull/1369))

### Changed

- Replaced `pnpm config set` commands with layer environment variables for configuring pnpm store and virtual store directories. This applies to all pnpm versions. ([#1369](https://github.com/heroku/buildpacks-nodejs/pull/1369))
- Fixed pnpm 11 store directory configuration to use `pnpm_config_store_dir` env var instead of `npm_config_store_dir` which pnpm 11 no longer reads. Added runtime verification of pnpm store and virtual store directory configuration. ([#1370](https://github.com/heroku/buildpacks-nodejs/pull/1370))
- Report bundled npm version in build output. ([#1366](https://github.com/heroku/buildpacks-nodejs/pull/1366))

## [5.5.8] - 2026-04-16

### Added

- 24.15.0 (linux-amd64, linux-arm64)

## [5.5.7] - 2026-04-09

### Added

- Warn when deploying with end-of-life Node.js versions. ([#1353](https://github.com/heroku/buildpacks-nodejs/pull/1353))

### Changed

- Extracted shared Node.js version types into `nodejs-data` crate. ([#1328](https://github.com/heroku/buildpacks-nodejs/pull/1328))

## [5.5.6] - 2026-04-02

### Added

- 25.9.0 (linux-amd64, linux-arm64)

## [5.5.5] - 2026-03-25

### Added

- 25.8.2 (linux-amd64, linux-arm64)
- 24.14.1 (linux-amd64, linux-arm64)
- 22.22.2 (linux-amd64, linux-arm64)
- 20.20.2 (linux-amd64, linux-arm64)

## [5.5.4] - 2026-03-12

### Added

- 25.8.1 (linux-amd64, linux-arm64)

## [5.5.3] - 2026-03-05

### Fixed

- Fixed non-deterministic app layer caching when native modules are compiled by npm or yarn. ([#1317](https://github.com/heroku/buildpacks-nodejs/pull/1317))
- Fixed non-deterministic app layer caching when native modules are compiled by yarn with PnP linker. ([#1319](https://github.com/heroku/buildpacks-nodejs/pull/1319))
- Fixed non-deterministic app layer caching caused by pnpm's `.modules.yaml` timestamp. ([#1321](https://github.com/heroku/buildpacks-nodejs/pull/1321))

### Added

- 25.8.0 (linux-amd64, linux-arm64)
- 22.22.1 (linux-amd64, linux-arm64)
- 20.20.1 (linux-amd64, linux-arm64)

## [5.5.2] - 2026-02-25

### Added

- 25.7.0 (linux-amd64, linux-arm64)
- 24.14.0 (linux-amd64, linux-arm64)

## [5.5.1] - 2026-02-23

### Added

- Cleanup of non-deterministic files in Node.js, npm, and pnpm layers to prevent unnecessary invalidation of runtime layers for export. ([#1274](https://github.com/heroku/buildpacks-nodejs/pull/1274))

### Changed

- Automated sync of `@yarnpkg/plugin-prune-dev-dependencies.js` from https://github.com/heroku/heroku-buildpack-nodejs/commit/ab3aa2a99c9cc926366d62f8b56342f623b0acaa

## [5.5.0] - 2026-02-18

### Added

- Prepend `node_modules/.bin` to build and runtime environment `PATH`. ([#1294](https://github.com/heroku/buildpacks-nodejs/pull/1294))

## [5.4.3] - 2026-02-10

### Added

- 25.6.1 (linux-amd64, linux-arm64)
- 24.13.1 (linux-amd64, linux-arm64)

## [5.4.2] - 2026-02-06

### Changed

- Skip pnpm workspace pruning when lifecycle scripts are present. ([#1290](https://github.com/heroku/buildpacks-nodejs/pull/1290))

## [5.4.1] - 2026-02-04

### Added

- 25.6.0 (linux-amd64, linux-arm64)

## [5.4.0] - 2026-02-02

### Changed

- Support pnpm workspace pruning. ([#1270](https://github.com/heroku/buildpacks-nodejs/pull/1270))

## [5.3.5] - 2026-01-27

### Added

- 25.5.0 (linux-amd64, linux-arm64)

## [5.3.4] - 2026-01-20

### Added

- 25.4.0 (linux-amd64, linux-arm64)

## [5.3.3] - 2026-01-14

### Added

- 25.3.0 (linux-amd64, linux-arm64)
- 24.13.0 (linux-amd64, linux-arm64)
- 22.22.0 (linux-amd64, linux-arm64)
- 20.20.0 (linux-amd64, linux-arm64)

## [5.3.2] - 2025-12-11

### Added

- 24.12.0 (linux-amd64, linux-arm64)

## [5.3.1] - 2025-12-09

### Changed

- Improved download stability by switching from parallel to sequential actions for request, checksum validation, and extraction. ([#1249](https://github.com/heroku/buildpacks-nodejs/pull/1249))

## [5.3.0] - 2025-12-03

### Changed

- Updated default Node.js version to `24.x`. ([#1240](https://github.com/heroku/buildpacks-nodejs/pull/1240))

## [5.2.9] - 2025-11-26

### Added

- 20.19.6 (linux-amd64, linux-arm64)

## [5.2.8] - 2025-11-18

### Added

- 25.2.1 (linux-amd64, linux-arm64)

## [5.2.7] - 2025-11-14

### Changed

- Updated `libcnb` dependencies to `0.30.2` to pull in instrumentation improvements. ([#1234](https://github.com/heroku/buildpacks-nodejs/pull/1234))

## [5.2.6] - 2025-11-13

### Added

- 25.2.0 (linux-amd64, linux-arm64)
- 24.11.1 (linux-amd64, linux-arm64)

## [5.2.5] - 2025-11-10

### Added

- Capture dependency information from `package.json`. ([#1228](https://github.com/heroku/buildpacks-nodejs/pull/1228))
- Error `id` for diagnostics. ([#1230](https://github.com/heroku/buildpacks-nodejs/pull/1230))

### Changed

- Buildpack output and instrumentation now records version ranges in their original form. ([#1229](https://github.com/heroku/buildpacks-nodejs/pull/1229))

## [5.2.4] - 2025-11-07

### Added

- Instrumented buildpack with performance and diagnostic metrics. ([#1216](https://github.com/heroku/buildpacks-nodejs/pull/1216))

## [5.2.3] - 2025-11-04

### Changed

- Use a custom executable wrapper for vendored `yarn` script. ([#1224](https://github.com/heroku/buildpacks-nodejs/pull/1224))

## [5.2.2] - 2025-10-30

### Changed

- Ensure linked binaries are executable. ([#1219](https://github.com/heroku/buildpacks-nodejs/pull/1219))

## [5.2.1] - 2025-10-30

### Added

- 25.1.0 (linux-amd64, linux-arm64)
- 24.11.0 (linux-amd64, linux-arm64)
- 22.21.1 (linux-amd64, linux-arm64)

## [5.2.0] - 2025-10-27

### Added

- Support for the `engines.pnpm` field in `package.json` to declare pnpm as the package manager. ([#1203](https://github.com/heroku/buildpacks-nodejs/pull/1203))

### Changed

- The `corepack` tool will no longer be used to install pnpm. Usage of the `packageManager` field in `package.json` to declare pnpm as the package manager is still supported. ([#1203](https://github.com/heroku/buildpacks-nodejs/pull/1203))
- The `corepack` tool will no longer be used to install Yarn. Usage of the `packageManager` field in `package.json` to declare Yarn as the package manager is still supported. ([#1204](https://github.com/heroku/buildpacks-nodejs/pull/1204))
- The default version of `yarn@1.22.x` will no longer be installed to bootstrap vendored Yarn installations configured using `yarnPath` in `.yarnrc.yml`. ([#1204](https://github.com/heroku/buildpacks-nodejs/pull/1204))

## [5.1.4] - 2025-10-23

### Added

- 25.0.0 (linux-amd64, linux-arm64)
- 22.21.0 (linux-amd64, linux-arm64)

## [5.1.3] - 2025-10-09

### Added

- 24.10.0 (linux-amd64, linux-arm64)

## [5.1.2] - 2025-09-26

### Added

- 24.9.0 (linux-amd64, linux-arm64)

## [5.1.1] - 2025-09-25

### Added

- 22.20.0 (linux-amd64, linux-arm64)

## [5.1.0] - 2025-09-12

### Added

- 24.8.0 (linux-amd64, linux-arm64)

## [5.0.1] - 2025-09-04

### Added

- 20.19.5 (linux-amd64, linux-arm64)

## [5.0.0] - 2025-09-03

### Changed

- Merged functionality from individual buildpacks into `heroku/nodejs`, previous `CHANGELOG.md` files are linked below ([#1169](https://github.com/heroku/buildpacks-nodejs/pull/1169)):
  - [heroku/nodejs-corepack](https://github.com/heroku/buildpacks-nodejs/blob/v4.1.4/buildpacks/nodejs-corepack/CHANGELOG.md)
  - [heroku/nodejs-engine](https://github.com/heroku/buildpacks-nodejs/blob/v4.1.4/buildpacks/nodejs-engine/CHANGELOG.md)
  - [heroku/nodejs-npm-engine](https://github.com/heroku/buildpacks-nodejs/blob/v4.1.4/buildpacks/nodejs-npm-engine/CHANGELOG.md)
  - [heroku/nodejs-npm-install](https://github.com/heroku/buildpacks-nodejs/blob/v4.1.4/buildpacks/nodejs-npm-install/CHANGELOG.md)
  - [heroku/nodejs-pnpm-engine](https://github.com/heroku/buildpacks-nodejs/blob/v4.1.4/buildpacks/nodejs-pnpm-engine/CHANGELOG.md)
  - [heroku/nodejs-pnpm-install](https://github.com/heroku/buildpacks-nodejs/blob/v4.1.4/buildpacks/nodejs-pnpm-install/CHANGELOG.md)
  - [heroku/nodejs-yarn](https://github.com/heroku/buildpacks-nodejs/blob/v4.1.4/buildpacks/nodejs-yarn/CHANGELOG.md)
- Updated provides to `heroku/nodejs`. ([#1169](https://github.com/heroku/buildpacks-nodejs/pull/1169))
- Dropped provides for `node`, `npm`, `pnpm`, `yarn`, `node_modules`, and `node_build_scripts`. ([#1169](https://github.com/heroku/buildpacks-nodejs/pull/1169))
- Requires `heroku/nodejs` if `package.json`, `index.js`, or `server.js` is detected. ([#1169](https://github.com/heroku/buildpacks-nodejs/pull/1169))

[unreleased]: https://github.com/heroku/buildpacks-nodejs/compare/v5.9.3...HEAD
[5.9.3]: https://github.com/heroku/buildpacks-nodejs/compare/v5.9.2...v5.9.3
[5.9.2]: https://github.com/heroku/buildpacks-nodejs/compare/v5.9.1...v5.9.2
[5.9.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.9.0...v5.9.1
[5.9.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.8.5...v5.9.0
[5.8.5]: https://github.com/heroku/buildpacks-nodejs/compare/v5.8.4...v5.8.5
[5.8.4]: https://github.com/heroku/buildpacks-nodejs/compare/v5.8.3...v5.8.4
[5.8.3]: https://github.com/heroku/buildpacks-nodejs/compare/v5.8.2...v5.8.3
[5.8.2]: https://github.com/heroku/buildpacks-nodejs/compare/v5.8.1...v5.8.2
[5.8.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.8.0...v5.8.1
[5.8.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.20...v5.8.0
[5.7.20]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.19...v5.7.20
[5.7.19]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.18...v5.7.19
[5.7.18]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.17...v5.7.18
[5.7.17]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.16...v5.7.17
[5.7.16]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.15...v5.7.16
[5.7.15]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.14...v5.7.15
[5.7.14]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.13...v5.7.14
[5.7.13]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.12...v5.7.13
[5.7.12]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.11...v5.7.12
[5.7.11]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.10...v5.7.11
[5.7.10]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.9...v5.7.10
[5.7.9]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.8...v5.7.9
[5.7.8]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.7...v5.7.8
[5.7.7]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.6...v5.7.7
[5.7.6]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.5...v5.7.6
[5.7.5]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.4...v5.7.5
[5.7.4]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.3...v5.7.4
[5.7.3]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.2...v5.7.3
[5.7.2]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.1...v5.7.2
[5.7.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.7.0...v5.7.1
[5.7.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.6.0...v5.7.0
[5.6.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.8...v5.6.0
[5.5.8]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.7...v5.5.8
[5.5.7]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.6...v5.5.7
[5.5.6]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.5...v5.5.6
[5.5.5]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.4...v5.5.5
[5.5.4]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.3...v5.5.4
[5.5.3]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.2...v5.5.3
[5.5.2]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.1...v5.5.2
[5.5.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.5.0...v5.5.1
[5.5.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.4.3...v5.5.0
[5.4.3]: https://github.com/heroku/buildpacks-nodejs/compare/v5.4.2...v5.4.3
[5.4.2]: https://github.com/heroku/buildpacks-nodejs/compare/v5.4.1...v5.4.2
[5.4.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.4.0...v5.4.1
[5.4.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.3.5...v5.4.0
[5.3.5]: https://github.com/heroku/buildpacks-nodejs/compare/v5.3.4...v5.3.5
[5.3.4]: https://github.com/heroku/buildpacks-nodejs/compare/v5.3.3...v5.3.4
[5.3.3]: https://github.com/heroku/buildpacks-nodejs/compare/v5.3.2...v5.3.3
[5.3.2]: https://github.com/heroku/buildpacks-nodejs/compare/v5.3.1...v5.3.2
[5.3.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.3.0...v5.3.1
[5.3.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.9...v5.3.0
[5.2.9]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.8...v5.2.9
[5.2.8]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.7...v5.2.8
[5.2.7]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.6...v5.2.7
[5.2.6]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.5...v5.2.6
[5.2.5]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.4...v5.2.5
[5.2.4]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.3...v5.2.4
[5.2.3]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.2...v5.2.3
[5.2.2]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.1...v5.2.2
[5.2.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.2.0...v5.2.1
[5.2.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.1.4...v5.2.0
[5.1.4]: https://github.com/heroku/buildpacks-nodejs/compare/v5.1.3...v5.1.4
[5.1.3]: https://github.com/heroku/buildpacks-nodejs/compare/v5.1.2...v5.1.3
[5.1.2]: https://github.com/heroku/buildpacks-nodejs/compare/v5.1.1...v5.1.2
[5.1.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.1.0...v5.1.1
[5.1.0]: https://github.com/heroku/buildpacks-nodejs/compare/v5.0.1...v5.1.0
[5.0.1]: https://github.com/heroku/buildpacks-nodejs/compare/v5.0.0...v5.0.1
[5.0.0]: https://github.com/heroku/buildpacks-nodejs/releases/tag/v5.0.0
