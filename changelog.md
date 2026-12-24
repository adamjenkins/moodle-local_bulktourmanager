# Changelog

All notable changes to this plugin are documented in this file, following
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.4] - 2026-12-24

### Added

- `importer::check_zip_limits()`: `import.php` refuses a zip of more than 500
  entries or 20 MB unpacked before extracting it.

### Changed

- `amd/src/bulkactions.js` carries the standard Moodle licence banner.

### Fixed

- `toggler::set_enabled_for_ids()` skips tours already in the requested state,
  so they are neither saved again nor counted.
- The bulk filters form returns the number of tours saved, not the number of ids
  submitted.

## [0.1.3] - 2026-11-10

### Added

- Plugin icon (`pix/icon.svg`) for the admin plugins page.
- Camp listing screenshots (`.camp/screenshots/01-06`) with captions in
  `.camp/listing.yml`.

### Changed

- `amd/src/bulkactions.js` reads `wwwroot` and `sesskey` from `core/config`
  instead of the legacy `M.cfg` global; `amd/build` rebuilt. Behaviour is
  unchanged.

## [0.1.2] - 2026-10-04

### Changed

- Maturity raised from Alpha to Beta.
- Continuous integration tests against the released Moodle 5.3
  (MOODLE_503_STABLE) instead of Moodle's development branch.
- composer.json: the moodle/moodle requirement uses a caret constraint, so later
  Moodle 5.x releases are no longer excluded.

## [0.1.1] - 2026-10-04

First tagged release.

### Added

- Bulk import, export and delete for user tours on the existing
  *Site administration > Appearance > User tours* page.
- Bulk enable/disable of selected tours, and a bulk "Edit filters" dialog that
  changes only the filters you tick, on every selected tour.
- Moodle 5.3 support declared.
- Camp registry release workflow and listing manifest.

### Fixed

- Bulk import validates each tour JSON file and reports a malformed one as a
  failure instead of passing it to core (which emitted PHP warnings).
- The bulk Import button now appears even when no tours exist.
- Toolbar buttons use the Bootstrap 5 `me-2` margin class instead of the
  deprecated `mr-2`.
