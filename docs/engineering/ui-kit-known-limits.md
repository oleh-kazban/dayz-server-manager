# Known limits: UI kit (R12) and earlier work

Status: Draft. A working list of limits and unchecked points. The first sections come from R12; the later sections are recovered from the reports of R1 to R11 and of the work before R1. Each item is a candidate for a register entry, a backlog item or a decision. Part D (editor and log viewer) is not covered yet.

Legend: **Open** = needs work or a decision. **Accepted** = a conscious trade-off. **Unverified** = not checked in a browser or with a tool.

## Part A: basic controls

| Item                                   | State      | Note                                                                                                                    |
| :------------------------------------- | :--------- | :---------------------------------------------------------------------------------------------------------------------- |
| Hover colors of `--color-danger-hover` | Unverified | Chosen by the development agent. Hex values were read, no contrast was computed. Needs a design check in all 12 themes. |
| Dark themes in part A and B stories    | Unverified | Live passes ran mostly in the default theme.                                                                            |

## Part B: composite controls and `FileUploader`

| Item                                                  | State    | Note                                                                                         |
| :---------------------------------------------------- | :------- | :------------------------------------------------------------------------------------------- |
| `DatePicker` trigger loses the spoken "required"      | Accepted | `aria-required` is invalid on `role="button"`. The visible marker remains.                   |
| `DatePicker` day cells are 28 px and use `text-micro` | Accepted | No matching tokens exist. Below the 36 px control rule.                                      |
| `FileUploader` size, type and extra-file messages     | Open     | Fixed English text. Moves to R13 (translations).                                             |
| `FileUploader` pending focus in controlled mode       | Open     | If the parent ignores a change, the pending focus stays until the next `currentFile` change. |
| `TagInput` `maxTags` of 0                             | Accepted | Means unlimited for the input.                                                               |
| Locale support in `DatePicker`                        | Accepted | Maps only en, de and uk. Polish, Italian and French fall back to English until R13.          |

## Part C: data display

| Item                                          | State      | Note                                                                                                                                                                                       |
| :-------------------------------------------- | :--------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Drag-and-drop column moves are not announced  | Open       | The `useSortableList` hook does not report which column moved. Fix: pass the moved id to `onReorder` and update its tests. Keyboard moves are announced.                                   |
| `Table` loading rows                          | Open       | One wide bar per row (a single cell with `colSpan`). No per-column skeleton shapes. `ModsTable` does not use `isLoading` yet (its screen has its own loading handling).                    |
| `Table` sticky header                         | Open       | Named in TD-UI-050, not built.                                                                                                                                                             |
| `Skeleton` shimmer color                      | Unverified | Uses `via-surface-hover`. Seen only in the dark theme `obsidian`. Contrast against the track is low (pre-existing).                                                                        |
| `Skeleton` fixed pixel heights in app screens | Open       | Screens pass heights copied from final content (96, 320, 448). A content change brings layout shift back.                                                                                  |
| `ProgressBar` reduced motion                  | Open       | The indeterminate bar still slides when reduced motion is on (TD-UI-034).                                                                                                                  |
| `Tag` remove button margin                    | Accepted   | Uses `-mr-1` as the spacing utility. No named token.                                                                                                                                       |
| `HeroBanner` `p-6 sm:p-7`                     | Accepted   | Standard spacing scale, left as is. No page uses `HeroBanner` yet, so `backgroundImage` has no real consumer.                                                                              |
| `Card` and `KpiCard` composition styles       | Accepted   | `Card` takes props, `KpiCard` and `EmptyState` take slots. Two styles remain.                                                                                                              |
| `Tabs` panel `tabIndex`                       | Open       | Every panel still has `tabIndex={0}`. The WAI-ARIA pattern recommends it only when the panel has no focusable content.                                                                     |
| `Tabs` default tab in compound mode           | Accepted   | Enabled triggers claim the default on mount (a layout effect), so the first enabled trigger to mount wins. Not tested for triggers that mount in an order different from the visual order. |
| `Header` "Workspace" link                     | Accepted   | Now uses the kit link style (it was muted before).                                                                                                                                         |
| `StatusTag` consumers                         | Accepted   | Only `ServerLifecycleCard` keeps `role="status"`. Other badges are static or table badges and lose the live region.                                                                        |
| Theme tokens added                            | Unverified | `--spacing-kpi`, `--spacing-hero`, `--spacing-card`, `--container-empty-state`, `--container-empty-description`. Verified to generate Tailwind classes. Not checked against each theme.    |

## Known items outside R12

