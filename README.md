# xl-signal

OS signals and console events for [xlang](https://hasirciogluhq.github.io/xlang-docs/), under one API for every target xlang has.

- Events have one name on every target: `Event.Interrupt`, `Terminate`, `Hangup`, `User1`, `WindowResize`, `Suspend` and so on.
  `has` asks whether the target has one; `signalOf` gives its number; `signalNumber` is the escape hatch for raw numbers.
- Receiving never runs user code in the OS handler. The handler only sets atomics and wakes a channel. Your thread waits, polls, or
  watches the channel with an event loop, and handles the event there.
- `shutdown()` is the server helper: the first interrupt or terminate asks to stop, a second one ends the process at once.
- Targets without an OS (freestanding, bare metal) build too: events arrive with `deliver`. A custom OS supplies its own backend
  (`docs/backend.md`).

## Example

```
from "std" import println
from "xl-signal" import Event, Outcome, Error, signalOf, subscribe, shutdown, raise

fn serve() -> Outcome<(), Error> {
    local stop = shutdown()?                        // Interrupt and Terminate; a second one ends the process
    local sig = signalOf(Event.User1)?
    local s = subscribe()?
    s.add(sig)?
    raise(sig)?                                     // a signal to this process, for the example
    local e = s.wait()?                             // blocks until an event arrives
    println("got {}", e.number())
    while !stop.wait(100) { }                       // serve until a stop was asked for
    return Outcome.Ok(())
}
```

## API

| Name | What it does |
| --- | --- |
| `Event` | The portable events (enum). |
| `has(e)`, `signalOf(e)` | Whether the target has `e`, and its `Sig`. `Error.Unsupported` otherwise. |
| `signalNumber(n)` | A raw `Sig`. `Error.Reserved` for KILL, STOP and the synchronous faults; `Error.Invalid` for numbers the target does not have. |
| `subscribe()` | A `Subscription`: `add(sig)`, `remove(sig)`, `poll()`, `waitTimeout(ms)`, `wait()`, `fd()`, `drop()`. |
| `shutdown()` | A `Shutdown`: `requested()`, `wait(ms)`. Drop it to stop taking the signals. |
| `raise(sig)`, `send(pid, sig)` | To the calling thread, or to another process. Not on Windows. |
| `ignore(sig)`, `restoreDefault(sig)` | Change the disposition. `Error.Busy` while a subscription takes the signal. |
| `block(sig)`, `unblock(sig)` | Block in the calling thread. Not on Windows. |
| `deliver(sig)` | Delivers as the OS would, by a call. How events arrive on the software backend. |
| `useBackend(b)` | Makes `b` the backend, before the first subscription. See `docs/backend.md`. |
| `Outcome<T, E>`, `Maybe<T>` | The results of the calls, with `?`, `switch`, `isOk`, `isErr`, `isSome`. |

`Outcome` and `Maybe` are this package's own types, not std's: std's import the stdlib strings and allocator, which a target without
an OS does not have. They have std's shape, so `?` works on them.

## Design

- **Handler.** The OS calls one function, which does atomics and a write to a channel, and calls the backend's `pid` and `die`.
  Each subscription owns a non-blocking pipe (POSIX) or a manual-reset event (Windows). A channel is written after its bit is set and
  drained before the bits are read, so no wake-up is lost.
- **Several subscriptions.** Each takes signals on its own. The OS disposition is installed by the first claim on a number and restored
  by the last one, to what it was before: an inherited `SIG_IGN` comes back as `SIG_IGN`.
- **Coalescing.** Like the OS, a signal that arrives twice before it is taken is seen once.
- **errno.** The macOS handler saves and restores errno. Linux system calls do not touch libc's errno.
- **Flags.** `SA_RESTART` is set, so a blocking call the signal interrupts is restarted where the call allows it. `SA_ONSTACK` is not:
  no alternate stack is installed, so it would do nothing. A stack overflow is therefore not reported as a signal.
- **fork and exec.** A forked child shares the pipes of its parent; its handler ignores signals whose subscription was made by the
  parent (the owner pid differs), and the subscriptions it inherited receive nothing: subscribe again in the child. After `exec` the
  caught signals are at their default and ignored ones stay ignored, as the OS does; the pipes are close-on-exec.
- **Capacity.** 64 subscriptions per process (`Error.Full`). Numbers 1 to 63 on POSIX; Windows has the console codes 0, 1, 2, 5 and 6.
- **Waiting.** `wait` and `waitTimeout` take the channel's readiness from the OS (`ppoll`, `poll`, `WaitForSingleObject`). On a target
  without an OS, a wait without a limit is `Error.WouldBlock`, since nothing could arrive.
- **Shutdown.** The second arrival of Interrupt or Terminate ends the process in the handler with the default action of that signal:
  the exit status is the one of an unhandled signal (128 + n in a shell, 130 for SIGINT). On Windows it is `0xC000013A` for Ctrl+C.

## Targets

| Target | Status | Notes |
| --- | --- | --- |
| `x86_64-linux` | run | raw system calls; a restorer page for `SA_RESTORER`. Tested under amd64 emulation. |
| `aarch64-linux` | run | raw system calls; the vDSO returns from the handler. |
| `aarch64-apple-darwin` | run | libSystem; raw `fcntl` as std does. |
| `x86_64-apple-darwin` | run | libSystem; tested under Rosetta. |
| `x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc` | type-checked | console control events only; `block`, `raise`, `send` are `Error.Unsupported`. |
| `x86_64-unknown-none`, `thumbv7em-none-eabihf`, every other target without an OS | type-checked | software backend: `deliver` only, waits without a limit are `Error.WouldBlock`. |
| custom OS | supply a backend | `useBackend` with a `Backend` (`docs/backend.md`). `test/backend.test.xl` runs the whole path with a fake one. |

## Development

```sh
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

The tests send signals to this process only.
