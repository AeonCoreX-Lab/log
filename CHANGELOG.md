# Changelog

All notable changes to `log` are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/). This
package versions independently of the other AeonCoreX-Lab packages;
`VERSION`, `xpm.toml`, and the version pulse in `src/lib.xh` always
agree, and the release workflow refuses a tag that does not match all
three.

Entries go under `[Unreleased]` as the work happens. At release time
`scripts/cut-release.sh` moves them under the version heading and
generates the GitHub release body from them; an empty `[Unreleased]`
fails the release preflight rather than publishing nothing.

## [Unreleased]

## [0.1.2] - 2026-12-13

### Fixed

- Log emission now uses `beam` / `eprint` with an explicit newline; the stdlib `println`/`eprintln` duplicates were removed in XPhage v0.2.0.

### Added

- New helpers in 0.1.1: `log_child` and companions (see API docs),
  verified with the current XPhage 0.1.1 compiler.
- CI and release workflows now use the official
  `xphage-lang/setup-xphage@v1` GitHub Action.
- This release is published to Spore with an Ed25519 signature
  (signed publish); consumers verify it before download.


## [0.1.0] - 2026-12-11

### Added

- First release of `log`, leveled logging for XPhage by AeonCoreX-Lab,
  matching the first stable compiler release (0.1.0).
- Ordered levels `LOG_TRACE` .. `LOG_ERROR` plus `LOG_OFF`, with
  `log_level_name` and case-insensitive `log_parse_level` returning
  `Option<int>` (never a silent default).
- Explicit `Logger` values (no global logger): `log_new`,
  `log_with_level`, `log_from_env`, `log_set_level`,
  `log_set_timestamps`, `log_set_stderr`, `log_enabled`.
- Pure formatting (`log_format_at`, `log_format`) with optional
  timestamp and logger name, and emitting pulses `log_message`,
  `log_trace`, `log_debug`, `log_info`, `log_warn`, `log_error`
  returning whether the line was emitted. Default output is stderr
  with timestamps, keeping stdout clean for program data.
- Logic split across `.xh` modules (`level.xh`, `logger.xh`, `lib.xh`);
  single-file example in `examples/app_log.xp` with `LOG_LEVEL`
  environment control.
- Value-checked test suite (exact format strings, filtering, env
  construction) passing on the transpiler, LLVM, and XIL backends;
  `xpm check` clean; consumer smoke test via XPM path dependency.
- Documentation per the ecosystem specification §7: rich README plus
  `docs/` pages (Getting Started, API Reference, Examples) declared in
  the `[docs]` section of `xpm.toml` for the Spore package page.
- Independent CI and release workflows: latest official XPhage + XPM
  releases (checksum-verified), `xpm check` + tests, tag/VERSION
  preflight, source archive + `SHA256SUMS`, GitHub Release, changelog
  bump bot commit.

### Known gaps

- No file output, rotation, structured/JSON format, per-module
  filtering, or colour. See the README's honest-limitations section.
