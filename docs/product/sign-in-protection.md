# Sign-In Protection: Requirements

|              |                                                                                                                                                  |
| :----------- | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Status**   | Approved by the product owner. Implemented                                                                                                       |
| **Audience** | Maintainers and AI agents                                                                                                                        |
| **Covers**   | Response time of sign-in, repeated failed sign-ins, email uniqueness, the change-password rate limit (part of roadmap package R1)                |
| **Related**  | [Identity and first-run setup](identity-and-first-run.md), [Session handling](session-handling.md), [Fix roadmap](../engineering/fix-roadmap.md) |

## 1. Goal

A person who does not know a password cannot learn from Aegis whether an account exists, cannot try passwords at machine speed against one account, and cannot make two accounts answer to the same login name.

## 2. Decisions

| Id  | Decision                                                                                                                                                                                                                                                                                       |
| :-- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Every sign-in that reaches the password check does the same amount of password work. An unknown login name verifies the password against a fixed dummy hash.                                                                                                                                   |
| D2  | A login name that contains `@` is matched against emails only. A login name without `@` is matched against usernames only. Usernames cannot contain `@`, so one login name never matches two accounts.                                                                                         |
| D3  | Emails are stored trimmed and in lower case. Matching and uniqueness ignore case and surrounding spaces. Rows that already exist are not rewritten.                                                                                                                                            |
| D4  | Aegis keeps one email for one account. A unique index on the normalized email enforces it. If existing data already holds duplicates, the start continues, the log names the accounts involved, and the index is tried again at every start. Until it exists, the application checks on write. |
| D5  | Signing in by email is refused for an email that more than one account holds. The username of those accounts still works.                                                                                                                                                                      |
| D6  | After 5 failed password checks for one account in a row, further attempts are refused for a delay. The delay is 1 second after the fifth failure and doubles with each further failure, up to 30 seconds. There is no permanent lockout.                                                       |
| D7  | An attempt made during a delay is refused without a password check and does not extend the delay. A correct password during a delay is refused as well.                                                                                                                                        |
| D8  | The counter for an account resets after a successful sign-in, and after 15 minutes without a failure. It lives in memory, so a restart clears it.                                                                                                                                              |
| D9  | An unknown login name is counted and delayed in the same way as a known one, so the answer does not show whether the account exists. The table of counters has a fixed size and entries expire; when it is full, unknown names are dropped first so they cannot push out real accounts.        |
| D10 | `POST /api/v1/profile/change-password` (also under `/api/v1/auth/profile`) allows 5 requests per minute for each signed-in user, across both paths.                                                                                                                                            |
| D11 | Usernames ignore case at sign-in and when an account is created (changed 2026-12-10, before that they were case-sensitive).                                                                                                                                                                    |

## 3. Requirements

### 3.1 Equal work

- **R-TIME-1.** A sign-in for an unknown login name, for an account whose password is locked, and for a wrong password all run one password verification. Their response times do not differ by more than normal variation.
- **R-TIME-2.** The verification for an unknown or locked account uses a fixed dummy hash that cannot match any password.

### 3.2 Login name matching

- **R-NAME-1.** A login name that contains `@` is trimmed, lower-cased and compared with the normalized email of each account.
- **R-NAME-2.** A login name without `@` is compared with the username ignoring case. If two accounts differ by case alone, only the exact spelling matches.
- **R-NAME-3.** If more than one account matches an email, the sign-in answers as for wrong credentials (D5).

### 3.3 Email uniqueness

- **R-MAIL-1.** An email set through the profile route is trimmed and lower-cased before it is stored.
- **R-MAIL-2.** Setting an email that another account already holds is refused with `409 AUTH_EMAIL_TAKEN` and the field error `email`.
- **R-MAIL-3.** A migration creates a unique index on the normalized email. If creating it fails because of existing duplicates, the start continues, the log lists the usernames that share an email, and the start tries to create the index again each time until it succeeds.
- **R-MAIL-4.** An account without an email is allowed. Any number of accounts may have none.

### 3.4 Repeated failures

