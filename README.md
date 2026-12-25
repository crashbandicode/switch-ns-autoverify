# ns-autoverify (0.2.4: fast clear) + nsav-probe (0.4.0)

When **Super Smash Bros. Ultimate** (`01006A800016E000`) terminates abnormally, ns records a terminate result and
qlaunch shows "Corrupted data has been detected. Please run a check for corrupt data." at the next launch. A manual
check then takes about 8 minutes and finds nothing. This Atmosphère sysmodule clears that state **immediately**,
but only when **ns itself** says the result is not a data-corruption result.

- Program ID `4200000000004156` ("AV").
- Tested on: Super Smash Bros. Ultimate 13.0.5 · Switch firmware 23.6.0 · Atmosphère 1.12.3
- Operator decision 2026-11-17: no 8-minute verify ("skip the 8 minutes because nothing actually happened"). The
  earlier auto-verify design (0.1.x) is superseded.
- Design and root cause: `smash-training-lobby/artifacts/switch-corrupt-dialog/DESIGN.md` §3B.
- Rollout and test: [`docs/ROLLOUT.md`](docs/ROLLOUT.md). The executable job is
  `ssbu-switch-remote-work/card-jobs/nsav2-p0-probe-cf2390e6/STEPS.md`.

## Current release

switch-ns-autoverify v0.2.4 · 2026-12-25. For Switch owners seeing a corrupt-data prompt after Smash closes unexpectedly, and the fix for new cartridges not showing on HOME.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [23.6.0](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Atmosphère | [1.12.3](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [Patched Atmosphère](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Releases resources when a plugin fails to load. |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |

### Install

1. Power off the Switch. Open [the v0.2.4 downloads](https://git.syntaxbyexample.com/intpa/switch-ns-autoverify/releases/tag/v0.2.4).
2. Copy `exefs.nsp` to `sd:/atmosphere/contents/4200000000004156/exefs.nsp`, replacing the previous file.
3. Copy `toolbox.json` to `sd:/atmosphere/contents/4200000000004156/toolbox.json`, replacing the previous file.
4. For automatic startup, create the empty file `sd:/atmosphere/contents/4200000000004156/flags/boot2.flag`. Boot into Atmosphère.

Keep `manifest.json` and `SHA256SUMS.txt` on your computer for file verification.

**Update** Replace both module files. Keep your configuration and existing autostart choice.

**Uninstall** Power off, remove `sd:/atmosphere/contents/4200000000004156/` and reboot.

### What changed

| Feature | Change |
| --- | --- |
| [New cartridges on HOME](https://git.syntaxbyexample.com/intpa/switch-ns-autoverify/src/tag/v0.2.4/README.md) | No longer waits on the system event that HOME also needs. A cartridge the console has not loaded before now appears on HOME without a reboot. |
| [Wake-ups](https://git.syntaxbyexample.com/intpa/switch-ns-autoverify/src/tag/v0.2.4/README.md) | Checks once per second. A launch that fails without a process exit is caught with the same worst-case delay as before. |

### Tested on

| Feature | Hardware | Eden |
| --- | --- | --- |
| New cartridges on HOME | yes | no |
| Wake-ups | yes | no |
| Smash sessions (from v0.2.3) | no | no |

“No” means the release records do not confirm that feature on that platform. The cartridge check ran on firmware 23.6.0 with Atmosphère 1.12.3. The clearing behaviour from v0.2.2 is unchanged and was not re-tested in this release.

### Known limits

The retry covers errors 2002-4071 through 2002-4079. A repeat before another verified clean session keeps the system check. The retry decision was tested on a computer. [Details](https://git.syntaxbyexample.com/intpa/switch-ns-autoverify/src/tag/v0.2.4/docs/ROLLOUT.md).

## Sysmodule behaviour

- **When it checks.** At start-up and then every 1 s (0.2.4; it was 10 s plus an ns record-update wake-up that was
  itself bounded to one per second). Each check is one cheap `ns` read of SSBU's `GetApplicationTerminateResult` (2100).
- **If the result is non-zero and no application runs**, it reads:
  - `GetRawApplicationTerminateResult` (2101);
  - `IsDataCorruptedResult` (ns:ro getter → `IReadOnlyApplicationRecordInterface` cmd 2) for both values.
- **Decision** (`av_clear_gate`, host-tested):
  - any failed query → keep the dialog (fail closed);
  - ns says data corruption → keep the dialog, **except the 0.2.2 fast path below**;
  - `observe-only` → log only;
  - otherwise → `ClearApplicationTerminateResult` (57), re-read, and log whether it took.
  - A value whose clear did not take is never retried. At most 32 clears per run.
- **0.2.2 fast path: Rom hash-tree results only** (fs 2002-4071..4079; hw6's 0x1FD602 = 2002-4075, a transient bad
  read that the system Check then found clean).
  - **One fast clear per verified epoch**, kept in `sd:/config/ns-autoverify/strike`:
    - exactly `armed` → `fast-clear`: `strike` is first rewritten to `used 0x<value>` and read back (if that fails,
      nothing is cleared), then 57 is called;
    - `used 0x…` → `strike-keep`: the dialog stays for the system Check;
    - missing or garbled → `unarmed-keep` (fail closed).
  - The next launch re-reads the same data, so real corruption fails again and reaches the dialog.
  - **The epoch is re-armed only on positive evidence**, never by a timer or a reboot:
    - `clean-session`: an SSBU session with no pgl crash event, no flagged state seen during it or in the 20 s after
      the exit, and 2100 = 2101 = 0 at the end of that window. Sessions are found by polling the running
      application on every wake (0.2.3). pm sends no Started event for a normal application launch, so 0.2.2, which
      waited for one, never saw a session on hardware and never re-armed. A session ends only when pm reports its
      process not found, and a judged session is never tracked again;
    - `external-clear`: a flagged state the module saw went to 0 without its own clear (the system Check passing, a
      redownload, or probe Y).
  - A fresh install has no `strike` file. The first clean SSBU session arms it.
  - **Hardware status:** with 0.2.2, a real 4075 was fast-cleared once. A later one on 2026-12-01 was kept
    (`strike-keep`), because no session was ever seen to re-arm the epoch. The 0.2.3 session tracking is host-tested.
- **Wake-ups:** pgl process events and a 1 s poll. A failed launch has no process exit, so the poll catches it, with
  the same worst-case delay the event path had. Since 0.2.4 the module does **not** wait on ns
  `ApplicationRecordUpdateSystemEvent`: libnx loads it autoclear, and waiting on it consumed the signal qlaunch needs,
  so a cartridge never seen before did not appear on HOME until a reboot (hardware, 2026-12-25). `make test` fails
  if `main.c` subscribes to it again.
- **Optional manual action:** a `verify-now` file runs the official `RequestVerifyApplication` once. That is the
  only time the 2 MiB buffer is used. It is cancelled when an application starts (polled each 5 s slice since 0.2.3).
- **Fail-safe:**
  - no `fatalThrow`/`diagAbort`; SD first; any init error or firmware other than 23.x → exit;
  - a stale `busy` marker → auto `disabled`; a `disabled` file is honoured at start and every wake;
  - every wait is bounded.
- **Logs:** `sd:/atmosphere/logs/ns-autoverify.log` (64 KiB cap). Status line: `sd:/config/ns-autoverify/status.txt`.

## nsav-probe (hbmenu NRO)

Run once from the Album before the sysmodule is trusted. It establishes which ns call removes the HOME badge and
dialog.

| Button | Action |
| --- | --- |
| A | Read-only dump: view, flags, 2100, 2101, both classifications, the record. |
| X | `SetApplicationTerminateResult(SSBU, 0x4A8)` (cmd 56), only if the current value is 0. Reproduces the state without a crash. |
| Y | `ClearApplicationTerminateResult` (57). |
| ZL | `SetApplicationTerminateResult(SSBU, 0x1FD602)`, only if 2100 and 2101 both read 0. Test-only; raises the corrupt-data state; needs its own go. |
| + | Exit. |

At start it also classifies `0x0`, `0x4A8`, `0x1F4002`, `0x23F402` and `0x1FD602` (fs 2002-4000 / 4602 / 4075), which
validates the `IsDataCorruptedResult` request layout. Log: `sd:/atmosphere/logs/nsav-probe.log`.

## Build

```
make            # stage1 tree (exefs.nsp + toolbox.json, no boot2.flag) + probe NRO     (needs DEVKITPRO)
make stage2     # flags/boot2.flag only
make test       # host tests of source/policy.c (150 checks)
make check-host # type-check all C against libnx headers with host clang
tools/build_yoga.ps1 -Rev <commit> -Out <dir>   # ledger-booked build on the Yoga (devkitA64 GCC 16.1.0, libnx 4.12.0)
```

## License

MIT. See [LICENSE](LICENSE).
