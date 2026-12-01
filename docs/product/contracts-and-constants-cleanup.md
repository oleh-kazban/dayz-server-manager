# Contracts and constants cleanup

Status: Implemented.

Scope: package R6 of the [fix roadmap](../engineering/fix-roadmap.md). Findings from the tech debt register: `TD-13`, `TD-12`, `TD-09`, `TD-10`, `TD-14`, `TD-SRV-017`, and the constants and rules part of `TD-LIB-004`. Each rule or value is defined once, in the library that owns it, and every other place imports it.

## 1. Decisions

| Id  | Decision                                                                                                                                                                                                                                                           |
| :-- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | The path check refuses `..` only as a whole path segment. `C:\dayz\my..mods` is accepted, `C:\a\..\b` is refused. This is a behavior change for the contract, the Steam path check and the server path check.                                                      |
| D2  | When free disk space cannot be measured, the result is "unknown". The 1 GB guard is not enforced and the diagnostics say the free space is unknown. No fixed value is invented.                                                                                    |
| D3  | The split of wire dates and database dates (`z.string().datetime().or(z.date())`, 11 fields) moves to R9, where the mapping layer is changed anyway. R6 changes constants and rules only.                                                                          |
| D4  | The error codes `INVALID_APP_ID`, `INVALID_BRANCH_NAME` and `STEAMCMD_PROCESS_TERMINATED` are removed from the contract, the web messages and the tests.                                                                                                           |
| D5  | The RCON client keeps its own printable-ASCII check (0x20 to 0x7e). It guards the BattlEye wire protocol and is wider than the contract on purpose. The contract rule stays the stricter user-facing rule. This is stated in the code comment and in `TD-LIB-004`. |

## 2. Requirements

### Path rules (TD-13)

- R-PATH-1: `libs/api-contracts` exports one pure function that checks a path lexically (length 1 to 512, no null byte, no control character, no `<>"|?*`, `..` only refused as a segment, colon only in a Windows drive prefix). `safePathSchema` is built on it.
- R-PATH-2: `SteamPathService.validateLexicalPath`, `validateLexicalCandidate` and the launch compiler's install path check call that function and add only what is specific to them (absolute form, platform match). They keep their error codes and result shapes.
- R-PATH-3: A path with `..` inside a segment name (`my..mods`) is accepted everywhere. A path with a `..` segment (`a/../b`, `..\\b`, `a\\..`) is refused everywhere, with `/` and `\` both treated as separators.
- R-PATH-4: All other inputs give the same result as today.

### Server defaults (TD-12)

- R-DEF-1: The game, query and RCON default ports and the allowed port range are each defined once in `libs/api-contracts`. The contract schemas, the database schema, the servers route (query port search range start) and the create dialog use them. `DEFAULT_STEAM_QUERY_PORT` in `libs/dayz-config` is the same value as the contract default, or is imported from one place both libraries can reach without a circular dependency.
- R-DEF-2: The SQL migration keeps its literal values (a migration must not change when a constant changes). A test pins the migration default to the constant.
- R-DEF-3: The values do not change: game 2302, query 27016, RCON 2310, range 1024 to 65535.

### Password rule (TD-09)

- R-PASS-1: The web change-password form and the strength bar use the length limits and character rules exported from `libs/api-contracts` (`credentials.contract.ts`). `validateNewPassword` and the numbers 8 and 64 in `PasswordStrengthBar` are removed.
- R-PASS-2: The form shows the same messages as the server for the same input. No rule is relaxed or tightened.

### Unused error codes (TD-10)

- R-ERR-1: The three codes are removed from `error.contract.ts`, from `en-US.ts` and from any test or fixture that names them. `pnpm typecheck` passes.

### Steam constants (TD-14)

- R-STEAM-1: The Steam Guard timeout (90 seconds) is defined once in `libs/api-contracts` and used by the contract default, the daemon and the web modal. The web modal's `|| 90` fallback is removed.
- R-STEAM-2: The storage thresholds (1 GB minimum, 10 GB danger, 20 GB warning) are defined once in `libs/api-contracts` and used by the Steam path service, the diagnostics modal and the settings page.
- R-STEAM-3: When `statfs` is not available or fails, `getAvailableDiskSpace` returns no value. The 1 GB guard is skipped, the path check result carries no `freeBytes`, and the diagnostics and settings pages show "free space unknown" (the settings page already has this state).
- R-STEAM-4: When the space is measured, behavior is unchanged.

### Position helper (TD-SRV-017)

- R-POS-1: `libs/dayz-config` exports one helper that converts a text offset to a line and column. `DiagnosticSink` and `server-dz-config.service.ts` use it. The local `positionAt` copy is removed.
- R-POS-2: Line and column values are unchanged for all inputs, including an offset past the end of the text.

### Register and docs

- R-DOC-1: `docs/tech-debt.md` marks `TD-13`, `TD-12`, `TD-09`, `TD-10`, `TD-14` and `TD-SRV-017` resolved. `TD-LIB-004` is marked partly resolved: the constants and rules are done, the date split moves to R9, and the RCON check is kept on purpose (D5).
- R-DOC-2: The fix roadmap shows R6 as implemented.

### Behavior notes (found in review)

- A path segment made only of dots and spaces (`...`, `.. `) is refused like `..`, because Windows can treat it as the parent directory. Only a lone `.` is allowed.
- The Steam path check now also refuses control characters, as the contract and the server path check already did.
- The launch compiler keeps its own extra character check (`UNSAFE_PATH_CHARS`, which includes DEL) next to the shared `..` rule.

## 3. Out of scope

- Mod folder names (`mod.contract.ts`, `launch/paths.ts`) keep their own `..` rule.

- The date split in the contracts (R9), the RCON client acknowledgements (`TD-LIB-003`, R15), and any change to which characters a password or an RCON password may use.

## 4. Open points

- None at this time.