- **R-FAIL-1.** After the fifth failed password check in a row for a login, further attempts get `429 AUTH_TOO_MANY_ATTEMPTS` with `retryAfterSeconds` in the error parameters, without any password work.
- **R-FAIL-2.** The delay is 1 second after the fifth failure, then doubles with each failure, and never exceeds 30 seconds.
- **R-FAIL-3.** Attempts refused during a delay do not count as failures and do not extend it.
- **R-FAIL-4.** A successful sign-in resets the counter. A counter with no failure for 15 minutes is dropped.
- **R-FAIL-5.** Failures are counted for the account when the login name matches one, and for the login name when it does not. A login name without `@` is counted ignoring case; an email is counted trimmed and in lower case. The table holds at most 10 000 entries. When it is full, an entry of an unknown login name is dropped first, then the entry that is closest to expiry.
- **R-FAIL-6.** The setup account follows the same rules.

### 3.5 Change-password rate limit

- **R-PWD-1.** A signed-in user can call the change-password route 5 times per minute. The limit applies to the user, across both paths of the route.
- **R-PWD-2.** The sixth call answers `429 AUTH_RATE_LIMIT_EXCEEDED`.

### 3.6 Web

- **R-WEB-1.** The sign-in form shows the delay: a red toast and the inline message state how many seconds to wait.
- **R-WEB-2.** The change-password form shows the existing rate-limit message in a red toast. Nothing else changes in the form.
- **R-WEB-3.** Messages for the new error codes exist in the English catalog.

## 4. Acceptance criteria

| Id    | Criterion                                                                                                                                                      | Requirements       |
| :---- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------- |
| AC-1  | A sign-in for an unknown login name runs the same number of password verifications as one for a known login name with a wrong password.                        | R-TIME-1, R-TIME-2 |
| AC-2  | A login name with `@` matches by email only, ignoring case and spaces. A login name without `@` matches by username only.                                      | R-NAME-1, R-NAME-2 |
| AC-3  | An email held by two accounts cannot be used to sign in. The username of each still can.                                                                       | R-NAME-3           |
| AC-4  | An email set through the profile route is stored trimmed and lower-cased. Setting an email that another account holds gives `409 AUTH_EMAIL_TAKEN`.            | R-MAIL-1, R-MAIL-2 |
| AC-5  | On a database with duplicate emails the start continues, the log names the usernames, and the unique index is created at the first start after they are fixed. | R-MAIL-3           |
| AC-6  | Several accounts without an email are allowed.                                                                                                                 | R-MAIL-4           |
| AC-7  | The sixth failed check in a row for one account is refused with `429 AUTH_TOO_MANY_ATTEMPTS` and `retryAfterSeconds`, with no password work.                   | R-FAIL-1           |
| AC-8  | The delay follows 1, 2, 4, 8, 16, 30 seconds. A refused attempt neither counts nor extends it. A correct password during the delay is refused.                 | R-FAIL-2, R-FAIL-3 |
| AC-9  | A successful sign-in, or 15 minutes without a failure, resets the counter.                                                                                     | R-FAIL-4           |
| AC-10 | An unknown login name is delayed in the same way as a known one. The table never exceeds 10 000 entries; unknown names are dropped first.                      | R-FAIL-5           |
| AC-11 | The sixth change-password call within a minute by one user answers `429 AUTH_RATE_LIMIT_EXCEEDED`, across both paths.                                          | R-PWD-1, R-PWD-2   |
| AC-12 | The sign-in form shows the seconds to wait for a delayed attempt. A red toast appears.                                                                         | R-WEB-1, R-WEB-3   |
| AC-13 | No new text mentions a weakness of an earlier version. Docs describe behaviour only.                                                                           | all                |

## 5. Out of scope

- A permanent lockout, an unlock command and sign-in alerts.
- Storing the counters in the database.
- Creating further accounts (operators page).
- Two-factor sign-in.

## 6. Documentation to update

[Backend](../architecture/backend.md) (sign-in flow, error codes, rate limits), [Persistence](../architecture/persistence.md) (email index), [Tech debt](../tech-debt.md) (usernames), [README](../README.md) (index entry).
