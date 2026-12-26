# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

The first version that others can use.

### Added

- `tree`: a store of elements behind handles that never find the wrong element.
- `buffer`: `FrameList`, a list with a fixed capacity that takes no new memory after it is made.
- `words`: numbers, counts and sizes as UTF-16 text.
- `steps`: a count of loop steps that exists only in proofs.
- `measure`: the least, the middle and the largest of several measurements.
- `patterns`: small examples of common promises.
- `bisect` and `search`: two proved programs that search a sorted list.
- `examples/tour`: one program that calls each library.
- The Apache License 2.0.

### Changed

- The crates lie in `crates/`. If your project finds them through `crates.paths`, list `crates/` there instead
  of `rattle/`.
