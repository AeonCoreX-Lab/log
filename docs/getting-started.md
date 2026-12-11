# Getting Started with log

`log` is leveled logging for XPhage with explicit `Logger` values: no
global logger, formatting you can unit-test, and filtering by severity.

## Add the dependency

```toml
# xpm.toml
[dependencies]
log = "0.1.0"
```

```xphage
~link "log"
```

Requires XPhage 0.1.0 or later.

## Create a logger and emit

```xphage
~link "log"

pulse main() -> int {
    shadow logger = log_new("app")
    log_info(logger, "ready")
    log_warn(logger, "disk space is getting low")
    return 0
}
```

```console
[2026-12-11 12:00:00] [INFO] app: ready
[2026-12-11 12:00:00] [WARN] app: disk space is getting low
```

Defaults: minimum level `LOG_INFO`, timestamps on, output to **stderr**
so stdout stays clean for program data. Each emitting pulse returns
whether the line was written:

```xphage
if log_debug(logger, "cache warm") {
    // only reached when debug logging is on
}
```

## Choosing the level

```xphage
shadow quiet = log_with_level("app", LOG_ERROR)   // errors only
shadow loud  = log_with_level("app", LOG_TRACE)   // everything
shadow off   = log_with_level("app", LOG_OFF)     // silence
```

From the environment — the usual operations knob:

```xphage
shadow logger = log_from_env("app", "LOG_LEVEL")
```

`LOG_LEVEL=debug` shows debug and above; unset or unrecognised values
fall back to INFO (documented behaviour). When a bad value must be an
error instead, parse it yourself with `log_parse_level`, which returns
`Option<int>` and never guesses.

A `--verbose` flag from the `cli` package composes naturally: parse
arguments in the execution layer, then `log_set_level(logger,
LOG_DEBUG)` when the flag is present.

## Adjusting a logger

```xphage
log_set_level(logger, LOG_WARN)
log_set_timestamps(logger, false)   // [WARN] app: careful
log_set_stderr(logger, false)       // write to stdout instead
```

## Guarding expensive messages

Messages are built at the call site, even when filtered. For expensive
formatting, check first:

```xphage
if log_enabled(logger, LOG_DEBUG) {
    log_debug(logger, f"state dump: {expensive_summary()}")
}
```

## Testing log output

Formatting is pure. Assert on exact strings instead of capturing a
terminal:

```xphage
test_assert_eq_str(s,
    log_format_at("app", LOG_INFO, "started", "2026-12-11 12:00:00"),
    "[2026-12-11 12:00:00] [INFO] app: started",
    "log line shape")
```

## Where logging fits in the modular architecture

The execution layer (`.xp0`) creates the logger and chooses its level;
logic modules (`.xh`) receive the `Logger` value as a parameter and log
through it — no module reaches for a global. The package itself splits
the same way: `src/level.xh` is pure logic (levels, parsing,
formatting), `src/logger.xh` holds the value and the emitting pulses.
Small programs can start single-file (`.xp`), as in
`examples/app_log.xp`, and split later without changing any `log_*`
call.
