# Changelog

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-08

### Changed

- First release on the package registries: `rhythm-units` on [crates.io](https://crates.io/crates/rhythm-units) and [PyPI](https://pypi.org/project/rhythm-units/), and `@chethandvg/rhythm-units` on [npm](https://www.npmjs.com/package/@chethandvg/rhythm-units). No function and no result has changed since 0.1.0.
- The Python package comes as wheels for Linux (x86-64 and arm64), macOS (Intel and Apple silicon) and Windows (x86-64), and as a source package. The wheels and the npm package now carry the LICENSE and NOTICE files.
- The npm package has two builds, each with TypeScript declarations: one for Node, ready as soon as it is loaded, and one for browsers under `/web`.
- A release now runs the repository's whole ci and builds every package before it uploads anything: the crate is built from its packaged form, each wheel and the source package are installed alone and the Python tests run against them, and the npm package is installed alone and loaded. ci does the same on every push, with one wheel.

## [0.1.0] - 2026-11-07

### Added

- Rust functions for period, frequency and bpm conversions and for time scaling: `hz_from_period`, `period_from_hz`, `hz_from_period_minutes`, `bpm_from_hz`, `hz_from_bpm`, `scale_frequency`, `scale_period`, `speedup_for` and `ratio`. Every input and result is checked to be finite and positive.
- Python (PyO3) and WebAssembly bindings with the same function names.
- 38 golden vectors, computed exactly with rational arithmetic, checked in all three implementations.
- Lean 4 proofs of 10 claims, including the time-scaling theorem and the invariance of frequency ratios under any speed-up.
