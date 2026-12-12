# log API Reference

All pulses are prefixed `log_`; level constants are `LOG_*`. A `Logger`
is an explicit value passed to every call; setters take `mut_ref
Logger`, emitters take it by value.

## Levels (`src/level.xh`)

| Constant | Value | Meaning |
|---|---|---|
| `LOG_TRACE` | 0 | finest-grained diagnostics |
| `LOG_DEBUG` | 1 | developer diagnostics |
| `LOG_INFO` | 2 | normal operational messages (default minimum) |
| `LOG_WARN` | 3 | something is off, program continues |
| `LOG_ERROR` | 4 | an operation failed |
| `LOG_OFF` | 5 | as a minimum level, silences the logger |

A message is emitted when its level is at or above the logger's minimum
(and is not `LOG_OFF` itself).

### `log_level_name(level) -> str`

`"TRACE"` … `"ERROR"`, `"OFF"`, or `"UNKNOWN"` for out-of-range values.

### `log_parse_level(s) -> Option<int>`

Parse a level name case-insensitively, ignoring surrounding whitespace;
`"warning"` is accepted for `LOG_WARN`. `None` for anything
unrecognised — never a silent default.

### `log_format_at(name, level, message, timestamp) -> str`

Pure line formatting, no trailing newline:

- with timestamp: `[2026-12-11 12:00:00] [INFO] app: started`
- `timestamp = ""`: `[INFO] app: started`
- `name = ""`: `[INFO] started`

## Loggers (`src/logger.xh`)

### `Logger`

| Field | Type | Meaning |
|---|---|---|
| `name` | `str` | printed after the level; `""` omits it |
| `min_level` | `int` | minimum emitted level |
| `timestamps` | `bool` | prefix each line with local date-time |
| `to_stderr` | `bool` | true: stderr (default); false: stdout |

### `log_new(name) -> Logger`

INFO minimum, timestamps on, stderr.

### `log_with_level(name, min_level) -> Logger`

Explicit minimum level, otherwise the defaults.

### `log_from_env(name, env_var) -> Logger`

Level from an environment variable (e.g. `LOG_LEVEL=debug`), falling
back to INFO when unset or unrecognised. Use `log_parse_level` directly
when bad values must be rejected.

### `log_set_level(logger, min_level)` · `log_set_timestamps(logger, enabled)` · `log_set_stderr(logger, enabled)`

Adjust a logger in place.

### `log_enabled(logger, level) -> bool`

Would a message at this level be emitted? Guard expensive message
formatting with it.

### `log_format(logger, level, message) -> str`

Format exactly as this logger would emit right now (current timestamp
when enabled).

### `log_message(logger, level, message) -> bool`

Emit if the level passes the filter; returns true when written.

### `log_trace` / `log_debug` / `log_info` / `log_warn` / `log_error` `(logger, message) -> bool`

Level-specific emitters, same return contract.

### `log_version() -> str`

The package version (`"0.1.0"`), matching `VERSION` and `xpm.toml`.

## New in 0.1.1

- `log_child` — see the source comments in `src/lib.xh` for the exact signature and semantics. Requires XPhage 0.1.1.
