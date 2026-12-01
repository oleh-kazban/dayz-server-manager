# Server registration and data location

Status: Implemented. D1 to D5 are decided and implemented as written.

Scope: six items from the tech debt register: `TD-WEB-004`, `TD-SRV-001`, `TD-SRV-002`, `TD-SRV-008`, `TD-SRV-013` and `TD-03`. They share one goal: Aegis starts the same way from any folder, says clearly when it cannot start, and does not change stored data without a visible action.

## 1. Decisions

| Id  | Decision                                                                                                                                                                                                                                                                                       |
| :-- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | **Decided.** The `serverDZ.cfg` read (`GET`) never writes. An explicit sync step brings the database in step with a file edited outside Aegis. The editor page calls it first, and it also runs when a server starts and when the config is saved.                                             |
| D2  | One setting, `DSM_DATA_DIR`, holds the database, the vault key, the session key, the setup file and the config backups. Without it the folder is `manager-data` in the working directory, as today. The resolved absolute path is printed in the start-up log.                                 |
| D3  | `DATABASE_PATH` and `DSM_BACKUP_DIR` are removed. Aegis has no release yet, so there is nothing to migrate. A start with either variable set fails with a message that names `DSM_DATA_DIR`, so an old setup does not silently use a new folder.                                               |
| D4  | Creating a server with an install path that is missing, or has no server executable, succeeds. The response carries a warning and the operator sees an amber warning toast. No new status is added to the server: the settings page already shows the path problem in the `serverDZ.cfg` card. |
| D5  | Node is pinned to the latest LTS (26) in `engines`, `.nvmrc` and CI. If the native SQLite module was built for another Node version, the daemon stops at start with the message "run `pnpm rebuild better-sqlite3`".                                                                           |

## 2. Requirements

### Explicit config sync (TD-SRV-013)

- R-SYNC-1: `GET /servers/:id/config/server-dz` changes nothing in the database: no revision is inserted, and the server's `queryPort` and `maxPlayers` are not touched.
- R-SYNC-2: `POST /servers/:id/config/server-dz/sync` compares the file on disk with the last stored revision. If they differ, it inserts one revision with the source `external` and updates `queryPort` and `maxPlayers` from the file (a query port that collides with another server is not applied, as today). It returns the same body as the `GET`. If nothing differs, it changes nothing.
- R-SYNC-3: Two sync calls at the same time insert at most one revision for the same file content.
- R-SYNC-4: The editor page calls the sync, then loads the config. A failed sync shows a red toast and the page still shows the file as read.
- R-SYNC-5: The same sync runs when a server starts and before a config save, so a start or a save never works from a stale copy.
- R-SYNC-6: When the file is missing, the sync does nothing and returns the "no file" answer.

### One data folder (TD-SRV-002, TD-SRV-008)

- R-DATA-1: `DSM_DATA_DIR` is part of the validated environment (D2). It must be a non-empty path. A relative value resolves against the working directory once, at start.
- R-DATA-2: The database (`database/manager.sqlite`), the vault key (`.vault.key`), the session key (`.session.key`), the setup file (`setup-credentials.txt`) and the config backups (`backups/configs`) are all resolved from that one folder. No other code reads `process.cwd()` for data.
- R-DATA-3: The start-up log prints the absolute data folder.
- R-DATA-4: `DATABASE_PATH` and `DSM_BACKUP_DIR` are no longer read. If either is set, the start fails with a message that tells the operator to use `DSM_DATA_DIR` (D3).
- R-DATA-5: Starting from another working directory with the same `DSM_DATA_DIR` opens the same data (same users, same servers, same encrypted secrets).

### Warning for a missing install path (TD-WEB-004)

- R-PATH-1: `POST /servers` still succeeds when the install folder does not exist or has no server executable. The response lists the problem as a warning with a code (D4).
- R-PATH-2: The web app shows one amber warning toast with a plain text that names the problem and says the server can be prepared later. The green "Server Created" toast still shows.
- R-PATH-3: The warning is not shown when the folder and the executable exist.
- R-PATH-4: A path with `..` is refused, as today. A relative path is now refused too, on create and on edit (the old check accepted it).

### Node version and native module (TD-SRV-001, TD-03)

- R-NODE-1: `package.json` has an `engines.node` range and the repository has an `.nvmrc`, both for Node 26 (D5). CI uses the same version. The README and getting started name the same version.
- R-NODE-2: If the daemon cannot load the SQLite native module, it logs one clear error that names the Node version, the module and the command `pnpm rebuild better-sqlite3`, and exits with a non-zero code. It does not show a raw stack trace first.
- R-NODE-3: Getting started describes the rebuild step.

## 3. Acceptance criteria

- AC-1: Open the `serverDZ.cfg` editor for a server whose file was edited outside Aegis: the page shows the new content and one `external` revision appears, created by the sync call. The same `GET` repeated alone changes nothing.
- AC-2: Call the sync twice in parallel: one revision.
- AC-3: Start the daemon from two different folders with `DSM_DATA_DIR` set: both show the same servers. The log shows the folder.
- AC-4: Start with `DATABASE_PATH` or `DSM_BACKUP_DIR` set: the daemon stops and names `DSM_DATA_DIR`.
- AC-5: Create a server with `C:\definitely\not\here`: a green "Server Created" toast and an amber warning toast.
- AC-6: Run the daemon with a native module built for another Node version: one clear message with the rebuild command, exit code 1.

## 4. Out of scope

- A migration of data from the old folders (no release exists).
- A server status for a missing install path (the clean-install wizard `DSM-00146` decides that).
- Changing how revisions are listed, restored or pruned.
