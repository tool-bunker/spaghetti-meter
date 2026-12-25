# Changelog

All notable changes to Spaghetti Meter are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and releases use [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Bundle Code Buster 1.2.0 and use its matching CI Action. Improved workspace analysis and new advisories may change scan results. The scoring formula is unchanged.

## [0.1.9] - 2026-12-13

### Maintenance

- Audit the desktop Rust lockfile in CI for vulnerabilities and yanked releases. Update Serde and `pin-project-lite` to replace four yanked versions.
- Open the Code Buster link through a dedicated native command, removing the opener plugin and its unused Linux D-Bus dependencies.

## [0.1.8] - 2026-12-13

### Changed

- Bundle Code Buster 1.0.1 and use the matching CI review Action. Scans are faster, and more precise import checks may change scores for Go projects. The scoring formula is unchanged.

### Security

- Update the desktop app’s locked Rust dependencies to address five RustSec advisories in `cookie`, `serde_json` and `url`.

## [0.1.7] - 2026-12-12

### Changed

- Update the bundled Code Buster engine and the CI review Action to 1.0.0. Detection and advisory changes can affect scores. The scoring formula is unchanged.

## [0.1.6] - 2026-11-28

### Added

- Add an independent, report-only CI review using the published Code Buster 0.15.0 Action pinned to its immutable source commit, with visible advisories and downloadable JSON/SARIF reports, without frontend or GUI dependency installation.

### Changed

- Upgrade the bundled, checksum-verified Code Buster engine from 0.14.5 to 0.15.0 and refresh third-party notices. Keep the existing scoring formula unchanged.

## [0.1.5] - 2026-11-17

### Fixed

- Resolve the bowl asset URL with the browser URL API before loading it through Pixi, preserving `localhost` in packaged `tauri://` URLs and preventing startup failure on macOS.
- Preserve asset-loader error messages when a stack trace contains only frames, so startup diagnostics include the failed URL and underlying error.

## [0.1.4] - 2026-11-17

### Changed

- Upgrade the bundled, checksum-verified Code Buster engine from 0.14.4 to 0.14.5 and refresh third-party notices.

### Fixed

- Show the failing startup phase and error instead of leaving a blank window when interface modules, assets, physics, or graphics initialization fails. Render the welcome screen before dismissing the loading message.

## [0.1.3] - 2026-11-16

### Added

- A looping demo GIF and high-resolution welcome/result screenshots in `media/`, linked from the README and captured with the app's renderer using a real Deno scan.

### Changed

- Simplify the README around downloads, usage, and scoring; keep the full formula expandable and centralize engine-development instructions in the contributor guide.
- Simplify distribution guidance and future release notes by removing signing internals and operating-system warning walkthroughs.

### Fixed

- Ad-hoc sign macOS app bundles and bundled executables without an Apple Developer subscription, and verify their signatures in the release workflow. This does not add notarization or remove Gatekeeper warnings.

## [0.1.2] - 2026-11-13

### Changed

- Upgrade the bundled, checksum-verified Code Buster engine from 0.14.3 to 0.14.4, including its latest finding-accuracy improvements and refreshed third-party notices.

### Fixed

- Show **Nothing to measure** with an empty bowl for empty folders, unsupported-language projects, and selections without measurable source code. Hide scores, verdicts, evidence counts, replay, and export controls; retain real zero scores for supported code without findings and preserve scanner errors.

## [0.1.1] - 2026-11-10

### Added

- Final-impact hit-stop, screen flash, score echoes, meter threshold pulses, meter recoil, result evidence counts, and persistent score-category atmosphere.
- Persistent centered Spaghetti Meter branding and a clean result export menu for PNG images, animated GIF replays, and silent WebM or MP4 video replays.
- Contributor setup, verification, pull-request, visual-testing, and Code Buster sidecar guidance in `CONTRIBUTING.md`.
- Explicit host-native Code Buster source builds through `SPAGHETTI_METER_CB_SOURCE`, with separate local cache markers, report-contract validation, and complete bundled-engine runtime dependency notices.

### Changed

- Reduced the supplied gradient-outline `bowl.svg` slightly and replaced the old approximate collider curve with side and flat-base colliders sampled from the artwork. Repositioned the scan cancel control beneath its status and added explicit separation between the score badge and repository label.
- Doubled the base spaghetti serving and per-point strand growth through score 100 while retaining slower growth for overflow scores.
- Reduced the rendered and physical bowl scale from 92% to 84% without changing spaghetti spawn depth, and reduced each rope from 12 to 10 physics particles.
- Synchronized the bottom meter's final value with the score-badge impact, faded the temporary counter before it could reveal the result, corrected the scan-cancel link alignment, and made top-control hints dismiss reliably.
- Increased animated GIF exports from 10 to 20 fps and upgraded the bundled, checksum-verified Code Buster sidecar from 0.13.0 to 0.14.3.
- Changed the score badge to scale from oversized to its final size around one fixed center point, without positional travel or camera-punch drift.
- Replaced the primary folder button's purple/cyan hover with a restrained red state and stabilized GIF capture by rendering immediately before copying the transient WebGL backbuffer.
- Aligned the README's wording with the playful competitive-pasta voice used on Toolbunker's Spaghetti Meter page while retaining the scoring and setup details.
- Replace file-count and absolute-volume scoring with code-line-normalized, per-file/rule/mode density scoring and diminishing repeated-finding contributions. Preserve the 3:1 actionable/advisory weights, all finding categories, raw evidence counts, and the bowl's 100-point reference.
- Require canonical analyzed-code metrics and effective finding modes from verbose Code Buster reports instead of inferring modes from severity or falling back to the previous score.

### Fixed

- Run Linux verification and release builds on Ubuntu 24.04 to match the glibc 2.39 minimum required by the bundled Code Buster executable.
- Preserve the sidecar's execution error, exit status or signal, and output when its version check fails instead of reporting every failure as a version mismatch.
- Accept Windows CRLF line endings when validating Cargo package versions and bundled third-party notices.

## [0.1.0]

### Added

- Local repository analysis through a bundled, checksum-verified Code Buster 0.13.0 sidecar.
- Unbounded hybrid spaghetti score that reflects both findings per analyzed file and the absolute finding volume, with repository and version detection, varied verdicts, and playful subverdicts.
- Responsive three-color result meter whose pointer follows the score count through Expected, Overflow, Catastrophe, and 250+ Uncontained states.
- Rapier-powered spaghetti strands, responsive bowl physics, score and verdict stamp impacts, persistent rays, particles, confetti, and reduced-motion behavior.
- Result screenshot sharing through the native share sheet or a user-selected PNG destination.
- Information and third-party license screens with offline Space Grotesk typography and original application artwork.
- Desktop bundles for macOS ARM64, Linux x64, and Windows x64.
- GitHub Actions verification and tag-driven unsigned GitHub Release publishing.
