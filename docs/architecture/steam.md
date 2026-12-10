# Steam

|              |                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------ |
| **Status**   | Implemented for settings, the SteamCMD session and Workshop lookup. _Planned_ for downloads |
| **Verified** | Against commit `8e0af32` (`apps/server`, `apps/web`, `libs/api-contracts`)                  |
| **Audience** | Maintainers and AI agents                                                                   |

How Aegis uses Steam. Two things are involved: **SteamCMD**, the command-line client that installs and updates DayZ and Workshop content, and the **Steam Web API**, which answers questions about Workshop items. The mod rules that build on this are in the [DayZ domain](dayz-domain.md#5-mods).

## 1. What works and what does not

| Capability                                        | State                                         |
| :------------------------------------------------ | :-------------------------------------------- |
| Steam settings (paths, account mode, credentials) | Built, page `/settings/steam`                 |
| SteamCMD probe (diagnostics)                      | Built                                         |
| Account sign-in with a Steam Guard challenge      | Built                                         |
| Clear the stored session                          | Built                                         |
| Workshop item and collection lookup, text search  | Built (search needs the Web API key)          |
| Install or update the DayZ server with SteamCMD   | _Planned_ (`DSM-00146`, clean-install wizard) |
| Download Workshop mods with progress              | _Planned_ (`DSM-00133`)                       |
| SteamCMD health check and guided install          | _Planned_ (`DSM-00159`)                       |

So SteamCMD is only run to check that it works and to sign in. No code runs `+app_update` or `+workshop_download_item` yet.

## 2. Settings

One row in `steam_settings` (`id = 'default'`), created at database boot by migration `0004`. Migration `0016` clears the paths `0004` guessed (see [persistence](persistence.md#3-tables)). The three paths are `null` until the admin sets them, and the page then shows "Not configured" under each unset path. PATCH accepts `null` to clear a path and refuses `""`; the page sends a path only when the admin changed it. The API never returns a secret: it returns `hasPassword`, `hasBranchPassword` and `hasSteamWebApiKey` instead.

| Setting             | Default           | Notes                                                                                                  |
| :------------------ | :---------------- | :----------------------------------------------------------------------------------------------------- |
| `steamCmdPath`      | none (`null`)     | The binary, or a folder that contains `steamcmd.exe` or `steamcmd.sh`                                  |
| `steamWorkshopPath` | none (`null`)     | Where Workshop content will be stored                                                                  |
| `steamMetaPath`     | none (`null`)     | Working directory of SteamCMD runs and the storage check. The page labels it "SteamCMD Working Folder" |
| `authMode`          | `anonymous`       | `anonymous` or `account` (a dedicated Steam account for Workshop and private branches)                 |
| `steamUsername`     | none              | Used in `account` mode. A leading `+` or a control character is refused (`fieldErrors`)                |
| Steam password      | none              | Encrypted with the vault, up to 128 characters. A line break or NUL is refused (`fieldErrors`)         |
| `gameServerAppId`   | `223350`          | The contract also names the experimental server (`1042420`)                                            |
| `workshopAppId`     | `221100`          | The DayZ game, whose Workshop is used                                                                  |
| `branch`            | `public`          | Letters, digits, `.`, `_` and `-` only                                                                 |
| Branch password     | none              | Encrypted with the vault, up to 128 characters. A line break or NUL is refused (`fieldErrors`)         |
| Steam Web API key   | none              | Encrypted with the vault, up to 128 characters                                                         |
| `sessionStatus`     | `UNAUTHENTICATED` | `UNAUTHENTICATED`, `AUTHENTICATED`, `CHALLENGE_REQUIRED` or `EXPIRED`                                  |

The vault and the key are described in [persistence](persistence.md#4-secrets-and-hashes).

### Path checks

Each path must be absolute, at most 512 characters, without `..`, null bytes or the characters `<>"|?*`. A storage path must also be writable (a temporary probe file is created and removed) and its volume must have at least 1 GB free (`INSUFFICIENT_STORAGE_SPACE`). The settings page shows the free space of the Workshop volume as a bar: red below 10 GB, amber up to 20 GB, green above (these two limits are written in the page, and the daemon has its own 20 GB warning constant). On Linux the SteamCMD binary must be executable.

## 3. The SteamCMD runner

The runner is split by responsibility in `apps/server/src/services/steam/`: `steam-runner.service.ts` (operations and sign-in), `steam-challenge.ts` (the Steam Guard challenge lifecycle: detection, code, abort, expiry), `steam-probe.ts` (probe arguments, output parsing, failure text) and `steam-password.ts` (the stored password getter).

`SteamRunnerService` starts SteamCMD with an argument array, without a shell and with a hidden window on Windows. Outside Windows each run gets its own process group (`detached`), and every stop (failure, time limit, abort, expiry) sends `SIGTERM` to the whole group. `steamcmd.sh` runs the real binary as a child, so a signal to the wrapper alone would leave it running. Windows stops the process itself (`killSteamCmd` in `steamcmd-signin.ts`). On every platform SteamCMD gets the server's environment without the Aegis secrets (`STEAM_VAULT_KEY`, `DSM_VAULT_KEY`, `SESSION_SECRET`, `DSM_ADMIN_PASSWORD`).

- **Host paths only.** `validateLexicalPath` accepts only an absolute path of the host platform: a POSIX path on Linux, a drive or UNC path on Windows. A drive or UNC path on Linux fails with `STORAGE_PATH_INVALID` and a message that names the host, before any probe or free-space read. It applies to the SteamCMD, Workshop and working folder paths. The contract trims the three paths on update, and the SteamCMD path and working-directory readers trim a value stored earlier, so the file started is the file checked. The capacity getters and the diagnostics log line still read a value stored earlier untrimmed (TD-SRV-021). A stored foreign path reports free space and capacity as unknown.
- **SteamCMD path required.** While `steamCmdPath` is unset, blank or not absolute, Clear session, Login and diagnostics answer `409 INVALID_STEAMCMD_PATH` before anything else, and the page makes those actions inert with one reason line. The path is never resolved against the Aegis working directory (`requireSteamCmdPath` in `steamcmd-paths.ts`, also called by `resolveSteamCmdBinary`, which every runner path uses).
- **Working directory.** A run starts in `steamMetaPath` when that folder exists, otherwise in the folder of the SteamCMD binary. It never starts in the Aegis working directory.
- **One job at a time.** While a probe, a login or a challenge is active, a new request fails with `TASK_CONCURRENCY_CONFLICT`.
- **One sign-in driver.** The probe and the sign-in both use `runSteamCmdSignIn` (`steamcmd-signin.ts`). It starts SteamCMD with `+login <user>` and `+quit`, never with the password.
- **Why no prompt wait.** Over a pipe on Windows SteamCMD prints no password prompt until it has read input, so waiting for `password:` would never end. On Linux it prints `password:` first; the same write works there too. When a password must be sent, the driver writes it, plus one line break, to standard input once, right after the start. When a saved session exists in a place the session check does not look, the line reaches the `Steam>` console, which ignores piped input (verified on Windows).
- **Output channels.** On Windows SteamCMD block-buffers its standard output when it goes to a pipe and flushes it only at exit, so the driver starts it there in a virtual console (`steamcmd-console.ts`, the optional dependency `node-pty`, loaded from its shipped binary with no build step). SteamCMD then prints each line at once. Input waits until SteamCMD asks for it (`password:` or `code:`), and console control codes are removed from the output. On Linux a pipe already delivers each line at once, so the driver uses pipes and never loads `node-pty`. SteamCMD also writes most lines to its own log, `<binary folder>/logs/console_log.txt`, whatever the working directory. The driver reads both: standard output, and that log, polled every 200 ms (`steamcmd-log-tail.ts`). The log is appended across runs, so the tail starts at the file size at spawn; a log that does not exist yet is read from its start once it appears, and a smaller file is read again from the start. Each poll opens the file read-only, reads at most 64 KiB and closes it. The tail stops when the process ends. On Linux the driver tails `<binary folder>/Steam/logs/console_log.txt` (where SteamCMD's `HOME` puts it, unverified) and the Windows layout. The log path is built only from the binary folder and fixed parts. Log text is only scanned for the lines below and never logged: standard output carries the same lines. Each event (success, failure, challenge) fires once, on whichever channel shows it first. Without a log file the driver works from standard output alone.
- **Log format.** Each log line starts with `[YYYY-MM-DD HH:MM:SS] `, and `OK` sits on its own line after `Logging in user '<user>' [U:1:…] to Steam Public...` or `Waiting for user info...`. Success matches both this and the standard output form (`...OK` on the same line, `Logged in OK`).
- **Who decides.** Before an account sign-in the runner checks for a saved session (`hasSteamSession`). With a session, nothing is written and SteamCMD signs in from it. With no session and a stored password, the runner gives the driver a function that decrypts the password at that moment. `+@NoPromptForPassword 1` is added only when no password is stored. Before the start the runner also checks that the stored password decrypts and has no line break. If not, it does not start SteamCMD and reports `STEAM_LOGIN_FAILED` with the reason `The stored Steam password could not be decrypted`. A stored user name that breaks the contract rule (`isSafeSteamUsername`: a leading `+` would run as a SteamCMD command) is refused the same way before the start, in the sign-in and the account probe, with the reason `The stored Steam username is not valid. Enter the username again and save the settings`.
- **Saved session.** `hasSteamSession(dirs, username)` is true when the folder holds an `ssfn*` file, or when `config/config.vdf` lists the user name inside its `"Accounts"` block (compared without case). A `config.vdf` without that account does not count, and a read error counts as no session. The stored `sessionStatus` is not used.
- **Password handling.** The password lives in one local variable of the driver call. Output is redacted (each occurrence becomes `***`) before it reaches a log line, an event or an API response. Output after the password was written is added to the logs when the process ends, so a password split over two chunks is redacted whole. Failure lines are matched on the raw text, and a failure is not reported once the sign-in has succeeded.
- **Probe (diagnostics).** `POST /settings/steam/diagnostics` checks the three paths, then runs SteamCMD and measures the time. An unset Workshop or working folder is logged as `NOT CONFIGURED`, reports writable `false` and free bytes `null`, and does not fail the run; a set folder that is not writable does. The modal shows an unset folder as "Not configured". In `anonymous` mode it logs in as `anonymous` and may end without a sign-in. In `account` mode it logs in as the stored user. The arguments start with `+@ShutdownOnFailedCommand 1`. The result lists the checks, a `Saved session found: yes/no` line, the redacted SteamCMD output lines and the latency. `connectionSuccess` is `true` when the probe signed in, `false` when SteamCMD ran and failed, timed out or was killed (a reported sign-in failure adds a `Sign-in failed: <code>` log line), and `null` ("not checked") when no connection was tried: the SteamCMD binary is invalid, the account probe is refused (unsafe username or unusable stored password) or the process never starts. The modal shows `null` as "Not checked"; `success` is `false` for it.
- **Sign-in.** `POST /settings/steam/session/login` runs the same login without the diagnostics and keeps the process alive while a challenge is open. It answers at once, so a failure reaches the browser as the event `steam.auth.failed`. If SteamCMD cannot be started, the reason is `SteamCMD could not be started`. The busy flag is released when the SteamCMD process has ended.
- **Time limit.** The driver stops SteamCMD after 90 s and reports `STEAM_LOGIN_FAILED`. The limit is long enough for a user to approve the sign-in on a phone. Once a Steam Guard challenge appears, the challenge timer (90 s) owns the expiry: the driver only stops the process quietly, and the runner sets `EXPIRED` and sends `steam.auth.challenge.expired`. A process that ends after a challenge reports no sign-in failure, because an abort or an expiry reports its own events. After a success the driver only stops the process quietly. An anonymous probe reports a failure only in its result logs, with no status change and no event.
- **Session folder.** `getSteamSessionDirs(binaryPath, platform)` (`steam-session-dir.ts`) returns the folder SteamCMD writes its session to. On Linux SteamCMD writes it to `$HOME/Steam`, so every run gets `HOME` set to the binary folder (`runSteamCmdSignIn`) and the folder is `<binary folder>/Steam`. The user's `~/Steam`, `~/.steam` and `~/.local/share/Steam` are never used. Because the binary folder is SteamCMD's `HOME` on Linux, it must be writable by the server's user: Valve's tarball extracted into a folder that user owns works, a distribution package path such as `/usr/games/steamcmd` does not. On Windows it is the folder of the SteamCMD binary, and `HOME` is not set. When the resolved path is not a file, the function returns no folder, so Clear session removes nothing. macOS uses the Windows rule and is unverified. The session check and Clear session both use it.
- **Clear session.** `POST /settings/steam/session/clear` deletes the `ssfn*` files and `config/config.vdf` (and its `.bak`) in that folder, sets the status to `UNAUTHENTICATED` and reports the number of removed files in the message.
- **Failures.** The driver stops the process and reports one failure per run:

| Code                      | Cause                                                                                                                                                               |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `STEAM_PASSWORD_REJECTED` | SteamCMD printed `Invalid Password`                                                                                                                                 |
| `STEAM_LOGIN_FAILED`      | Another `ERROR (<reason>)` or `FAILED (<reason>)` line, also when it arrives in two pieces: the reason is the text in the brackets, if it is a known reason (below) |
| `STEAM_LOGIN_FAILED`      | A wrong Steam Guard code: `That Steam Guard code was invalid.` or `Two-factor code mismatch`, which is also the reason                                              |
| `STEAM_LOGIN_FAILED`      | An account sign-in ended with no success, no failure line and no Steam Guard challenge: `SteamCMD ended without signing in (exit code N)`                           |
| `STEAM_LOGIN_FAILED`      | The time limit passed: `SteamCMD did not finish signing in. If a saved session exists, clear it and sign in again.`                                                 |

Known bracket reasons: `Rate Limit Exceeded`, `Account Disabled`, `Account Logon Denied`, `Invalid Login Auth Code`, `Expired Login Auth Code`, `Service Unavailable`, `Timeout`, `No Connection`, `No cached credentials and @NoPromptForPassword is set`. Any other text becomes `SteamCMD reported a sign-in error`, so a secret that SteamCMD echoes inside the brackets never leaves the driver. Only `Rate Limit Exceeded`, `Account Disabled` and `No cached credentials and @NoPromptForPassword is set` come from observed behaviour and the specs. The other six names are not verified against real SteamCMD output. A real reason that is missing from the list shows the generic text, which leaks nothing and only gives less detail. The list grows from live runs.

The driver learns every line written to SteamCMD's standard input (the password, then any Steam Guard code) and replaces it with `***` in the logs and in the result output.

Each failure sets the status to `UNAUTHENTICATED` and sends `steam.auth.status` and `steam.auth.failed` with `{ code, reason? }`.

Verified on Windows (2026-12-08 and 2026-12-09): a full Steam Guard email sign-in through Aegis (the dialog appeared 3.8 s after the click, the code entered in it signed in, and success was read from the log); the first start, where SteamCMD updates itself and signs in anonymously in one run; a sign-in from a cached session; Clear session on real files; a Steam Guard email code written to standard input after the prompt appeared is accepted. Verified on Windows (2026-12-10) with the virtual console: a sign-in with phone approval through Aegis, and an anonymous sign-in. Verified on Linux (WSL): standard output arrives line by line over a pipe. Not verified: a Steam Guard email sign-in through the virtual console; sign-in with an account on Linux (log location, prompts); whether SteamCMD prompts again or exits after a wrong code (Aegis ends the sign-in either way).

The log file also keeps the Steam user name, and whatever SteamCMD echoes, on disk outside Aegis's control.

## 4. Steam Guard challenge

```text
Browser                         Daemon                              SteamCMD
  │ POST session/login            │                                    │
  │ ─────────────────────────────►│ spawn +login user +quit            │
  │                               │ no saved session: write the stored │
  │                               │ password to stdin ────────────────►│
  │                               │◄── "Enter your Steam Guard code:" ─│
  │◄─ SSE steam.auth.challenge ───│  (challengeId, type, 90 s)         │
  │ POST challenge/respond        │                                    │
  │ ─────────────────────────────►│ write the code to stdin ──────────►│
  │                               │◄── "Logged in OK" ─────────────────│
  │◄─ SSE steam.auth.status ──────│  status AUTHENTICATED              │
```

- **Detection.** The runner matches SteamCMD's output and log file (section 3): the email prompt `Steam Guard code:` and the mobile authenticator prompt `Two-factor code:` give the type `OTP_CODE`, and the status becomes `CHALLENGE_REQUIRED`. Success matches as in section 3.
- **Phone approval.** An account with the Steam mobile authenticator is asked to approve the sign-in in the Steam app. SteamCMD prints `Please confirm the login in the Steam Mobile app on your phone.` to its console, not to its log file. This gives the type `MOBILE_PUSH`: the dialog asks the user to approve, and closes when the sign-in succeeds. There is nothing to type.
- **Answer.** The code is five uppercase letters or digits (the contract checks it, and the web field removes anything else). It is written to SteamCMD's standard input.
- **End.** Abort (`challenge/abort`) stops the process, stores the status `UNAUTHENTICATED`, and sends `steam.auth.status` (`UNAUTHENTICATED`) and `steam.auth.challenge.expired`. After 90 s without an answer the challenge expires, the status becomes `EXPIRED`, and both events are sent.
- **Who sees it.** The events go to every connected operator through the broadcast hub, and any signed-in operator can answer.
- **In the browser.** `SteamGuardProvider` (mounted in the signed-in shell) receives the challenge on the shared realtime stream. It opens `SteamGuardChallengeModal` on any page as soon as the challenge arrives, with a countdown; closing the dialog cancels the sign-in. A challenge that ends by `steam.auth.challenge.expired` or by the local timeout (not by an abort, a status change or a failure) raises a red toast and a bell entry (`steam.auth.expired`). `useSteamAuthChallenge` reads that state ([frontend](frontend.md#8-realtime)).

| Event                          | Payload                                                                            |
| :----------------------------- | :--------------------------------------------------------------------------------- |
| `steam.auth.status`            | `{ status }`                                                                       |
| `steam.auth.challenge`         | `{ challengeId, type, timeoutSeconds, createdAt }`                                 |
| `steam.auth.challenge.expired` | `{ challengeId }`                                                                  |
| `steam.auth.failed`            | `{ code, reason? }` (`reason` only for `STEAM_LOGIN_FAILED`, up to 200 characters) |

On `steam.auth.failed` the hook shows a red toast and the page shows the reason next to the session status until the next sign-in. The reason is not stored: a browser that was not connected sees the `Unauthenticated` tag on its next load.

## 5. Workshop through the Steam Web API

`SteamWorkshopService` calls three endpoints on `api.steampowered.com`, each with a 10 s timeout:

| Endpoint                                      | Used for                             | Key needed |
| :-------------------------------------------- | :----------------------------------- | :--------- |
| `ISteamRemoteStorage/GetPublishedFileDetails` | Details of items, 50 per request     | No         |
| `ISteamRemoteStorage/GetCollectionDetails`    | The items of a collection, up to 200 | No         |
| `IPublishedFileService/QueryFiles`            | Text search in the DayZ Workshop     | Yes        |

- **Lookup** (`POST /workshop/lookup`) takes a Workshop id or a URL. A URL is accepted only on `steamcommunity.com`. An id is 1 to 20 digits. A collection is expanded to its items.
- **Search** (`GET /workshop/search`) needs the Web API key and fails with `STEAM_WEB_API_KEY_REQUIRED` without it. The key is decrypted for the request and sent to Steam as the `key` query parameter, as the Steam API requires.
- **Update check** compares the item's last update time at Steam with the time stored for the mod ([mods](dayz-domain.md#5-mods)).
- **Errors** are `STEAM_WORKSHOP_INVALID_INPUT`, `STEAM_WORKSHOP_NOT_FOUND` and `STEAM_WORKSHOP_API_ERROR`, each with an HTTP status.

## 6. Settings page (`/settings/steam`)

`SteamSettingsView` is one form on `useEditableForm`: the SteamCMD, Workshop and meta paths, the auth mode (anonymous, or an account with user name and password), custom branch and branch password, the app ids, and the Web API key. A password or key field left empty keeps the stored value, and the page has explicit actions to change a password or to clear the key on save. The meta path field is labelled `SteamCMD Working Folder`. The page also shows the sign-in failure message (`role="alert"`) and the session status tag (`Authenticated (Token Cached)`, `Steam Guard 2FA Pending`, `Session Expired`, `Unauthenticated`), the storage bar, the diagnostics modal and the Steam Guard modal.

## 7. Web and server drift check

Compared on 2026-11-24:

- **Consistent:** the session statuses, the challenge types, the code format (5 uppercase letters or digits), the events and the settings fields all come from `libs/api-contracts`. The web status labels cover all four statuses.
- **Written more than once:** the 90 s challenge timeout (contract default, daemon constant, web fallback), and the path rules (TD-13).
- **App ids:** the contract names the stable and experimental server ids, but the page offers free numeric inputs.

## 8. Known gaps

- No install, update or download through SteamCMD yet (section 1).
- Path validation exists in several copies (TD-13), and the free-space check falls back to a fixed 100 GB when the platform cannot report it (TD-14).
- The macOS location of SteamCMD's session files is unverified; it uses the Windows rule, the folder of the binary (section 3).
- Steam features that do not exist yet in the backlog: `DSM-00133`, `DSM-00146`, `DSM-00159`.
