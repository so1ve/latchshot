# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.1](https://github.com/so1ve/latchshot/compare/v0.4.0...v0.4.1) - 2026-12-28

### Other

- *(deps)* lock file maintenance ([#50](https://github.com/so1ve/latchshot/pull/50))
- *(deps)* lock file maintenance ([#49](https://github.com/so1ve/latchshot/pull/49))
- *(deps)* lock file maintenance ([#48](https://github.com/so1ve/latchshot/pull/48))
- *(deps)* update rust crate notify-rust to v4.19.1 ([#47](https://github.com/so1ve/latchshot/pull/47))
- *(deps)* lock file maintenance ([#46](https://github.com/so1ve/latchshot/pull/46))
- *(deps)* update rust crate serde to v1.0.230 ([#43](https://github.com/so1ve/latchshot/pull/43))
- *(deps)* lock file maintenance ([#44](https://github.com/so1ve/latchshot/pull/44))
- *(deps)* lock file maintenance ([#42](https://github.com/so1ve/latchshot/pull/42))
- *(deps)* update rust crate clap to v4.6.10 ([#40](https://github.com/so1ve/latchshot/pull/40))

## [0.4.0](https://github.com/so1ve/latchshot/compare/v0.3.0...v0.4.0) - 2026-11-23

### Added

- *(niri)* remove legacy fallback path and my fork; superceded by
- explicitly return `Selection::Output` variant to identify a fullscreen capture

### Fixed

- move around overlay instead of re-rendering pixels to bypass

### Other

- *(deps)* update rust crate anyhow to v1.0.105 ([#39](https://github.com/so1ve/latchshot/pull/39))
- *(deps)* lock file maintenance ([#38](https://github.com/so1ve/latchshot/pull/38))
- pin firn@v1 and push explicit build outputs
- migrate binary cache from oranc to firn
- *(deps)* update rust crate clap to v4.6.9 ([#36](https://github.com/so1ve/latchshot/pull/36))
- *(deps)* update rust crate clap to v4.6.8 ([#35](https://github.com/so1ve/latchshot/pull/35))
- *(deps)* lock file maintenance ([#34](https://github.com/so1ve/latchshot/pull/34))
- migrate Nix cache to GHCR
- *(deps)* lock file maintenance ([#33](https://github.com/so1ve/latchshot/pull/33))
- *(deps)* update rust crate notify-rust to v4.19.0 ([#32](https://github.com/so1ve/latchshot/pull/32))
- *(deps)* lock file maintenance ([#30](https://github.com/so1ve/latchshot/pull/30))
- *(deps)* lock file maintenance ([#28](https://github.com/so1ve/latchshot/pull/28))
- reduce clippy noise
- add features gates for compositor integrations
- *(deps)* lock file maintenance ([#27](https://github.com/so1ve/latchshot/pull/27))
- *(deps)* lock file maintenance ([#25](https://github.com/so1ve/latchshot/pull/25))
- *(deps)* update rust crate serde_json to v1.0.154 ([#24](https://github.com/so1ve/latchshot/pull/24))
- *(deps)* update rust crate serde_json to v1.0.152 ([#23](https://github.com/so1ve/latchshot/pull/23))
- *(deps)* update rust crate notify-rust to v4.18.2 ([#22](https://github.com/so1ve/latchshot/pull/22))
- *(deps)* lock file maintenance ([#21](https://github.com/so1ve/latchshot/pull/21))
- remove reductant build step
- *(deps)* lock file maintenance ([#20](https://github.com/so1ve/latchshot/pull/20))
- *(deps)* update rust crate notify-rust to v4.18.1 ([#19](https://github.com/so1ve/latchshot/pull/19))
- *(deps)* lock file maintenance ([#18](https://github.com/so1ve/latchshot/pull/18))
- *(deps)* update rust crate clap to v4.6.7 ([#17](https://github.com/so1ve/latchshot/pull/17))
- *(deps)* lock file maintenance ([#15](https://github.com/so1ve/latchshot/pull/15))
- bump rust-overlay and fmt
- use nightly rust
- simplify code

## [0.3.0](https://github.com/so1ve/latchshot/compare/v0.2.5...v0.3.0) - 2026-09-08

### Added

- *(capture)* support native wayland window capture protocol

### Fixed

- do not send multiple notifications

### Other

- *(deps)* lock file maintenance ([#14](https://github.com/so1ve/latchshot/pull/14))
- add workflow examples

### Added

- capture clicked windows through native Wayland or Niri paths to preserve transparent corners, with `--prefer-crop` to use the frozen desktop instead

## [0.2.5](https://github.com/so1ve/latchshot/compare/v0.2.4...v0.2.5) - 2026-08-21

### Added

- display absolute path in notification
- allow disabling desktop notifications

### Fixed

- *(overlay)* reattach solid surface buffers on every redraw

### Other

- publish binaries when releasing

## [0.2.4](https://github.com/so1ve/latchshot/compare/v0.2.3...v0.2.4) - 2026-08-21

### Added

- allow combining multiple output destinations

### Fixed

- *(overlay)* prevent input events from leaking to underlying apps
- *(capture)* avoid extra pixels from floating-point rounding

### Other

- rename `write` to `write_to_targets`
- simply loop over targets instead of generating specific messages

### Added

- allow file, standard output, and clipboard destinations to be combined

## [0.2.3](https://github.com/so1ve/latchshot/compare/v0.2.2...v0.2.3) - 2026-08-19

### Added

- *(niri)* add env var to force fallback reconstruction

### Fixed

- avoid running multiple latchshot instances
- *(niri)* ignore spurious edge fragments in fallback
- *(niri)* recover partially offscreen windows in fallback

### Other

- add ai usage disclosure
- mention limitations about upstream niri support
- use webp demo
- update demo video
- add demo

## [0.2.2](https://github.com/so1ve/latchshot/compare/v0.2.1...v0.2.2) - 2026-08-17

### Fixed

- *(niri)* fall back when `WindowGeometries` is rejected

### Other

- add binary build

## [0.2.1](https://github.com/so1ve/latchshot/compare/v0.2.0...v0.2.1) - 2026-08-17

### Added

- add fallback path for upstream niri

### Other

- add nix ci

## [0.2.0](https://github.com/so1ve/latchshot/compare/v0.1.1...v0.2.0) - 2026-08-17

### Added

- support capturing full screen using `F`
- remove corners to align with actual capture output
- [**breaking**] automatically select capture backend and remove `wlr-capture`

## [0.1.1](https://github.com/so1ve/latchshot/compare/v0.1.0...v0.1.1) - 2026-08-17

### Added

- dedicated compositor backends for hyprland, mango and sway
- provide a fallback backend
- packaging for nix

### Other

- install missing dependencies
- add ci and release workflows
- link to docs.rs
- correct terms
- configure renovate ([#1](https://github.com/so1ve/latchshot/pull/1))
- update comment
- remove interior mutability to align with existing IPCs
- remove slop
- use `swaps_axes`
- reduce useless code
- add README
- init
