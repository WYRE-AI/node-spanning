## [1.0.4](https://github.com/WYRE-AI/node-spanning/compare/v1.0.3...v1.0.4) (2026-08-25)


### Bug Fixes

* migrate to WYRE-AI org (npm scope, ghcr namespace, registry) ([#42](https://github.com/WYRE-AI/node-spanning/issues/42)) ([d522c24](https://github.com/WYRE-AI/node-spanning/commit/d522c24d1c1f5b1f38959b3b21221bacd88ca51c))

## [1.0.3](https://github.com/wyre-technology/node-spanning/compare/v1.0.2...v1.0.3) (2026-08-13)


### Bug Fixes

* **deps:** re-pin typescript to ^6.0.3 + ignoreDeprecations, add explicit types:node ([#38](https://github.com/wyre-technology/node-spanning/issues/38)) ([30ca411](https://github.com/wyre-technology/node-spanning/commit/30ca4111337edffa445be203d2d51103e66e70fe)), closes [node-kaseya-quote-manager#7](https://github.com/node-kaseya-quote-manager/issues/7) [blackpoint-mcp#44](https://github.com/blackpoint-mcp/issues/44)

## [1.0.2](https://github.com/wyre-technology/node-spanning/compare/v1.0.1...v1.0.2) (2026-05-20)


### Bug Fixes

* packaging exports resolution + lint, Node 22, security ([#2](https://github.com/wyre-technology/node-spanning/issues/2)) ([42580e8](https://github.com/wyre-technology/node-spanning/commit/42580e8f606a9026b20134155b4de4b6b8f0e78f))

## [1.0.1](https://github.com/wyre-technology/node-spanning/compare/v1.0.0...v1.0.1) (2026-05-02)


### Bug Fixes

* switch auth from custom X-Spanning-* headers to HTTP Basic ([606a9f1](https://github.com/wyre-technology/node-spanning/commit/606a9f16862bb0b7bd90d1e37d6628a48e44a231))

# 1.0.0 (2026-05-01)


### Features

* initial SDK scaffold for Spanning Cloud Backup REST API ([6890a69](https://github.com/wyre-technology/node-spanning/commit/6890a69e6eb19e2a2cb90d8e17047e4058aac85b))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Changed

- **Release workflow no longer persists a write-scoped git credential across `npm ci`.** The release job declares `contents: write`, which overrides this repo's read-only default workflow permission, so `actions/checkout`'s default persisted credential was write-scoped and lived in `.git/config` through dependency install, build and test — readable by any compromised dependency lifecycle script. `persist-credentials: false` is semantic-release's own documented GitHub Actions recipe; it authenticates its pushes from `GITHUB_TOKEN` directly and never needed the persisted credential. (CWE-250, flagged by CodeRabbit.)


- Standardized on Node 22: bumped `@types/node` to `^22` and set `tsup` build target to `node22`.

### Added

- Added `CODE_OF_CONDUCT.md` (Contributor Covenant).