| Item                                                 | State | Note                                                                                                                                                                        |
| :--------------------------------------------------- | :---- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ConnectionStatus.tsx` own `animate-spin`            | Open  | Its own spinner, not the kit `Loader`.                                                                                                                                      |
| Code editor React 19 `element.ref` warning           | Open  | Console warning from the editor.                                                                                                                                            |
| `apps/web` `text-[Npx]` leftovers                    | Open  | Hardcoded sizes outside the kit.                                                                                                                                            |
| Sign-out does not clear the query cache              | Open  | No register entry yet.                                                                                                                                                      |
| Stale `cr/backlog-state-aware-controls` pull request | Open  | Needs a decision.                                                                                                                                                           |
| Merged local branches                                | Open  | Not deleted without the user's approval.                                                                                                                                    |
| Translations of all new kit strings                  | Open  | R13. Applies to `kpiCard.loading`, `table.loading`, `table.columnMoved`, `breadcrumbs.showLess`, `tagSelect.search`, `fileUploader.removeNamed` and the other new messages. |
| Plural-aware messages                                | Open  | R13. `table.columnMoved` and similar need plural rules for Ukrainian and Polish.                                                                                            |

## How to use this list

- Pick up **Open** items when planning R13, R14 or the backlog.
- Re-check **Unverified** items in a live pass with all 12 themes before the release.
- Move an item into `docs/tech-debt.md` with an id when it is decided.

## Earlier work (R1 to R11): recovered from past reports

These items come from the closing reports of earlier packages. Most are live checks that were not possible or not done. Tests cover the code paths, so the risk is in the real environment.

### Security hardening (sessions, event streams, headers, rate limits)

| Item                                                                                        | State      | Note                                                                                              |
| :------------------------------------------------------------------------------------------ | :--------- | :------------------------------------------------------------------------------------------------ |
| Sign-out when the server is unreachable                                                     | Unverified | Unit tests only. Could not be forced in the browser.                                              |
| 60-second session grace boundary, heartbeat expiry, fail-closed session check               | Unverified | Unit and route tests only.                                                                        |
| Upgraded database with legacy session rows                                                  | Unverified | The migration deletes them. Unit-tested only.                                                     |
| Browser event streams closing after sign-out                                                | Unverified | Shown for script clients only. The browser tool lists a stream only when it ends.                 |
| Server log stream route                                                                     | Unverified | Needs a real DayZ log file. Route test only.                                                      |
| Client address from a peer outside the trusted list, `TRUST_PROXY=true`                     | Unverified | Every live request came from `127.0.0.1`. Tests only.                                             |
| Sessions page shows the recorded address                                                    | Unverified | Not checked in the browser.                                                                       |
| Security headers and the `400` for malformed JSON in the web app                            | Unverified | The web app was not run against them. A page that relied on the old `500` would show only in use. |
| Email sign-in (spaces, upper case, duplicates)                                              | Unverified | The live account has no email. Tests only.                                                        |
| Rate limit: 30 s delay, 15 min reset, one-minute change-password window, per-account budget | Unverified | No clock seam. Tests only (the window reset is not tested at all).                                |
| Legacy emails with non-ASCII or empty values                                                | Unverified | No known data.                                                                                    |
| Email field keeps the typed case after saving                                               | Open       | Cosmetic. The stored value is lower-case. The field shows what was typed until reload.            |

### Steam login handling (package D)

| Item                                                                              | State      | Note                                                                                                                         |
| :-------------------------------------------------------------------------------- | :--------- | :--------------------------------------------------------------------------------------------------------------------------- |
| Cached login without a password, full Steam Guard sign-in, real signed-in session | Unverified | Need a real Steam account. Manual steps for the owner (section 7 of the requirements).                                       |
| Steam Guard prompt through a pipe                                                 | Unverified | May need its own follow-up.                                                                                                  |
| First start where SteamCMD updates itself and exits                               | Unverified | A fresh copy needed no update. Unit tests only.                                                                              |
| Linux session folders (`~/Steam`, `~/.steam/steam`, `~/.local/share/Steam`)       | Unverified | Paths not verified. "Clear session" could delete the desktop Steam client's sign-in and settings on a machine that has both. |
| Storage write probe and CodeQL                                                    | Unverified | CodeQL may still flag it. A `mkdtemp` probe is the fallback.                                                                 |

### Storage, data location and daemon

| Item                                                                  | State      | Note                                                                                                                                   |
| :-------------------------------------------------------------------- | :--------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| Daemon exit with a mismatched native module (AC-6)                    | Unverified | Unit tests only.                                                                                                                       |
| Two working folders against one `DSM_DATA_DIR`                        | Unverified | Unit test only.                                                                                                                        |
| Relative install paths are refused                                    | Accepted   | Earlier code accepted them. Doc wording corrected.                                                                                     |
| `sync` does nothing while another session holds the config edit lock  | Accepted   | Behaviour change.                                                                                                                      |
| `DATABASE_PATH` or `DSM_BACKUP_DIR` set on a machine                  | Accepted   | The server now fails to start. Intended.                                                                                               |
| Server status turns green on a timer, not when the query port answers | Open       | Wrong green dot is a trust problem. Proposed backlog item (slice of `DSM-00114`, P1). Which line DayZ prints when needs a real server. |

### Accessibility in components in use (R5) and UI foundations (R6)

| Item                                                                             | State      | Note                                                          |
| :------------------------------------------------------------------------------- | :--------- | :------------------------------------------------------------ |
| Table checkbox column and keyboard access for clickable rows                     | Accepted   | Not built. No screen uses them (`TD-UI-049`).                 |
| Pagination footer live, 320 px pagination, diff panes                            | Unverified | Pagination needs a Steam search. Diff panes unit-tested only. |
| Tab list scroll into view on first mount                                         | Open       | The active tab scrolls into view, but not on first mount.     |
| Dark theme and reduced motion for the foundation stories                         | Unverified | Looked at in the light theme only.                            |
| `RootFallback`, FAQ modal, Steam diagnostics modal, sessions list in the web app | Unverified | Not looked at in the app after R6.                            |
| `Notice` `warning` role change                                                   | Accepted   | `warning` is `role="status"` now.                             |

### Overlays (R10) and web settings split (R11)

| Item                                                                                                    | State      | Note                                                                                                                                                                                                             |
| :------------------------------------------------------------------------------------------------------ | :--------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Confirmation dialogs (Stop, Force stop, config take-over, restore, overwrite, sessions, import replace) | Unverified | Buttons disabled or flows need state. Unit tests only.                                                                                                                                                           |
| Real touch screen                                                                                       | Unverified | Touch was simulated.                                                                                                                                                                                             |
| Popups other than `Select` (date picker, tag inputs, menus, notification menu) in the top layer         | Unverified | Unit tests only.                                                                                                                                                                                                 |
| Reduced motion for toasts                                                                               | Unverified | Not checked.                                                                                                                                                                                                     |
| A save or delete failure toast over its own modal                                                       | Unverified | Only the duplicate-mod error was seen. The "Delete Server" failure path never applied.                                                                                                                           |
| `AddModModal` red toast next to its inline message                                                      | Open       | Two cases: an invalid Workshop URL and a missing Steam Web API key. The `CLAUDE.md` rule does not cover them (not a 400 with `fieldErrors`). Recommendation: suppress the toast in both. Decision for the owner. |
| Server-side import rejection with field errors, Steam lookup success                                    | Unverified | Unit tests only. No network or key.                                                                                                                                                                              |
| Dark theme in the web app, Steam login modals, "Invalid Config Path" toast on the server page           | Unverified | The class toggle did not switch the app theme. Steam needs a real account.                                                                                                                                       |
| Sign-out does not clear the query cache                                                                 | Open       | No register entry yet.                                                                                                                                                                                           |

### Tooling and review gates

| Item                                      | State      | Note                                                                                                                                                                   |
| :---------------------------------------- | :--------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sonar accessibility rules and duplication | Unverified | `eslint-plugin-jsx-a11y` is not installed. Only the Sonar scan on the PR tells. The import label may need its text directly inside the `<label>` (changes the layout). |
| Six more `invalidateQueries` calls        | Open       | In `useConfigEditSession` (4), `useServerLifecycleAction` (1), `server-status.realtime` (1). Not flagged by Sonar.                                                     |
| `LogViewer` has no page                   | Accepted   | Not checked in the app. The live log page is `DSM-00208`.                                                                                                              |

## Work before R1: recovered from task reports (server, identity, platform)

Source: the private reports of the tasks done between 2026-11-18 and 2026-11-28 (`.agents/sdlc/`), plus the server audit notes. Items from sessions whose transcripts hold no limit lists are not covered. Check each item against the current code before acting on it.

### Identity: secret key, roles and setup account

| Item                                                                                                     | State      | Note                                                                                                                                                                        |
| :------------------------------------------------------------------------------------------------------- | :--------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Former public session secrets are rejected by exact match only                                           | Accepted   | A near copy of a shipped secret passes the check.                                                                                                                           |
| Role migration `UPDATE users SET role = 'admin' WHERE role != 'admin'` (`libs/database` `migrations.ts`) | Unverified | The role-model review asked whether it is keyed by id and runs once. If it re-runs at each start it would reset the `root` and `setup` rows. The answer was never recorded. |
| Setup account has only the IP rate limit                                                                 | Accepted   | 10/min per IP on `/setup/root` and login. The setup password has 192 bits. No per-account lockout (out of scope).                                                           |
| Sign-out of the setup account is client-only                                                             | Accepted   | No logout endpoint. The server session stays valid until its cap (at most 60 minutes).                                                                                      |
| Crash between the setup file rename and the commit                                                       | Accepted   | A file without an account can remain. The next start replaces both.                                                                                                         |
| `useEditableForm` and its unsaved-changes guard on `/setup` (no app shell)                               | Unverified | Never checked outside `AuthedLayout`.                                                                                                                                       |
| Setup form shows "Could not reach the server" for any non-`ApiError`                                     | Open       | A programming error would be mislabelled as a network error (review nit UR-1).                                                                                              |
| `DSM_ADMIN_PASSWORD` and the seeded admin in README and overview                                         | Unverified | Review asked whether the doc edit was deferred to the 3b commit. Check the docs say nothing about the seed.                                                                 |
| Seeded admin account (`SEC-03` in the server audit)                                                      | Unverified | The most serious server audit item. The first-run setup removes the seed. Confirm no path still creates it.                                                                 |

### Sessions, event streams and sign-in protection

| Item                                           | State      | Note                                                                                                                                                 |
| :--------------------------------------------- | :--------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| Events are broadcast to every connected client | Open       | The hub keeps `userId` and `sid` server side but does not filter events per user (D8, out of scope).                                                 |
| `TRUST_PROXY=true` address choice              | Accepted   | Residual risk documented (SR-1). Off and list modes are resolved.                                                                                    |
| Sign-in attempt counters live in memory        | Accepted   | A restart clears them. Storing them in the database is out of scope.                                                                                 |
| Eviction of the oldest attempt entries         | Accepted   | About 1 000 client-minutes of failures against distinct names (10 000 entries) can evict a real account's active delay. Bounded by the per-IP limit. |
| Change-password guessing with a stolen token   | Accepted   | Capped at 5/min per user. No escalation after repeated failures (SR-1).                                                                              |
| `scryptSync` blocks the event loop             | Accepted   | About 35 ms per attempt. Bounded by the IP limit and the guard.                                                                                      |
| `Retry-After` header on a 429                  | Unverified | Not needed by the web app (it reads the body `params`). Not checked end to end.                                                                      |
| No Content Security Policy                     | Open       | Waits until the daemon serves the SPA (SEC-07 follow-up). Check the SPA's referrer behaviour then.                                                   |

### Server lifecycle and platform

| Item                                                                                                           | State      | Note                                                                                                                             |
| :------------------------------------------------------------------------------------------------------------- | :--------- | :------------------------------------------------------------------------------------------------------------------------------- |
| `readopt` turns a live `starting` process into `running` without a startup window                              | Open       | Pinned by `service.spec.ts`. Noticed during the stopping-server fix. Needs its own backlog item.                                 |
| Stopping server re-adoption                                                                                    | Accepted   | Listed as a known limitation in the DSM-00168 requirements and QA report.                                                        |
| Confirmation dialog focus on Cancel                                                                            | Open       | The web tests stub the dialog, so a consumer change can drop the post-`showModal` focus without a failing test.                  |
| Storybook with a lowercase drive letter on Windows                                                             | Open       | The wrapper fix is tested with the build arguments. Not tested end to end through the Nx target. Start servers from `D:\`.       |
| `server-fs-inspector.service.ts` (914 lines) and `server-dz-config.service.ts` (845 lines)                     | Open       | The server audit read their structure only, not line by line. The register says so. The mods and Steam routes were also skimmed. |
| Docs restructure leftovers (rename of the design docs, `faq.md` and `history.md` move, generated `roadmap.md`) | Unverified | Listed as "not done" mid-session. Later work probably finished them. Check the docs tree.                                        |

## Part D: editor and log viewer

| Item                                                                                                        | State      | Note                                                                                                                                                                                                                                                                                                                                    |
| :---------------------------------------------------------------------------------------------------------- | :--------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CodeDiffView` search panel                                                                                 | Open       | Only `CodeEditor` got the kit search panel. The diff view still uses CodeMirror's default panel (English labels, 25 px controls).                                                                                                                                                                                                       |
| `+`/`-` gutter markers depend on the private `buildDOM` property of the `@codemirror/merge` deletion widget | Accepted   | A `@codemirror/merge` upgrade can break the markers. Keep a test that reads them.                                                                                                                                                                                                                                                       |
| `LogViewer` with a CSS string `height`                                                                      | Open       | The window size is read from `clientHeight` only when `height`, `lines.length` or `following` change. No `ResizeObserver`, so a CSS-only resize keeps the old window.                                                                                                                                                                   |
| `detectLogSeverity` colors the words exception, crash and fatal anywhere in a line                          | Accepted   | Owner decision. The level word (`ERROR`, `WARNING`, `WARN`, `SCRIPT (E)`, `SCRIPT (W)`) must sit at the line start after the optional clock prefix, but these three whole words match anywhere, so a player or mod named "Crash" colors its line as an error. Check against real DayZ RPT files before the live log page (`DSM-00208`). |
| Search panel in a read-only editor                                                                          | Accepted   | The replace row is hidden.                                                                                                                                                                                                                                                                                                              |
| Search panel and diff stories                                                                               | Unverified | Stories load and their `play` functions pass in Storybook. Seen only in the `obsidian` dark theme. Other themes, reduced motion and the search panel on a phone width not checked.                                                                                                                                                      |
| `CodeEditor` `onChange` serializes the whole document                                                       | Open       | `TD-UI-062` part: not measured. Matters if a large-file editor (for example `types.xml`) is built.                                                                                                                                                                                                                                      |
| `LogViewer` has no app consumer                                                                             | Accepted   | `DSM-00207` and `DSM-00208`. Prop names and anchored severity are untested against a real log page.                                                                                                                                                                                                                                     |
| `CodeEditor` `disabled`                                                                                     | Accepted   | Shown as read-only (still focusable, has `aria-disabled`), and the hidden `name` input still submits its value.                                                                                                                                                                                                                         |
| Search panel labels outside React                                                                           | Accepted   | The panel is a separate React root. Labels follow the provider through a holder updated by the editor. Not checked with a live language switch.                                                                                                                                                                                         |

