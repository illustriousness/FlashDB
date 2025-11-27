# Repository Guidelines

## Project Structure & Module Organization
- `applications/`: Linux demo entry point (`main.c`) and feature flags/config (`fdb_cfg.h`). Adjust macros here to enable/disable KVDB or TSDB before building.
- `../../src`: FlashDB core sources (`fdb*.c`) compiled into the demo. Avoid editing unless fixing library behavior.
- `../../samples`: KV/TSDB sample routines invoked from `main.c`; use these as references when adding new sample flows.
- `out/`: Build artifacts (`*.o`, `FlashDBLinuxDemo`) and generated database directories (`fdb_kvdb1`, `fdb_tsdb1`) at runtime.

## Build, Test, and Development Commands
- `make`: Compile the demo with `cc`, including `applications`, `../../src`, and `../../samples`; outputs binary to `out/FlashDBLinuxDemo`.
- `make clean`: Remove all build outputs from `out/`.
- Run demo: `cd out && ./FlashDBLinuxDemo` (run multiple times to observe persisted KV/TSDB data).

## Coding Style & Naming Conventions
- Language: C99; use 4-space indentation, K&R braces, and descriptive `snake_case` for functions/variables. Macros and constants follow `UPPER_SNAKE_CASE` (e.g., `FDB_USING_KVDB`).
- Headers: include `flashdb.h` and only necessary POSIX headers; keep includes ordered: standard → system → project.
- Config: keep feature toggles and sizes in `applications/fdb_cfg.h`; avoid hardcoding in sources. Prefer `FDB_LOG_TAG` for scoped logging and keep `FDB_DEBUG_ENABLE` enabled unless optimizing size.

## Testing Guidelines
- No dedicated unit test suite; validate via the demo binary:
  - Clear state: `rm -rf out/fdb_kvdb1 out/fdb_tsdb1` if you need a fresh database.
  - Run `./out/FlashDBLinuxDemo` twice; verify KV persistence (e.g., `boot_count` increments) and TSDB append behavior in console output.
- Add new sample routines under `../../samples` and call them from `applications/main.c` for manual validation.

## Commit & Pull Request Guidelines
- Commit style follows the repo history: scoped prefix plus concise summary, optionally with issue tag, e.g., `[demo][linux] Use recursive mutex (#123)` or `docs: clarify build steps`.
- Include PR details: purpose, key changes, testing evidence (`make`, runtime output), and any config changes in `applications/fdb_cfg.h`. Link related issues and note compatibility expectations (POSIX file mode, mutex availability).
