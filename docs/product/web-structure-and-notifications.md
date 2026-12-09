# Web structure and notifications

Status: Approved.

Scope: package R11 of the [fix roadmap](../engineering/fix-roadmap.md). Findings from the tech debt register: `TD-08`, `TD-WEB-010` and `TD-WEB-012`. `TD-WEB-013` (unhandled promises) and the translations (R13) stay out.

## 1. Current state

- The product rule: a toast reports the result of a request, and the bell lists background events. The code does not follow it. `notifySuccess`, `notifyWarning`, `notifyInfo` and `notifyApiError` each write the toast and a bell entry, so the bell mirrors about 116 call sites.
- Background events never reach the bell. `server.stop.failed` and `server.restart.failed` update the query cache only. The Steam sign-in outcome events show as toasts raised by `SteamGuardProvider`; the Steam Guard code request is a persistent banner under the header, not a toast. A challenge that ends unanswered raises a red toast and a bell entry (`steam.auth.expired`).
- The bell store (`notification.store.ts`) is in memory with a limit of 50 entries. A page reload empties it. The only other writer is the per-user FAQ greeting in `Header`.
- Two call sites use `notifyInfo` (`useSteamSessionActions` twice), although no info toast is planned.
- Five components are very large and mix data fetching, form state, validation and markup: `ModsView` (1,013 lines), `SteamSettingsView` (965), `AddModModal` (811), `ServerSettingsView` (754) and `ImportModsModal` (638). `server-config` already shows the target shape (`useConfigEditSession`, `ServerConfigCard`).
- `TD-WEB-012`: two non-null assertions in `ImportModsModal`, a wrong log text in `session-storage.driver.ts`, and four mutations in `profile.mutations.ts` without `onError`.

## 2. Decisions

| Id  | Decision                                                                                                                                                              |
| :-- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | A toast reports the result of a request. The bell lists background events. A request result never goes to the bell (earlier decision).                                |
| D2  | Three branches, in order, each merged before the next starts: `cr/web-notifications` (part A), `cr/web-mods-split` (B), `cr/web-settings-split` (C).                  |
| D3  | The splits change structure only. Behavior, copy and visible layout stay as they are. Each split keeps its tests passing and adds tests for the new hooks.            |
| D4  | A failed request that the form shows inline raises no error toast. Every other failure keeps its red toast. A success keeps its green toast. (product owner decision) |

## 3. Requirements

### Part A: toasts and the bell

- R-NTF-1: `notifySuccess`, `notifyWarning`, `notifyInfo`, `notifyError` and `notifyApiError` raise a toast only. They no longer write to the bell store.
- R-NTF-2: One function, `notifyBackground`, adds a bell entry for a background event. It does not raise a toast. The events listed in decided point Q1 call it.
- R-NTF-3: The bell store keeps its entries across a page reload (decided point Q2). It stays bounded, is cleared on sign-out, and is separate per user.
- R-NTF-4: The FAQ greeting entry keeps working as it does now.
- R-NTF-5: The four `notifyInfo` call sites follow decided point Q3.
- R-NTF-6: A bell entry has a severity, a title, a description and a time. An entry can link to the place where the operator can act (for example the server's Stop tile), through the existing action fields. Part A adds no link for the stop and restart entries, because the action handler is not persisted with the history.
- R-NTF-7: When a request fails with a 400 that carries `fieldErrors` and the form shows them inline, no error toast is raised. The form hook decides: `reportServerErrors` returns `true` when it showed at least one field error, and the call site raises `notifyApiError` only when it returns `false`.
- R-NTF-8: Every other failure raises a red toast as today: a 400 without `fieldErrors`, 401, 403, 404, 409, 413, 418, 429, 5xx and lost connection. Every success raises a green toast.
- R-NTF-9: After a rejected save the form focuses and scrolls to the first invalid field, as it does for a client-side check (`focusFirstInvalidField`). Mutations without a form keep their toast for every failure. The call sites that raise a toast next to inline errors today are found and fixed, and each is checked in the running app.
- R-NTF-10: The register marks `TD-08` resolved, and the design system states the toast and bell rule.

### Part B: mods views

- R-STR-1: `ModsView`, `AddModModal` and `ImportModsModal` are each split into a data hook, a form or state hook and presentational parts. No file passes 400 lines, and no component mixes a request with markup.
- R-STR-2: The two non-null assertions in `ImportModsModal` are removed (`TD-WEB-012`).

### Part C: settings views

- R-STR-3: `SteamSettingsView` and `ServerSettingsView` are split the same way, under the same size limit.
- R-STR-4: The `session-storage.driver.ts` log text is fixed, and the four profile mutations get one place for error handling, as the register recommends.

### Every part

- R-ALL-1: Each new hook and part has tests. Coverage of the five views is not lower than today and the changed lines are covered.
- R-ALL-2: A live pass checks the changed screens, both themes, and every action of a split view (nothing may behave differently).
- R-ALL-3: The register marks each finding resolved, and the roadmap shows the part as implemented.

## 4. Out of scope

- Server-stored notification history, push notifications, a notification page, and a mark-as-read sync between devices (already excluded in the backlog).
- New background events beyond Q1, and the startup health notification (`DSM-00347`).
- `TD-WEB-013` (unhandled promises), translations (R13), control fixes (R12).

## 5. Decided points

| Id  | Question                                                   | Recommendation                                                                                                                                                                                                                                                                                                                        | Alternative                                                                   |
| :-- | :--------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------- |
| Q1  | Which events go to the bell?                               | The events the server already sends and the app already handles without a toast: `server.stop.failed`, `server.restart.failed`, the Steam sign-in failure (`steam.auth.failed`) and an unanswered Steam Guard request (`steam.auth.expired`). Lost and restored connection stay toasts because they answer the operator's own action. | Add `server.status.changed` (every start and stop). It would be noisy.        |
| Q2  | Where is the bell history stored?                          | `localStorage`, one key per user, 50 entries, cleared on sign-out. It is simple and needs no server change.                                                                                                                                                                                                                           | A server inbox (excluded in the backlog) or `sessionStorage` (lost on close). |
| Q3  | What happens to the four `notifyInfo` call sites in Steam? | Keep them as toasts without the bell entry. They report the result of an operator action (sign-in started, challenge sent). Info toasts stay a supported kit type.                                                                                                                                                                    | Turn them into inline notices in the Steam view.                              |
| Q4  | Branch split of D2 (notifications, mods, settings)?        | Yes, in this order. Part A is small and unblocks nothing else, so it goes first.                                                                                                                                                                                                                                                      | Notifications last.                                                           |