## Open questions for the product owner

Decisions that are still open. Each has a recommendation. Remove a row when it is decided and move the result into the register or the requirements.

| Question                                                                                                                                                 | Recommendation                                                                                                                      | Where it came from     |
| :------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- | :--------------------- |
| `AddModModal` raises a red toast next to its inline message for an invalid Workshop URL and for a missing Steam Web API key. Suppress the toast in both? | Yes. The message is already under the field, and the rule in `CLAUDE.md` says inline failures raise no toast.                       | R11 web settings split |
| Server status shows green on a timer, not when the query port answers. Add a backlog item (slice of `DSM-00114`) and at which priority?                  | Add it as `P1`: a wrong green dot is a trust problem. First check which line DayZ prints and when on a real server.                 | Server lifecycle work  |
| Linux Steam session folders: should "Clear session" delete only the folders inside Aegis's own SteamCMD directory?                                       | Yes. Never touch `~/Steam`, `~/.steam/steam` or `~/.local/share/Steam`, which can belong to the desktop client.                     | Steam login handling   |
| Sign-out does not clear the web query cache. Add a register entry and fix it?                                                                            | Yes: clear the cache on sign-out so the next user never sees stale data.                                                            | R11 and web audit      |
| `readopt` turns a live `starting` process into `running` without a startup window. Own backlog item?                                                     | Yes, with the test that pins the current behaviour updated in the same change.                                                      | Stopping-server fix    |
| Role migration `UPDATE users SET role = 'admin' WHERE role != 'admin'`: confirm it runs once.                                                            | Check `migrations.ts` and add a test that re-running it keeps `root` and `setup`.                                                   | Role model review      |
| Should the diff view get the kit search panel too?                                                                                                       | Later. It is read-only text, so the default panel is acceptable until a user asks.                                                  | R12 part D             |
| Should drag-and-drop column moves be announced?                                                                                                          | Yes, with a small hook change (report the moved id). Do it with R13 if the strings need translation anyway.                         | R12 part C             |
| Merged local branches, the stale `cr/backlog-state-aware-controls` pull request and the WSL copy: delete?                                                | Delete the merged local branches after you confirm. Close the stale pull request. Keep the WSL copy until you say it is not needed. | Housekeeping           |
| R7 backlog drafting: when?                                                                                                                               | After R13, once the kit is stable.                                                                                                  | Fix roadmap            |
| `apps/web` `text-[Npx]` leftovers: fix in R14 with the lint rule, or separately?                                                                         | R14, so the rule catches new ones at the same time.                                                                                 | UI foundations         |
| Do the 12 themes need a contrast pass (danger hover, skeleton shimmer, warning on dark)?                                                                 | Yes: one pass over all themes before the release, with a measured table.                                                            | R8 to R12              |
