# Changelog

All notable changes to `ms_timeline` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-13

### Added

- Timeline events can be translated: the event TCA now defines the language fields (`sys_language_uid`, `l10n_parent`, `l10n_diffsource`) and a Language tab in the backend form.
- TYPO3 v14 extension metadata in `composer.json`: the description is prefixed with the extension title ("Timeline - …"), which TYPO3 v14 uses as the extension title, and `extra.typo3/cms` now carries `version` and `Package.providesPackages`, replacing the deprecated `ext_emconf.php` data.
- GitHub Actions CI aligned with `typo3-mcp-server`: PHPStan matrix over PHP 8.3/8.4 × TYPO3 13.4/14.3, Composer dependency audit and PHPCS.
- `.gitattributes` excluding development files from distribution archives.

### Changed

- Development dependencies (PHPStan and its extensions, PHPUnit, ShipMonk rules, Slevomat coding standard) updated to their newest versions installable on PHP 8.3.

### Fixed

- PHPCS ruleset now uses the `MarekSkopal\MsTimeline` root namespace instead of one copied from `ms_pricing`.

### Security

- Minimum TYPO3 version raised from 13.4.24 / 14.1.0 to 13.4.40 / 14.3.12, because TYPO3 13.4.39 / 14.3.11 and older are affected by published security advisories (latest batch 2026-11-17, e.g. CVE-2026-125161).

## [1.0.0] - 2026-03-15

Initial release of the Timeline extension for TYPO3.

### Added

- **Timeline** content element plugin (`TimelineController::list`) rendering events as a responsive two-column timeline with alternating left/right cards along a central vertical line.
- `Event` domain model with title, optional subtitle, perex, RTE description, required *date from* and optional *date to*; TCA and an `EventRepository` that lists events by date, newest first.
- TypoScript Site Set **Timeline** with overridable template, partial and layout paths and a minimal stylesheet.
- Backend language labels in English, Czech and German.

### Requirements

- PHP 8.3 or newer.
- TYPO3 13.4 or 14.x.

[1.0.1]: https://github.com/marekskopal/typo3-timeline/releases/tag/v1.0.1
[1.0.0]: https://github.com/marekskopal/typo3-timeline/releases/tag/v1.0.0
