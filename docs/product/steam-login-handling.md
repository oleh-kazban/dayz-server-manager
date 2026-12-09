# Steam Login Handling: Requirements

|              |                                                                                                                                                       |
| :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Status**   | Approved by the product owner. Implemented                                                                                                            |
| **Audience** | Maintainers and AI agents                                                                                                                             |
| **Covers**   | How Aegis signs in to Steam through SteamCMD, where it looks for the SteamCMD session, and how a failed sign-in is shown (part of roadmap package R1) |
| **Related**  | [Steam](../architecture/steam.md), [Persistence](../architecture/persistence.md#4-secrets-and-hashes), [Fix roadmap](../engineering/fix-roadmap.md)   |

## 1. Goal

The Steam account password stays in the vault. It reaches SteamCMD only through the process's standard input, and only when no SteamCMD session exists for the account. Aegis uses the session that SteamCMD already holds whenever it can, and it looks for that session where SteamCMD really keeps it. An operator who works only in the browser can sign in and see why a sign-in failed.

## 2. Decisions

| Id  | Decision                                                                                                                                                                                                                                                                                                                        |
| :-- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| D1  | The password is never part of the arguments of the SteamCMD process, of its environment, of a file written by Aegis, or of a log line. SteamCMD is started with `+login <user>` only. Aegis writes the stored password to its standard input once, right after the start, and only when no session exists for the account (D2). |
| D2  | Aegis decides from files whether a session exists. SteamCMD's session folder (D4) holds it: an `ssfn*` file, or a `config/config.vdf` that lists the account name under `Accounts`. With a session Aegis writes nothing and SteamCMD signs in from it. Without one Aegis writes the password.                                   |
| D3  | Aegis keeps storing the encrypted password, so that later unattended jobs can sign in again when the session has expired. Nothing about storage changes.                                                                                                                                                                        |
| D4  | Session files are looked for in the folder where SteamCMD keeps them, not in the meta path. On Windows that is the folder of the SteamCMD binary. On Linux it is `<binary folder>/Steam` (D5). The meta path stays the working directory of SteamCMD runs.                                                                      |
| D5  | On Linux SteamCMD writes its session to `$HOME/Steam` (verified). Aegis starts it with `HOME` set to the binary folder, so the session stays in `<binary folder>/Steam` and Aegis never reads or deletes the user's `~/Steam`, `~/.steam` or `~/.local/share/Steam`.                                                            |
| D6  | The flag `+@NoPromptForPassword 1` is added only when no password is stored.                                                                                                                                                                                                                                                    |
| D7  | A failed sign-in always reaches the operator: a red toast and the reason on the Steam settings page. Aegis never waits without a time limit.                                                                                                                                                                                    |
| D8  | On Windows SteamCMD flushes its piped output only at exit, so its prompts never reach Aegis that way. Aegis writes the password at the start (D1) and reads SteamCMD's log file to see the Steam Guard prompt. One time limit covers the sign-in: 30 seconds, and 90 seconds once a Steam Guard challenge appears.              |
| D9  | Aegis does not retry with a password when a session exists but SteamCMD cannot use it. The sign-in ends at the time limit and tells the operator to clear the session and sign in again.                                                                                                                                        |

## 3. Requirements

### 3.1 Password handling

- **R-PWD-1.** The arguments given to SteamCMD never contain the password, in the sign-in, in the diagnostics probe and in any later run.
- **R-PWD-2.** When no session exists for the account and a password is stored, Aegis writes the password followed by one line break to the standard input of the SteamCMD process right after it starts, once per process. When a session exists, or no password is stored, Aegis writes nothing.
- **R-PWD-3.** The password is decrypted from the vault only at that moment, is not kept in a field of the runner and is not copied into any log line, event or API response. Captured SteamCMD output is checked before it is logged, and any occurrence of the password is replaced by `***`.
- **R-PWD-4.** A password that contains a line break is refused when the settings are saved, with the field error `steamPassword`. This keeps the one-line write to standard input exact.
- **R-PWD-5.** When no password is stored, SteamCMD is started with `+@NoPromptForPassword 1`, so it fails at once instead of waiting.

### 3.2 Cached session

- **R-SESS-1.** The login starts as `+login <user>`. When a session exists, nothing is written to standard input and SteamCMD signs in from the session.
- **R-SESS-2.** A session exists when the folder of the SteamCMD binary holds an `ssfn*` file, or a `config/config.vdf` that lists the stored account name (ignoring case) under `Accounts`. A `config.vdf` without that entry does not count.
- **R-SESS-3.** The status `AUTHENTICATED` that is stored in the settings is not used to decide whether a session exists. The files decide.

### 3.3 Session folder

- **R-DIR-1.** One function returns the folders where SteamCMD keeps its session files for the resolved binary. It returns the folder of the binary on Windows and `<binary folder>/Steam` on Linux (D5), and none when the binary is not a file. The function takes the platform as an input.
- **R-DIR-2.** The session check and "Clear session" both use that function. "Clear session" removes `ssfn*` files and `config/config.vdf` (with its `.bak`) in each folder it returns, and nothing else. It reports how many files it removed.
- **R-DIR-3.** The meta path is used only as the working directory of runs and for the storage check. The settings page and the documentation say so.

### 3.4 Failure reporting

- **R-FAIL-1.** If SteamCMD answers the password with `Invalid Password`, Aegis stops the process, sets the status to `UNAUTHENTICATED` and reports the code `STEAM_PASSWORD_REJECTED`.
- **R-FAIL-2.** If no sign-in outcome (success, a failure line or a Steam Guard challenge) appears within the time limit of D8, Aegis stops the process and reports `STEAM_LOGIN_FAILED` with the reason `SteamCMD did not finish signing in. If a saved session exists, clear it and sign in again.`
- **R-FAIL-3.** If a process for an account sign-in (the sign-in route, or the diagnostics probe in account mode) ends before a success was seen and no failure was reported, Aegis reports `STEAM_LOGIN_FAILED` with the reason `SteamCMD ended without signing in` and the exit code. This covers a SteamCMD that only updates itself and exits. A probe in anonymous mode is not an account sign-in.
- **R-FAIL-4.** Every failure of R-FAIL-1 to R-FAIL-3 and R-FAIL-6 is sent to the browsers that listen as the event `steam.auth.failed` with `{ code }` and, for `STEAM_LOGIN_FAILED`, a `reason`. The Steam settings page shows a red toast and a message with the reason. No failure is silent.
- **R-FAIL-5.** The diagnostics probe reports the same reasons in its result log without the password.
- **R-FAIL-6.** Any other `ERROR (<reason>)` line that SteamCMD prints during sign-in ends the process the same way, with the code `STEAM_LOGIN_FAILED`. The event and the message carry only the text inside the brackets, never the user name or the password.

### 3.5 Web

- **R-WEB-1.** The English catalog has a message for each new error code (`STEAM_PASSWORD_REJECTED`, `STEAM_LOGIN_FAILED`).
- **R-WEB-2.** The label of the meta path says it is the working folder of SteamCMD runs. Its help text no longer says that session files live there.

## 4. Acceptance criteria

| Id    | Criterion                                                                                                                                                                                                                                     | Requirements                 |
| :---- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------- |
| AC-1  | The arguments of every SteamCMD process started by the runner contain no password, with and without a stored password, in sign-in and in the probe.                                                                                           | R-PWD-1                      |
| AC-2  | With no session and a stored password, the password and one line break are written to standard input exactly once, right after the start. With a session, or without a stored password, nothing is written.                                   | R-PWD-2                      |
| AC-3  | The password does not appear in any log line, event or API response, even if SteamCMD output contains it.                                                                                                                                     | R-PWD-3, R-FAIL-5            |
| AC-4  | Saving a password with a line break is refused with the field error `steamPassword`.                                                                                                                                                          | R-PWD-4                      |
| AC-5  | Without a stored password the process starts with `+@NoPromptForPassword 1`. With one it does not.                                                                                                                                            | R-PWD-5, D6                  |
| AC-6  | A `config/config.vdf` that lists the account under `Accounts`, or an `ssfn*` file, counts as a session. A `config.vdf` without the account does not.                                                                                          | R-SESS-1, R-SESS-2           |
| AC-7  | A stored status `AUTHENTICATED` with no session files does not skip the password.                                                                                                                                                             | R-SESS-3                     |
| AC-8  | The session folder function returns the folder of the binary (Linux: `<binary folder>/Steam`). The check and "Clear session" use it, and "Clear session" removes only the named files.                                                        | R-DIR-1, R-DIR-2             |
| AC-9  | `Invalid Password` ends the process, sets `UNAUTHENTICATED` and sends `steam.auth.failed` with `STEAM_PASSWORD_REJECTED`.                                                                                                                     | R-FAIL-1, R-FAIL-4           |
| AC-10 | No sign-in outcome within the time limit ends the process and sends `STEAM_LOGIN_FAILED` with the reason of R-FAIL-2. A process that ends before a success, with no failure reported, sends `STEAM_LOGIN_FAILED` with the reason of R-FAIL-3. | R-FAIL-2, R-FAIL-3, R-FAIL-4 |
| AC-11 | The Steam settings page shows a red toast and a reason for each failure code, and the meta path label and help text match R-WEB-2.                                                                                                            | R-FAIL-4, R-WEB-1, R-WEB-2   |
| AC-12 | Another `ERROR (<reason>)` line ends the process, sets `UNAUTHENTICATED` and sends `steam.auth.failed` with `STEAM_LOGIN_FAILED` and only the reason text.                                                                                    | R-FAIL-6, R-FAIL-4           |
| AC-13 | No new text mentions a weakness of an earlier version. Docs describe behaviour only.                                                                                                                                                          | all                          |

## 5. Out of scope

- Storing no password (the operator would type it for each sign-in). Decided against in D3.
- Downloads, installs and updates through SteamCMD (`DSM-00133`, `DSM-00146`, `DSM-00159`).
- Moving SteamCMD's own session files. SteamCMD chooses their folder; on Linux Aegis only sets its `HOME` (D5).

## 6. Documentation to update

[Steam](../architecture/steam.md) (runner, sign-in diagram, settings table, known gaps), [Backend](../architecture/backend.md) (new event and error codes), [README](../README.md) (index entry).

## 7. What cannot be verified without a real account

A sign-in from a session that needs no password and a full Steam Guard sign-in need a real Steam account. The product owner ran them on Windows on 2026-12-08 and 2026-12-09, including a full email Steam Guard sign-in through Aegis (dialog after 3.8 s, code accepted, status `AUTHENTICATED`): a cached-session sign-in, Clear session on real files, and a Steam Guard email code written after the prompt appeared, which SteamCMD accepted. The prompt reaches Aegis only through SteamCMD's log file. Not verified: Linux, and what SteamCMD does after a wrong code (a new prompt or an exit).
