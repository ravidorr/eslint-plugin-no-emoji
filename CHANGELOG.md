# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.31] - 2026-12-31

### Security

- Updated the `glob` dev dependency override to 15.0.14 or later to address GHSA-w4g8-mp59-hhc3, GHSA-ph72-6qx5-m2gq, GHSA-c2rc-mfgr-7g6v and GHSA-hp5p-9wvv-f553.

## [2.0.30] - 2026-12-31

### Security

- Updated the `minimatch` dev dependency to 11.0.31 to address GHSA-p9q2-3w37-w9wr.

## [2.0.29] - 2026-12-28

### Changed

- Updated dev dependencies (2 updates via Dependabot).

## [2.0.28] - 2026-12-21

### Changed

- Updated dev dependencies (3 updates via Dependabot).

## [2.0.27] - 2026-12-04

### Security

- Pinned the `minimatch` dev dependency to 11.0.1 or later to address GHSA-g3hv-75wg-m249.

## [2.0.26] - 2026-12-04

### Security

- Pinned the `glob` dev dependency used by Jest to 14.0.6 or later to address GHSA-qxr8-q827-836c.

## [2.0.25] - 2026-12-04

### Security

- Updated the `cross-spawn` dev dependency to 7.1.2 to address GHSA-ghv9-86vm-4v8m.

## [2.0.24] - 2026-12-02

### Changed

- Updated `eslint-plugin-n` and `lint-staged` dev dependencies.

## [2.0.23] - 2026-11-24

### Changed

- Updated `eslint` and `lint-staged` dev dependencies.

## [2.0.22] - 2026-11-09

### Changed

- Updated `eslint` and `globals` dev dependencies.

## [2.0.21] - 2026-10-28

### Changed

- Updated `eslint` and `eslint-plugin-n` dev dependencies.

## [2.0.20] - 2026-10-13

### Changed

- Updated transitive `js-yaml` dependency.

## [2.0.19] - 2026-10-13

### Changed

- Updated transitive `brace-expansion` dependency.

## [2.0.18] - 2026-10-13

### Changed

- Updated `@humanfs/node` dependency.

## [2.0.17] - 2026-10-13

### Changed

- Updated `eslint-plugin-n` to 18.4.1.

## [2.0.16] - 2026-10-13

### Changed

- Updated `lint-staged` to 17.6.0.

## [2.0.15] - 2026-10-13

### Changed

- Updated `emoji-regex` to 11.0.0.

## [2.0.14] - 2026-10-13

### Changed

- Updated `@eslint/js` to 10.0.1.

## [2.0.13] - 2026-10-13

### Changed

- Updated ESLint to 10.12.0.

## [2.0.12] - 2026-10-13

### Changed

- Updated dev dependencies (eslint, jest, and related packages).

## [2.0.11] - 2026-10-13

### Changed

- Updated the `actions/checkout` GitHub Action.

## [2.0.10] - 2026-10-13

### Changed

- Updated the `actions/setup-node` GitHub Action.

## [2.0.9] - 2026-10-13

### Changed

- Updated the Codecov GitHub Action.

## [2.0.8] - 2026-10-13

### Changed

- Updated `@babel/core` dependency.

## [2.0.7] - 2026-10-13

### Changed

- Updated transitive `flatted` dependency.

## [2.0.6] - 2026-10-12

### Changed

- Updated transitive `minimatch` dependency.

## [2.0.5] - 2026-10-12

### Changed

- Updated transitive `picomatch` dependencies.

## [2.0.4] - 2026-10-11

### Changed

- Reorganize README badge rows.

## [2.0.3] - 2026-10-08

### Added

- Added release metadata validation and guarded npm trusted publishing for approved pull requests.

## [2.0.2] - 2026-01-08

### Fixed

- Added missing `@eslint/js` recommended rules to flat config (restores core ESLint rules like `no-undef`, `no-dupe-keys`, etc.)

## [2.0.1] - 2026-01-08

### Fixed

- Corrected minimum Node.js version to 18.18.0 (matches ESLint 9 requirements)

## [2.0.0] - 2026-01-08

### Changed

- **BREAKING**: Package is now ESM-only. Use `import` instead of `require()`
- **BREAKING**: Minimum Node.js version is now 18.18.0 (was 16.0.0)
- Upgraded to ESLint 9 flat config for internal linting
- Upgraded Jest from v29 to v30
- Upgraded eslint-plugin-eslint-plugin from v6 to v7

### Added

- Pre-commit hooks with Husky and lint-staged to enforce code quality
- ESM exports field in package.json

## [1.0.0] - 2026-01-08

### Added

- Initial release
- `no-emoji` rule to disallow emoji characters in string literals and template literals
- Support for ESLint 8.x (legacy config) and ESLint 9.x (flat config)
- Comprehensive detection of all emoji types:
  - Face emojis (smileys, emotions)
  - Hand gestures
  - Hearts and symbols
  - Animals and nature
  - Food and drink
  - Flags (country flags)
  - Emoji with skin tone modifiers
  - ZWJ (Zero Width Joiner) sequences
  - Keycap emojis
- Pre-configured recommended configs for both legacy and flat config formats

[Unreleased]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.31...HEAD
[2.0.31]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.30...v2.0.31
[2.0.30]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.29...v2.0.30
[2.0.29]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.28...v2.0.29
[2.0.28]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.27...v2.0.28
[2.0.27]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.26...v2.0.27
[2.0.26]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.25...v2.0.26
[2.0.25]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.24...v2.0.25
[2.0.24]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.23...v2.0.24
[2.0.23]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.22...v2.0.23
[2.0.22]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.21...v2.0.22
[2.0.21]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.20...v2.0.21
[2.0.20]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.19...v2.0.20
[2.0.19]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.18...v2.0.19
[2.0.18]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.17...v2.0.18
[2.0.17]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.16...v2.0.17
[2.0.16]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.15...v2.0.16
[2.0.15]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.14...v2.0.15
[2.0.14]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.13...v2.0.14
[2.0.13]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.12...v2.0.13
[2.0.12]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.11...v2.0.12
[2.0.11]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.10...v2.0.11
[2.0.10]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.9...v2.0.10
[2.0.9]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.8...v2.0.9
[2.0.8]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.7...v2.0.8
[2.0.7]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.6...v2.0.7
[2.0.6]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/ravidorr/eslint-plugin-no-emoji/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/ravidorr/eslint-plugin-no-emoji/releases/tag/v1.0.0
