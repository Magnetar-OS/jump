# Changelog — jump-core

All notable changes to the `jump-core` crate are documented here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the crate
follows [Semantic Versioning](https://semver.org/). The `jump` application
keeps its own changelog at the repository root.

## [3.0.1] - 2026-12-26

### Changed

- The minimum supported Rust version is 1.101.0, raised from 1.100.1.

## [3.0.0] - 2026-12-16

### Changed

- **Breaking:** reads and writes its indexes through rusqlite 0.44 (bundled
  SQLite). `content::Error` carries a rusqlite 0.44 `rusqlite::Error`, and an
  application linking rusqlite itself has to be on 0.44 too.

## [2.1.5] - 2026-11-28

### Changed

- The minimum supported Rust version is 1.100.1, raised from 1.100.0.

## [2.1.4] - 2026-11-21

### Changed

- Reads and writes its indexes through rusqlite 0.43 (bundled SQLite). An
  application linking rusqlite itself has to be on 0.43 too.
- The minimum supported Rust version is 1.100.0, raised from 1.99.1.

## [2.1.0] - Unreleased

Prepared, not yet published to crates.io.

### Added

- `content::disk_usage`, the bytes a content index occupies on disk with its
  write-ahead log.
- `content::clear`, which deletes a content index — database, write-ahead
  log and shared-memory file — and returns the bytes freed.

## [2.0.0] - 2026-09-29

### Changed (breaking)

- `plugin::Manifest::timeout` takes the keyword the plugin currently answers
  to. Without one, `timeout_ms` can only lower the 180 ms interactive
  default; only a keyworded plugin may take up to 3 s.
- `plugin::scaffold(root, name)` takes the plugin root rather than the
  finished directory, derives the directory from the name, and returns the
  directory and keyword. A name that cannot name a directory inside the root
  is refused with `InvalidInput`.

### Added

- `plugin::PluginHost::roots`, the discovery roots in shadowing order.
- `plugin::PluginHost::replace_plugins`, which takes a fresh discovery while
  keeping the disabled set and keyword overrides.
- `plugin::is_keyword` and `plugin::scaffold_keyword`.
- `PartialEq` and `Eq` for `plugin::Manifest` and `plugin::Plugin`.

### Fixed

- A plugin query that overruns its deadline or the 1 MiB output cap, or is
  abandoned by dropping its future, kills the plugin's whole process group.
  The output cap is enforced while reading, not after buffering everything.
- `plugin::lint` runs the query through the same limits as the host.
- `plugin::scaffold` escapes the name in the manifest and the sample script.

## [1.0.0] - 2026-09-10

Earlier releases (1.0.0, 0.1.1, 0.1.0) predate this file; see the git
history.
