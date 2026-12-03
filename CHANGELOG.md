## 5.1.0 (2026-12-03)
- **chore: fix critical handlebars vulnerability in lockfile**
- **chore: release hardening - code owners, attestation etc**
- **chore: bump actions/create-github-app-token (#82)**
- **feat: Google IMA DAI ad tracking for dash.js (VOD and live) (#72)**

## [5.0.2](https://github.com/newrelic/video-dash-js/compare/v5.0.1...v5.0.2) (2026-10-30)

### Changed

- **Video Core:** Updated the bundled `@newrelic/video-core` dependency to v5.1.1 and pinned it to this exact version (previously `^5.0.1`), so every build uses the same core release.
- **Dependency pinning:** `dependencies` and `devDependencies` are now pinned to the exact versions already resolved in `package-lock.json`, so a fresh install no longer picks up newly published releases of build tooling.

## [5.0.1](https://github.com/newrelic/video-dash-js/compare/v5.0.0...v5.0.1) (2026-08-06)

### Bug fixes

- Updated the bundled `@newrelic/video-core` dependency to v5.0.1, adding Japan (JP) region collector support for Vega/Fire TV tracking.

## [5.0.0] - 2026-07-28

### Added

- **Vega / Fire TV Support:** Added `VegaTracker` for monitoring video playback on Amazon Fire TV (Vega OS) devices. Import via `@newrelic/video-dash/vega`.
- **Browser Entry Point:** Added dedicated `@newrelic/video-dash/browser` import for browser environments.
- **Device Info:** `VegaTracker` accepts optional `deviceInfo` to enrich sessions with device metadata (model, OS version, build, etc.).
- **Regional Endpoint Selection:** Supports `endpoint` values `"US"`, `"EU"`, `"staging"`, and `"GOV"`.

### Changed

- **Package Version:** Bumped to `5.0.0` to reflect Vega platform support and the new browser/vega split entry points.

## [4.1.2] - 2026-06-18

### Added

- **getBitrateByQualityIndex():** New method to retrieve bitrate information by quality index for both dash.js v4 and v5.

### Changed

- **onAdaptation():** Enhanced to extract and pass old and new bitrate values to `sendRenditionChanged()` for better rendition change tracking.

## [4.1.0] - 2026-03-11

### Added

- **contentManifestBitrate:** Maximum combined (video + audio) bitrate from the MPD manifest.
- **contentMeasuredBitrate:** Network bandwidth estimated by the player's ABR algorithm.
- **contentDownloadBitrate:** Effective download throughput calculated from video segment request data.

### Changed

- **contentBitrate:** Now returns video-only bitrate from the active track (excludes audio).
- **contentRenditionBitrate:** Now returns combined video + audio bandwidth of the active rendition.
- **getDashBitrate():** Fixed v4 compatibility — version check now happens before calling v5-only APIs.
- **getManifestBitrate():** Uses `getRepresentationsByType()` on v5+ and `getBitrateInfoListFor()` on v4.

### Fixed

- Removed duplicate `getPlayhead()` method definition.
- Removed `console.log` from `getTrack()` error handler.

### Documentation

- Updated DATAMODEL.md with all five bitrate attribute definitions.
- Updated README.md with QoE configuration options and bitrate metrics table.

## [4.0.1] - 2026-02-17

### Bug Fixes

- **contentBitrate Calculation:** Updated `contentBitrate` to use measured average throughput via `getAverageThroughput()` instead of manifest bandwidth. This provides more accurate real-time bitrate measurements representing actual content consumption rate during playback. Falls back to manifest bitrate if throughput measurement is unavailable.

## [4.0.0] - 2025-07-28

### Changed

- **Standalone Agent:** This tracker now operates independently with its own authorization details, removing the dependency on a browser agent.

## [3.1.0] - 2025-05-27

### Enhancements

- **Publishing to npm:** The package can now be published to npm, making it easily accessible.

### Build

- **Distribution Formats:** Added `cjs`, `esm`, and `umd` builds to the `dist` folder, ensuring compatibility with CommonJS, ES Modules, and UMD module formats.

## [3.0.0] - 2024/01/22

- Updated the Dash.js Tracker to support new event types: VideoAction, VideoAdAction, VideoErrorAction, and VideoCustomAction.

## [0.2.0] - 2024/12/02

### Update

- attributes added [playerName, playerVersion, instrumntaionProvider,instrumntaionVersion, instrumntaionName]

## [0.1.0] -

- First Version
