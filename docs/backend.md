# Writing a backend

A backend is the set of calls the package needs from an OS. Every target has one (`src/os_linux.xl`, `os_macos.xl`, `os_windows.xl`,
`os_software.xl`); a program on a custom OS builds a `Backend` of its own and passes it to `useBackend` before its first subscription.

```
from "std" import Vec
from "xl-signal" import Backend, Event, useBackend

fn myBackend() -> Backend {
    return Backend {
        number: myNumber, classify: myClassify, install: myInstall, block: myBlock, raise: myRaise, send: mySend,
        die: myDie, pid: myPid, clock: myClock, open: myOpen, wake: myWake, wait: myWait, drain: myDrain, close: myClose,
    }
}
```

## The calls

Return values: 0 on success; -1 when the OS has no such call; otherwise the error number.

| Field | Signature | Contract |
| --- | --- | --- |
| `number` | `fn(Event) -> i32` | The OS number of an event; -1 when the OS has none. |
| `classify` | `fn(i32) -> i32` | 0: catchable. 1: refused (uncatchable, like KILL and STOP, or a synchronous fault, like SEGV and FPE). 2: not a number of this OS. |
| `install` | `fn(i32, i32, fn(i32), *void) -> i32` | `(n, how, handler, prev)`. `how` 0: default; 1: ignore; 2: catch, calling `handler(n)` on each arrival, and the old disposition goes to `prev`; 3: restore the disposition in `prev`. `prev` is 32 bytes, opaque to the package. |
| `block` | `fn(i32, i32) -> i32` | `(n, on)`: block (1) or unblock (0) `n` in the calling thread. |
| `raise` | `fn(i32) -> i32` | `n` to the calling thread. |
| `send` | `fn(i64, i32) -> i32` | `(pid, n)` to another process. |
| `die` | `fn(i32)` | End the process as if `n` had killed it. Return only if that cannot be done. |
| `pid` | `fn() -> i64` | The id of this process. |
| `clock` | `fn() -> i64` | Milliseconds, monotonic. |
| `open` | `fn() -> i64` | A wake-up channel: a handle, 0 when none is needed (no OS), -1 on failure. |
| `wake` | `fn(i64)` | Makes the channel readable. |
| `wait` | `fn(i64, i64) -> i32` | `(channel, ms)`; under 0 waits forever. 1 readable, 0 timed out, -1 failed, -2 cannot wait. |
| `drain` | `fn(i64)` | Removes what the channel holds. |
| `close` | `fn(i64)` | Closes the channel. |

## Rules

- `pid`, `wake` and `die` run inside the OS's signal handler, so they MUST be async-signal-safe: system calls only, no allocation,
  no locks, no `errno` changes that the interrupted code can see (save and restore it).
- `install` with `how` 2 MUST make the OS call `handler(n)` for each arrival of `n`, on a thread of the OS's choice. The handler
  runs at any point of the program.
- `wait` MUST return 1 when the channel is readable, and `wake` MUST make it so until `drain` is called.
- The channel handle is an `i64`. On POSIX the package takes the read end from the low 32 bits and the write end from the high 32
  bits; `Subscription.fd()` returns the low 32 bits.
- `number` MUST be the same for each event for the life of the program.

## Use

```
useBackend(myBackend())?     // Outcome<(), Error>: Error.Busy once a subscription exists
```

`test/backend.test.xl` is a complete fake backend (a clock, one channel, and a raise that calls the handler) that runs the package's
whole subscription path. Start from it.
