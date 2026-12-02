# Server structure

Status: Approved.

Scope: package R9 of the [fix roadmap](../engineering/fix-roadmap.md). Findings from the tech debt register: `TD-SRV-003`, `TD-SRV-004`, `TD-SRV-005`, `TD-SRV-009`, `TD-SRV-010`, `TD-SRV-011`, `TD-SRV-012`, `TD-SRV-014`, `TD-SRV-016`, and the date split of `TD-LIB-004`. `TD-SRV-006` and `TD-SRV-007` are already resolved. The daemon keeps its behavior; the code moves into services and shared helpers. The two exceptions are the password hash format (R-HASH) and the new log entries (R-LOG).

## 1. Decisions

| Id  | Decision                                                                                                                                                      |
| :-- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| D1  | Validation stays Zod only. One helper replaces the repeated parse-and-reply blocks. Fastify JSON schemas stay only where they exist today (`auth`, `health`). |
| D2  | The password hash gets a versioned format with its cost. Old `salt:hex` hashes still verify and are rehashed at the next successful sign-in.                  |
| D3  | All items ship on one branch, `cr/server-structure`, in ordered commits (see section 4).                                                                      |
| D4  | The wire and database date split (moved from R6) is done here as its own commit, after the services.                                                          |

## 2. Requirements

### Services (TD-SRV-003)

- R-SVC-1: `ServerService`, `ModService` and `SteamSettingsService` hold the business rules now written in `routes/servers.ts`, `routes/server-mods.ts` and `routes/steam.ts`: port conflict and port picking, defaults read from disk on creation, preset merge and replace planning, and settings encryption.
- R-SVC-2: A route handler parses the request, calls one service method and shapes the response. It holds no domain rule.
- R-SVC-3: Each service has unit tests that run without an HTTP request. Existing route tests keep passing unchanged, which proves the HTTP behavior is the same.
- R-SVC-4: Status codes, error codes, error messages and response bodies do not change.

### Shared helpers (TD-SRV-004, TD-SRV-005)

- R-HELP-1: The session activity throttle (60 seconds) is defined once in `touchSession`. Verified: the register entry about a second copy in the refresh route is stale, so no code change is needed for it.
- R-HELP-2: One SSE writer serves both `SseHub.subscribe` and `openEventStream`. The heartbeat and the `reply.hijack()` handling exist once. Event format and heartbeat interval do not change.
- R-HELP-3: One helper parses a request part with a Zod schema or sends the standard validation error. The inline blocks that build the same error response are replaced with it. The error body does not change.
- R-HELP-4: The central role check (`TD-01`) is already in place and is not touched.

### Hygiene (TD-SRV-009, TD-SRV-010, TD-SRV-011, TD-SRV-016)

- R-CATCH-1: Each of the 31 swallowing `catch` blocks in the daemon either gets a one-line comment with the reason (a process that already exited, a best-effort cleanup) or logs the error at `debug`. No `catch` that hides a real failure remains.
- R-CATCH-2: Synchronous file calls (`existsSync`, `statSync`, `readdirSync`, `statfsSync`) in request paths of the Steam runner and the Steam path service use the promise-based `fs` API (6 calls in the runner, 12 in the path service, and `steam-session-dir.ts`). Results are unchanged.
- R-LOG-1: A failed sign-in (wrong password, unknown user) and a rate-limit hit write a `warn` log line with the user name as typed, the client address and the reason. The log never contains a password, a token or a hash.
- R-LOG-2: The response to the client does not change and still does not say whether the user exists.
- R-DEP-1: A `pnpm-workspace.yaml` override with the selector `fast-uri@<3.1.9` set to 3.1.9, so newer copies are not downgraded. `pnpm audit --prod` reports no advisory for it.
- R-NNA-1: `@typescript-eslint/no-non-null-assertion` is an error for production code (spec, test, fixture and story files are exempt), and the seven existing uses are replaced with a check or a typed helper. This changes `eslint.config`, which is not `.agents/checks.json`.

### Password hash (TD-SRV-012)

- R-HASH-1: A new hash is stored as `scrypt$N$r$p$salt$hash`. The cost values come from one place.
- R-HASH-2: `verifyPassword` accepts both the new format and the old `salt:hex` format. The unknown-user path still runs exactly one scrypt call, with the same timing behavior as today.
- R-HASH-3: After a successful sign-in with an old-format hash or an out-of-date cost, the hash is replaced with a current one in the same request. A failed sign-in never rewrites a hash.
- R-HASH-4: A malformed stored hash fails the check and never throws.
- R-HASH-5: Password rules (length, characters) do not change.

### Path inspector (TD-SRV-014)

- R-FS-1: One builder creates a path status from a base and an issue. The 27 hand-written literals and the eight repeated early returns use it. The output for every existing input is identical.
- R-FS-2: The permission problem gets its own code and message instead of `INSTALL_DIR_MISSING`. This is a contract change: the code is added to `libs/api-contracts` and to the web messages.
- R-FS-3: `inspect()` takes the platform as an input instead of reading `process.platform`.
- R-FS-4: The validate-paths response carries a required `writesProbeFile: true` field, and the path-check UI shows one line under the check button: "The check briefly writes and removes a small temporary file in the profile and BattlEye folders." A probe file left by an earlier crash (`.dsm_fs_probe_*.tmp`) is removed at the next check.

### Date split (TD-LIB-004)

- R-DATE-1: Wire schemas in `libs/api-contracts` accept and produce ISO strings only. The 11 fields that use `z.string().datetime().or(z.date())` become `z.string().datetime()`.
- R-DATE-2: Conversion between `Date` and string happens once, in the mapping code that turns a database row into a response. No schema accepts a `Date`.
- R-DATE-3: JSON on the wire does not change: the same fields carry the same ISO strings.

### Register and docs

- R-DOC-1: `docs/tech-debt.md` marks each finding resolved with a one-line note.
- R-DOC-2: The fix roadmap shows R9 as implemented. Docs that describe the server layout (architecture, conventions) match the new services.

## 3. Out of scope

- Response schemas for every route, and Fastify schemas generated from the contracts (D1).
- The Windows process check (`TD-LIB-006`): the poll only checks the pid, so the register entry is corrected and no code changes.
- Config and Steam sign-in services that already exist.
- Audit trail storage for failed sign-ins (R-LOG-1 writes the log only).

## 4. Commit order

1. Docs: this document.
2. Shared helpers: session helper, SSE writer, parse-or-send helper (R-HELP).
3. Services: `ServerService`, `ModService`, `SteamSettingsService` (R-SVC), one commit each.
4. Path inspector (R-FS).
5. Password hash (R-HASH).
6. Date split (R-DATE), after the services.
7. Hygiene: catch blocks, async fs, sign-in log, `fast-uri`, non-null rule (R-CATCH, R-LOG, R-DEP, R-NNA).
8. Register and docs (R-DOC).

## 5. Open points

- None at this time.
