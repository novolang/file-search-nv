# Changelog

All notable changes to file-search-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — unreleased

The first release, written for the pickers of the editor novim.

### Added

- `filesearch`: the files of a walk searched one step at a time on the
  caller's thread, answering `FileHit` values (path, line, column, text),
  with a bound on the hits and on the text of each.
- `parsearch`: the same search on worker cells, whose hits the main cell
  takes without waiting, a `cancel` that leaves no cell behind, and an
  idle run for a caller that keeps one run in a variable.

This release requires novo 0.26.13 or later.
