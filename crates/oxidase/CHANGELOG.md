# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.12](https://github.com/techton7/oxidase/compare/oxidase-v0.4.11...oxidase-v0.4.12) - 2026-12-03

### Other

- *(readme)* align unified Web/Blitz runtime positioning and remove internal oxidase-native-runner

## [0.1.5](https://github.com/techton7/oxidase/compare/oxidase-v0.1.4...oxidase-v0.1.5) - 2026-09-22

### Added

- add optional `blitz-host` Cargo feature integrating native live-window debug control
- add `HostedRootWrapper`, `init_debug_control_if_available()`, and `is_debug_control_active()` to `launch` module

## [0.1.4](https://github.com/techton7/oxidase/compare/oxidase-v0.1.3...oxidase-v0.1.4) - 2026-09-21

### Added

- implement high-level ergonomic prelude (`use_frame`, `next_frame`, `FrameInfo`) with low-level runtime control isolated in `oxidase::frame::*`
- add zero-wiring hosted native frame loop support via `#[oxidase::main]` and `oxidase-native-runner`

## [0.1.3](https://github.com/techton7/oxidase/compare/oxidase-v0.1.2...oxidase-v0.1.3) - 2026-09-20

### Added

- implement dom surface, native manual frame driving, and launch macro

## [0.1.1](https://github.com/techton7/dioxus-js-interop/releases/tag/dioxus-js-interop-v0.1.1) - 2026-09-11

### Added

- *(runtime)* implement lightweight cross-platform geometry runtime (measure_rect, get_viewport)
- initial release v0.1.0 of dioxus-js-bindgen

### Other

- evolve repository and crates to dioxus-js-interop
- v0.1.1 - document selective wildcard import pattern and community links
