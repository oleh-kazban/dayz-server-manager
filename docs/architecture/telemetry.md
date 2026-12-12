# Telemetry sampling

|              |                                                                                                         |
| :----------- | :------------------------------------------------------------------------------------------------------ |
| **Status**   | Decided (DSM-00176). Process CPU and memory, host CPU, memory and disk are built. The rest is _planned_ |
| **Verified** | Measured on Windows 11 with Node 26; the Linux path is covered by unit tests, not measured on Linux     |
| **Audience** | Maintainers and AI agents                                                                               |

How Aegis reads the CPU and memory of the DayZ process and of the machine it runs on, and why it does it this way. This is the decision record for [DSM-00176](../product/backlog.md).

## 1. Decision

Aegis reads the numbers itself, with no third-party tool and no new dependency.

| Metric                      | Windows                                              | Linux                                      | Cost per sample (measured)   |
| :-------------------------- | :--------------------------------------------------- | :----------------------------------------- | :--------------------------- |
| Process CPU time and memory | One `powershell.exe` call: `Get-Process -Id <pid>`   | `/proc/<pid>/stat` and `/proc/<pid>/statm` | Windows 230-400 ms, Linux ~0 |
| Host CPU                    | `os.cpus()` counters, difference between two samples | Same                                       | ~0                           |
| Host memory                 | `os.totalmem()` and `os.freemem()`                   | Same                                       | ~0                           |
| Disk of the server install  | `fs.statfs` on the install path                      | Same                                       | ~0                           |

- **Process CPU** is the process's total processor time. Two readings give a share: `(cpuSeconds2 - cpuSeconds1) / (seconds between them * cores) * 100`, clamped to 0-100. It is a share of the whole machine, so it is comparable with the host CPU. The first sample of a run has no share (`null`).
- **Process memory** is the working set on Windows and the resident set on Linux.
- **Rejected on Windows:** `tasklist` (125 ms, but memory only, no CPU time) and `wmic` (removed from current Windows). A long-lived PowerShell helper would remove the per-sample cost but adds start, restart and failure handling; it is a later optimisation if the cost matters.
- `powershell.exe` is started by absolute path from `System32` with an argument array, like the identity read (`windowsSystemTools`). The PID is a validated positive integer.

## 2. Cost

On Windows one sample is about 250 ms of work, so at the 5 s default the process reading costs roughly 5% of one core while a server runs. While no server is up only the host is read, which is almost free (Node `os` and `fs.statfs`, no PowerShell). On Linux the cost is two small file reads.

## 3. How it runs

`ServerTelemetryService` (`apps/server/src/services/telemetry/`) runs one timer chain (the next round starts after the previous one ends, so a slow call never overlaps). Each round asks the database for every server (and the PID of those that are active, `isServerActiveStatus`), so it needs no hook into the lifecycle and also covers a server Aegis found running at boot. Every server gets a sample on every round. While its process is down the sample has no process reading (`process: null`) and carries the host numbers only, so the host cards stay live (decided 2026-12-12). It keeps the latest 120 samples per server in memory, drops a deleted server's samples, pushes every sample as a `server.telemetry` SSE event and serves them from `GET /api/v1/servers/:id/telemetry`. A process that starts again, or a new PID under the same server, has no CPU baseline from the earlier run, so its first CPU share is `null`. Right after a stop the last sample can still carry a process reading for up to one round; the dashboard ignores it while the server is not active. A failed process reading is logged and gives a sample with `process: null` and the host numbers. A disk reading that does not answer within 2 s (an unreachable network path) gives no disk numbers in that sample, so one slow volume cannot stall the round. The call itself cannot be cancelled, so while a path's earlier disk reading is still hanging no new one is started for it (that sample has no disk numbers either); this keeps a dead network path from filling the thread pool. One sample per server, with the host numbers repeated, was kept over a separate host stream: the disk reading is per install path, the cost is one small event per server per round, and a host stream would add a contract, a route and a cache entry. Revisit it if the number of servers grows or a host-wide page is built. Nothing is stored on disk (rollups are `DSM-00180` and `DSM-00181`).

The interval is fixed at 5 s. A selectable interval (2 s, 5 s, 30 s) moved to `DSM-00183`, together with its selector.

## 4. Limits

- Linux assumes 100 clock ticks per second and 4 KiB pages, which holds on every supported platform (`shortcut:` comment in `posix-process-manager.ts`).
- The disk reading covers the volume that holds the install path only; a mod folder on another volume is not reported.
- Process disk I/O, network traffic and handle count are not sampled (`DSM-00182`). Windows would need performance counters, which are slower than `Get-Process`; undecided.
- The Linux adapter is unit-tested against recorded `/proc` text, not run on a Linux machine.

## 5. Load levels on the dashboard

The Host CPU and Host memory cards show a load level: Normal, High or Critical (DSM-00359). High and Critical colour the number and the sparkline and add a text label; Normal has a muted sparkline. The Server CPU and Server memory cards have no level.

- **Thresholds.** High from 75%. Critical above 90%.
- **Hysteresis.** Critical holds while the input is above 85%. High, also after Critical, holds while the input is 70% or more. Below 70% the level is Normal.
- **CPU input.** The average of the non-null host CPU values among the last six samples (all of them if there are fewer), so a short spike raises no level. The number on the card is still the latest value.
- **Memory input.** Used memory divided by total memory, in the latest sample. The Host memory card shows this share as its number, with used and total GB under it. A total of 0 counts as 0%, and the card then shows the used GB as its number.
- **No stored state.** The web app replays the kept samples (up to 120, about 10 minutes) from Normal, so a reload shows the same level. A level held only by hysteresis drops once the reading that entered it leaves that window. The oldest kept CPU samples are averaged over fewer than six values, so an old spike can show High for a few seconds while it leaves a full window.
