# log Examples

## Single-file (`.xp`) with environment-controlled level

[`examples/app_log.xp`](../examples/app_log.xp) is the beginner form:
one file, level from `LOG_LEVEL`.

```console
$ ./app_log
[2026-12-11 12:00:00] [INFO] app: ready
[2026-12-11 12:00:00] [WARN] app: disk space is getting low
[2026-12-11 12:00:00] [ERROR] app: could not reach the update server
$ LOG_LEVEL=debug ./app_log
[2026-12-11 12:00:00] [DEBUG] app: starting up
...
$ LOG_LEVEL=off ./app_log
$ 
```

## Logger as a value, passed into logic (`.xh`)

In the tri-modular shape the execution layer creates the logger and
logic modules receive it as a parameter — no globals, and tests can
pass a `LOG_OFF` logger or assert on `log_format` output:

```xphage
// worker.xh -- logic layer
~link "log"

pulse process_batch(logger: Logger, items: int) -> int {
    log_info(logger, f"processing {items} items")
    if items == 0 {
        log_warn(logger, "empty batch")
    }
    return items
}
```

```xphage
// main.xp0 -- execution layer
~link "log"

pulse main() -> int {
    shadow logger = log_from_env("worker", "LOG_LEVEL")
    atom done = process_batch(logger, 42)
    log_info(logger, f"done: {done}")
    return 0
}
```

## Compiling the example inside this repository

In a consumer project XPM passes the package sources automatically.
Inside this repository, compile explicitly (stdlib first, then the
package, then the example) — `tests/run_tests.sh` shows the file list:

```sh
export XPHAGE_HOME=/path/to/xphage-release-or-source-tree
BIN=$XPHAGE_HOME/bin/xphage        # or build/llvm/xphage in a source tree
LIB=$XPHAGE_HOME/library
$BIN build -o app_log \
  $LIB/core/core.xh $LIB/string/string.xh $LIB/io/io.xh $LIB/os/os.xh \
  src/level.xh src/logger.xh src/lib.xh \
  examples/app_log.xp
LOG_LEVEL=debug ./app_log
```

A runnable tri-modular version lives in [`examples/tri-modular/app.xh`](../examples/tri-modular/app.xh) with its same-basename `.xp0` execution layer beside it.
