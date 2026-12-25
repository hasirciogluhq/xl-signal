# xl-signal

OS signals and console events for xlang, with one API for every target. Read README.md for the API and docs/backend.md for custom OS.

## Layout

- `src/index.xl`: the public entry point. `src/event.xl`: the types. `src/outcome.xl`: the package's own result types.
- `src/backend.xl`: the `Backend` interface. `src/os_*.xl`: one backend per OS; `src/platform.xl` picks one by `#if os`.
- `src/table.xl`: the subscription table and the handler the OS calls. Everything a handler touches is an atomic.
- `src/subscription.xl`, `src/signals.xl`: the public classes and calls.

## Commits

- Never add `Co-Authored-By` trailers or any AI attribution to commits, pull requests, tags or release notes unless explicitly asked.
- Write short [Conventional Commits](https://www.conventionalcommits.org/) (`feat: ...`, `fix: ...`).
- release-please makes the releases from them; never edit `CHANGELOG.md` or `.release-please-manifest.json`, or push a version tag, by hand.

## Facts about the toolchain

- `catch` is a keyword: name parameters `handler`, `onSignal`.
- std's `Option` and `Result` import the strings and the allocator, so they do not build on targets without an OS. Use `src/outcome.xl`.
- A `for e in array` loop variable is a pointer: write `*e`.
- A `local buf: [u8; 64]` with no value is a warning: write `= [0; 64]`.
- `xlc` rc.17 does not know the freestanding triples; rc.19 does (CI). Check `src/index.xl` alone for them, without `--import std`.
- `std/sys/poll` (the Poller) is in std 1.9.0 and later, not in 1.6.6.

## Development

```sh
test/run.sh <xlc> <stdlib dir>   # what CI runs: every test/*.test.xl and examples/*.xl against test/<name>.out
```

The tests signal this process only. A backend test needs no OS at all.
