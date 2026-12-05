# Changelog

All notable changes to file-search-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-12-05

A run can be kept and restarted: `idle` and `restart`.  A search that
cannot start answers an error.

### Added

- `parsearch.restart(var run, cfg, mopts, lim, threads)`: cancels the
  search a run holds, joins its workers and aims the run at a new search
  on the same channels.  Each search of a run has a number of its own,
  and `poll` answers only the hits of the current one.
- `parsearch.close(var run)`: gives back the channels of a kept run and
  leaves it idle.

### Changed

- `parsearch.idle()` holds no channel until the run is restarted.
- A run made by `start` gives its channels back when `finish` or
  `cancel` ends it.
- `parsearch.start` answers an error when a channel of the run cannot be
  made.
- Requires file-walk-nv 0.1.1, for `parwalk.restart`.

## 0.1.0 — 2026-12-05

The first release, written for the pickers of the editor novim.

### Added

- `filesearch`: the files of a walk searched one step at a time on the
  caller's thread, answering `FileHit` values (path, line, column, text),
  with a bound on the hits and on the text of each.
- `parsearch`: the same search on worker cells, whose hits the main cell
  takes without waiting, a `cancel` that leaves no cell behind, and an
  idle run for a caller that keeps one run in a variable.

This release requires novo 0.26.13 or later.
