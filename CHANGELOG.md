# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- build(deps): allow drupal/coder ^9

### Changed
- docs(readme): update the supported Drupal versions
- ci(styles): run code styles jobs on PHP 8.4
- refactor: mark internal classes final and use constructor property promotion
- build(docker): use Drupal 11.3 as default base image
- ci: rename the docker-compose build steps to docker compose
- ci: test Drupal 11.4 as a stable version
- build(docker): use Drupal 11.4 as default base image
- ci: run Upgrade Status on Drupal 11.4
- docs(gitlab-ci): refresh outdated Drupal versions in comments
- ci: test Drupal 11.5 as a stable version
- build(docker): use Drupal 11.5 as default base image
- ci: run Upgrade Status on Drupal 11.5
- ci(gitlab): always run the next minor Drupal version
- docs(gitlab-ci): refresh outdated Drupal versions in comments
- ci: use the upgrade-status:analyze command name

### Removed
- ci: remove PhpDeprecationDetector (phpdd) job, tool and docs

### Fixed
- fix(ci): use the PHPMD 3 `analyze` command
- fix(phpcs): remove the stray `>` after the exclude patterns

## [2.0.9] - 2026-09-17
### Fixed
- fix: add 'codesniffer' to cspell ignore wordlist

### Changed
- refactor: convert hook_cron() to an OOP hook implementation using the #\[Hook] attribute

## [2.0.8] - 2026-04-29
### Added
- add experimental coverage of Drupal 11.4

### Changed
- add PHPUnit 10 PHP attributes (`#[RunTestsInSeparateProcesses]`) to all test classes
- replace deprecated PHPUnit any() invocation matcher with direct method stubs
- run upgrade-status against Drupal 11.3
- allow tests without expectation using a Mock
- add PHPUnit 10 PHP attributes (`#[DataProvider]`) to all test classes using dataProvider annotation
- add PHPUnit 10 PHP attributes (`#[Group]`) to all test classes

## [2.0.7] - 2026-02-13
### Added
- add official support of drupal 10.6
- add official support of drupal 11.3

### Changed
- deprecation Notice: Method ReflectionProperty::setAccessible() is deprecated since 8.1

## [2.0.6] - 2025-11-07
### Added
- add official support of drupal 10.5
- add official support of drupal 11.2

### Removed
- drop coverage of Drupal 10.0.x
- drop coverage of Drupal 10.1.x
- drop coverage of Drupal 10.2.x
- drop coverage of Drupal 10.3.x
- drop coverage of Drupal 10.4.x

## [2.0.5] - 2025-05-15
### Removed
- drop support of Drupal 9.x
- remove scanning CSS/JS with phpcs (deprecated and support will be removed in PHP_CodeSniffer 4.0)

## [2.0.4] - 2025-03-20
### Added
- add official stable support for drupal 10.4
- add official stable support for drupal 11.1

## [2.0.3] - 2024-08-20
### Changed
- upgrade Docker Database mariadb 10.3.8 -> 10.6

### Fixed
- fix obsolete docker-compose command in CIs

### Added
- add official support of drupal 11.0

## [2.0.2] - 2024-06-27
### Added
- add tests with drupal 10.3
- add configuration settings `timesup.settings.resolvers` to enable or disable resolvers.
- add cpsell project words for Gitlab-CI

## [2.0.1] - 2024-03-01
### Fixed
- fix usage of deprecated getMockBuilder by createMock
- fix phpcs use statements should be sorted alphabetically - Issue #3373568 by nitin_lama, roshni27, aayushmankotia, Satish_kumar, wengerk
- add missing call to parent::setUp() on tests
- fix deprecation creation of dynamic property

### Added
- add Drupal GitlabCI
- add coverage of Drupal 10.2.x
- add coverage of Drupal 11.0-dev

### Removed
- drop tests support on Drupal <= 9.4

## [2.0.0] - 2022-12-16
### Changed
- new Dev branch following the new new tag semver of Drupal

## [1.1.0] - 2022-12-16
### Fixed
- fix Issue #3318856 by solantoast: The 'core_version_requirement' constraint (^9) requires the 'core' key not be set
- fix call to deprecated method setMethods()
- fix passing null to parameter #1 () of type string is deprecated

### Added
- add support Drupal 9.5
- add official support of drupal 9.5 & 10.0

### Removed
- drop support of drupal below 9.3.x

### Changed
- re-enable PHPUnit Symfony Deprecation notice

## [1.0.0] - 2022-10-21
### Added
- add midnight resolver
- add dependabot for Github Action dependency
- add support Drupal 9.4 & 9.5
- add upgrade-status check

### Changed
- replace drupal_ti by wengerk/drupal-for-contrib
- move changelog format in order to use Keep a Changelog standard

### Removed
- disable symfony deprecations helper on phpunit
- drop support Drupal 8.8
- remove satackey/action-docker-layer-caching on Github Actions
- drop support of drupal below 9.0

## [1.0.0-alpha1] - 2020-03-27
### Added
- init module

[Unreleased]: https://github.com/antistatique/drupal-timesup/compare/2.0.9...HEAD
[2.0.9]: https://github.com/antistatique/drupal-timesup/compare/2.0.8...2.0.9
[2.0.8]: https://github.com/antistatique/drupal-timesup/compare/2.0.7...2.0.8
[2.0.7]: https://github.com/antistatique/drupal-timesup/compare/2.0.6...2.0.7
[2.0.6]: https://github.com/antistatique/drupal-timesup/compare/2.0.5...2.0.6
[2.0.5]: https://github.com/antistatique/drupal-timesup/compare/2.0.4...2.0.5
[2.0.4]: https://github.com/antistatique/drupal-timesup/compare/2.0.3...2.0.4
[2.0.3]: https://github.com/antistatique/drupal-timesup/compare/2.0.2...2.0.3
[2.0.2]: https://github.com/antistatique/drupal-timesup/compare/2.0.1...2.0.2
[2.0.1]: https://github.com/antistatique/drupal-timesup/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/antistatique/drupal-timesup/compare/8.x-1.1...2.0.0
[1.1.0]: https://github.com/antistatique/drupal-timesup/compare/8.x-1.0...8.x-1.1
[1.0.0]: https://github.com/antistatique/drupal-timesup/compare/8.x-1.0-alpha1...8.x-1.0
[1.0.0-alpha1]: https://github.com/antistatique/drupal-timesup/releases/tag/8.x-1.0-alpha1
