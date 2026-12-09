# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [v2.1.1] - 2026-12-09

### CI & Infrastructure

- Add workflow to rebuild bundles on Dependabot PRs. [#102](https://github.com/redhat-actions/common/pull/102)
- Add workflow to auto-approve and auto-merge Dependabot PRs. [#114](https://github.com/redhat-actions/common/pull/114)
- Change Dependabot schedule from weekly to monthly.

### Dependency Updates

- Bump `cross-spawn` from 7.0.6 to 7.1.2. [#135](https://github.com/redhat-actions/common/pull/135)
- Bump `minimatch` from 11.0.5 to 11.0.10. [#136](https://github.com/redhat-actions/common/pull/136)
- Bump `undici` from 6.27.0 to 6.29.1. [#101](https://github.com/redhat-actions/common/pull/101), [#111](https://github.com/redhat-actions/common/pull/111), [#122](https://github.com/redhat-actions/common/pull/122)
- Bump `js-yaml` from 5.2.1 to 5.5.0. [#94](https://github.com/redhat-actions/common/pull/94), [#112](https://github.com/redhat-actions/common/pull/112), [#125](https://github.com/redhat-actions/common/pull/125) — includes DoS fix
- Bump `fast-uri` from 3.1.4 to 3.1.5. [#100](https://github.com/redhat-actions/common/pull/100), [#110](https://github.com/redhat-actions/common/pull/110), [#121](https://github.com/redhat-actions/common/pull/121)
- Bump `brace-expansion` from 5.0.8 to 5.0.12. [#113](https://github.com/redhat-actions/common/pull/113)
- Bump `@vercel/ncc` from 0.44.1 to 0.45.0 in `bundle-verifier`. [#104](https://github.com/redhat-actions/common/pull/104)
- Bump `webpack` from 5.108.4 to 5.113.0 in `action-io-generator`. [#98](https://github.com/redhat-actions/common/pull/98), [#108](https://github.com/redhat-actions/common/pull/108), [#120](https://github.com/redhat-actions/common/pull/120), [#126](https://github.com/redhat-actions/common/pull/126), [#132](https://github.com/redhat-actions/common/pull/132)
- Bump `webpack-cli` from 7.2.1 to 7.3.1 in `action-io-generator`. [#97](https://github.com/redhat-actions/common/pull/97), [#106](https://github.com/redhat-actions/common/pull/106), [#131](https://github.com/redhat-actions/common/pull/131)
- Bump `eslint` from 10.7.0 to 10.16.0 in `action-io-generator`. [#96](https://github.com/redhat-actions/common/pull/96), [#107](https://github.com/redhat-actions/common/pull/107), [#118](https://github.com/redhat-actions/common/pull/118), [#127](https://github.com/redhat-actions/common/pull/127), [#133](https://github.com/redhat-actions/common/pull/133)
- Bump `typescript-eslint` from 8.65.0 to 8.74.0 in `action-io-generator`. [#105](https://github.com/redhat-actions/common/pull/105), [#124](https://github.com/redhat-actions/common/pull/124), [#134](https://github.com/redhat-actions/common/pull/134)
- Bump `@types/node` from 26.1.1 to 26.6.11 in `action-io-generator` and `bundle-verifier`. [#95](https://github.com/redhat-actions/common/pull/95), [#99](https://github.com/redhat-actions/common/pull/99), [#103](https://github.com/redhat-actions/common/pull/103), [#109](https://github.com/redhat-actions/common/pull/109), [#116](https://github.com/redhat-actions/common/pull/116), [#119](https://github.com/redhat-actions/common/pull/119), [#123](https://github.com/redhat-actions/common/pull/123), [#128](https://github.com/redhat-actions/common/pull/128), [#129](https://github.com/redhat-actions/common/pull/129), [#130](https://github.com/redhat-actions/common/pull/130)
- Bump `@redhat-actions/tsconfig` and `@redhat-actions/webpack-config` in `action-io-generator`. [#115](https://github.com/redhat-actions/common/pull/115), [#117](https://github.com/redhat-actions/common/pull/117)

## [v2.1.0] - 2026-07-28

### Added

- New podman-entitlement action.

### Security

- Add CODEOWNERS and enforce least-privilege permissions in CI workflows.

## [v2.0.0] - 2026-07-22

### Breaking Changes

- Upgrade to TypeScript 6 and Node 24 runtime.
- Migrate action-io-generator from ESLint 8 to ESLint 10 with typescript-eslint v8.
- Update `actions/checkout` from v2 to v7 and `actions/setup-node` from v4 to v7.

### Added

- Add `--lineWrap` option to action-io-generator.
- Add community files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY) and AI agent documentation (AGENTS.md).

### Fixed

- Fix commit-data action on Alpine 3.21.
- Fix bugs and incorrect metadata found during pre-release review.
- Fix deprecated action features in CI workflows.

### Changed

- Overhaul dependencies for Node 24 compatibility.
- Update shared configuration packages for Node 20+.
- Modernize CI workflows across all components.
- Bump webpack-cli to 7.2.1, js-yaml to 5.2.1, and @types/node to 26.1.1.

## [v1.2.0] - 2022-12-24

### Changed

- Update commit-data Dockerfile and entrypoint.sh.
- Update dependencies across all packages.
- Add npm version command to action-io-generator.

## [v1.1.0] - 2021-02-25

### Added

- Add `working_directory` input to commit-data action (#26).

## [v1.0.0] - 2021-02-08

### Added

- Initial release of action-io-generator: generates TypeScript enums from `action.yml` inputs and outputs.
- Initial release of bundle-verifier: verifies committed dist bundles are up to date.
- Initial release of commit-data: extracts HEAD commit metadata as action outputs.
- Shared configuration packages: `@redhat-actions/tsconfig`, `@redhat-actions/eslint-config`, `@redhat-actions/webpack-config`.

[Unreleased]: https://github.com/redhat-actions/common/compare/v2.1.1...HEAD
[v2.1.1]: https://github.com/redhat-actions/common/compare/v2.1.0...v2.1.1
[v2.1.0]: https://github.com/redhat-actions/common/compare/v2.0.0...v2.1.0
[v2.0.0]: https://github.com/redhat-actions/common/compare/v1.2.0...v2.0.0
[v1.2.0]: https://github.com/redhat-actions/common/compare/v1.1.0...v1.2.0
[v1.1.0]: https://github.com/redhat-actions/common/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/redhat-actions/common/releases/tag/v1.0.0
