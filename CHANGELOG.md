# Changelog

All notable changes to Motion Foundry are documented in this file.
Releases are tagged on the `main` branch; `prod` tracks the latest confirmed release commit.

## [v1.1.0] — 2026-11-16

### Added

- **Project save**: current configuration (text, data, style and uploaded images) persists to the
  browser's IndexedDB via a new `dist/storage.js` module (50-project cap, rename/delete on-device).
- **Custom duration slider** (1–10 s, 0.5 s step) replaces the fixed 2/3/5 s select.
- **Undo/redo**: 60-snapshot history with automatic coalescing for text and slider input;
  `Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z` (`Ctrl+Y`) shortcuts and toolbar buttons.
- **Offline PWA**: `manifest.webmanifest`, `icon.svg` and a network-first service worker
  (`dist/sw.js`) so the workbench stays usable without internet once installed.
- **WebMCP browser AI tools**: `describe_template`, `export_motion` and `resolve_export`
  (standalone render, export task-id polling and cancel). Interfaces are dormant until the
  browser exposes `document.modelContext.registerTool`; they were verified via injected tests.
- **Demo GIFs** in README (exported composited animation + workbench workflow capture).
- **Editing-software import guide** in `docs/usage.md` covering 剪映 Pro / Premiere / Resolve / FCP.
- **GitHub Actions CI** (`check` + node tests + full browser regression) on push/PR to `main` & `prod`.
- **Private vulnerability reporting** enabled; `SECURITY.md` updated with the concrete entry path.

### Changed

- `docs/usage.md`: section about working with projects, undo/redo and offline use.
- `SECURITY.md`: data-boundary description now covers IndexedDB project storage and
  service-worker cache scope.
- `docs/development.md`: module table extended (`storage.js`, `webmcp-tools.js`, `sw.js`).
- README re-positioned to emphasize "for video creators, not developers", includes a
  "who it's for / who it's not for" table and MIT commercial-use clarification.

### Fixed

- `exportSequence` rounds frame count (`Math.round(duration × fps)`) so 0.5 s duration steps
  produce integer frame counts.
- `export_motion` runtime validation now enforces text-field length limits (title ≤ 40,
  subtitle ≤ 70, body ≤ 180, badge ≤ 20) in addition to the declarative schema.
- QA determinism check uses a ±1 LSB tolerance (≤ 1 % affected pixels) because Chrome ≥ 157
  introduces unavoidable sub-pixel rasterisation noise between identical renders.

## [v1.0.0] — 2026-10-11

### Added

- Initial public release.
  [Release notes](https://github.com/william0116/motion-foundry/releases/tag/v1.0.0)

[Unreleased]: https://github.com/william0116/motion-foundry/compare/v1.1.0...main
[v1.1.0]: https://github.com/william0116/motion-foundry/compare/v1.0.0...v1.1.0
