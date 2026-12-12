# log

Leveled, formatted logging for the [XPhage](https://github.com/xphage-lang/XPhage)
programming language, by [AeonCoreX-Lab](https://github.com/AeonCoreX-Lab).

A `Logger` is an explicit value — name, minimum level, output choices —
passed to every call. No global logger, no hidden state: two parts of
one program can log at different levels to different streams, formatting
is a pure pulse you can assert on in tests, and every emitting pulse
tells you whether the line was actually written.

## Install

With [XPM](https://github.com/xphage-lang/XPM), the XPhage package manager:

```toml
# xpm.toml
[dependencies]
log = "0.1.0"
```

```xphage
~link "log"
```

Requires XPhage 0.1.0 or later (`xphage_min` in `xpm.toml`).

## Quick start

```xphage
~link "log"

pulse main() -> int {
    shadow logger = log_from_env("app", "LOG_LEVEL")
    log_debug(logger, "starting up")
    log_info(logger, "ready")
    log_warn(logger, "disk space is getting low")
    log_error(logger, "could not reach the update server")
    return 0
}
```

```console
$ ./app
[2026-12-11 12:00:00] [INFO] app: ready
[2026-12-11 12:00:00] [WARN] app: disk space is getting low
[2026-12-11 12:00:00] [ERROR] app: could not reach the update server
$ LOG_LEVEL=debug ./app        # the debug line appears too
$ LOG_LEVEL=error ./app        # only errors
```

Output goes to **stderr** by default, keeping stdout clean for program
data. The full program is in [`examples/app_log.xp`](examples/app_log.xp).

## Levels

Ordered, so filtering is one comparison — a message is emitted when its
level is at or above the logger's minimum:

`LOG_TRACE` (0) · `LOG_DEBUG` (1) · `LOG_INFO` (2) · `LOG_WARN` (3) ·
`LOG_ERROR` (4) · `LOG_OFF` (5, silences a logger completely)

`log_parse_level("debug")` parses names case-insensitively (and accepts
`"warning"`) returning `Option<int>` — `None` for anything unrecognised,
never a silent default.

## API at a glance

Levels and formatting (`src/level.xh`, pure):

- `LOG_TRACE`, `LOG_DEBUG`, `LOG_INFO`, `LOG_WARN`, `LOG_ERROR`, `LOG_OFF`
- `log_level_name(level) -> str`
- `log_parse_level(s) -> Option<int>`
- `log_format_at(name, level, message, timestamp) -> str` — exact line shape, testable

Loggers (`src/logger.xh`):

- `log_new(name) -> Logger` — INFO, timestamps on, stderr
- `log_with_level(name, min_level) -> Logger`
- `log_from_env(name, env_var) -> Logger` — level from an environment variable, INFO fallback
- `log_set_level(logger, level)`, `log_set_timestamps(logger, bool)`, `log_set_stderr(logger, bool)`
- `log_enabled(logger, level) -> bool`
- `log_format(logger, level, message) -> str`
- `log_message(logger, level, message) -> bool` — true when emitted
- `log_trace` / `log_debug` / `log_info` / `log_warn` / `log_error` `(logger, message) -> bool`
- `log_version() -> str`

Full reference: [`docs/api-reference.md`](docs/api-reference.md).

## Architecture: XPhage's modular layers

The package is organised the modular way:

- **Logic layer (`.xh`)** — `src/level.xh` is pure: level constants,
  name parsing, and `log_format_at`, the exact output shape as a pulse
  over values. The test suite asserts formatted lines as exact strings
  without capturing a terminal. `src/logger.xh` holds the `Logger`
  value and the emitting pulses; `src/lib.xh` is the package entry XPM
  links last.
- **Execution layer (`.xp0`)** — your `main` owns the decisions: which
  logger, which level (often from the environment or a `--verbose`
  flag), and passes the `Logger` value into the logic that logs.
  Because the logger is a value, logic modules never reach for a global.
- **Beginner on-ramp (`.xp`)** — one file, as in
  [`examples/app_log.xp`](examples/app_log.xp). Splitting into
  `.xh` + `.xp0` later changes where code lives, not a single `log_*`
  call.

## Testing

```sh
export XPHAGE_HOME=/path/to/xphage-release-or-source-tree
export XPHAGE_BIN=$XPHAGE_HOME/bin/xphage   # or build/llvm/xphage in a source tree
tests/run_tests.sh            # transpiler backend
tests/run_tests.sh llvm       # or: xil
xpm check                     # the consumer's view of the package
```

Value-checked tests (exact format strings, filtering, `LOG_OFF`, env
construction) passing on all three backends — transpiler, LLVM, and XIL.

## Honest limitations (0.1.0)

- No file output or rotation; stderr/stdout only (redirect in the shell
  if you need a file).
- Plain-text format only: no structured/JSON logging, no colour.
- One minimum level per logger; no per-module filter rules.
- Timestamps are local time from the stdlib `os_datetime()`, second
  resolution, no timezone marker.
- Messages are pre-formatted strings; build them with f-strings or
  concatenation at the call site. Note the message is built even when
  filtered — guard expensive formatting with `log_enabled`.

## Versioning and releases

This package versions independently of the other AeonCoreX-Lab packages.
`VERSION`, `xpm.toml`, and `log_version()` always agree; a
`v<version>` tag runs the release workflow (preflight → `xpm check` +
tests on all backends → source archive + `SHA256SUMS` → GitHub Release →
changelog bump commit). Publishing to the
[Spore](https://github.com/xphage-lang/Spore) registry is the separate,
maintainer-approved `xpm publish` + registry PR flow. See
[`CHANGELOG.md`](CHANGELOG.md).

## Documentation

- [Getting Started](docs/getting-started.md)
- [API Reference](docs/api-reference.md)
- [Examples](docs/examples.md)

## License

AGPL-3.0 — see [`LICENSE`](LICENSE).

Version 0.1.1 adds `log_child` (see `docs/`), requires XPhage 0.1.1, is signed on Spore (Ed25519), and its CI uses the official `xphage-lang/setup-xphage@v1` action.
