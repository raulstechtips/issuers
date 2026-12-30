# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.3.0` to `2.1.1`.

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.2.0` to `1.3.0`.

- [DEVSECOPS-250](https://raulstechtips.atlassian.net/browse/DEVSECOPS-250)
  - Upgrade `jenkins-shared-library` from `1.1.0` to `1.2.0`.

- Hotfix: Upgrade `jenkins-shared-library` from `1.0.0` to `1.1.0`.

### Fixed

## [1.0.0] - 2026-12-12

### Changed
- [DEVSECOPS-245](https://raulstechtips.atlassian.net/browse/DEVSECOPS-245)
    - Fix CHANGELOG format.
    - Update Shared Jenkins Library to 1.0.0

- [DEVSECOPS-239](https://raulstechtips.atlassian.net/browse/DEVSECOPS-239)
    - Set `argo-deploy-targets` and `argo-release-targets` in `project-pipeline-config.yaml`. When `argo-deploy` is on, a `main` build updates `argo/dev/issuers.yaml` in `cluster-config`; a release opens a `cluster-config` pull request for `argo/prod/issuers.yaml`. The library no longer uses `project-name` as a default target.

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/issuers/compare/1.0.0...HEAD
[1.0.0]: https://github.com/raulstechtips/issuers/compare/0.1.0...1.0.0
[0.1.0]: https://github.com/raulstechtips/issuers/releases/tag/0.1.0
