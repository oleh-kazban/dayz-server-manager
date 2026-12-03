# Data freshness and error messages

Status: Approved by the product owner (all decisions as recommended).

Scope: five items from the tech debt register: `TD-WEB-005`, `TD-WEB-008`, `TD-WEB-009`, `TD-WEB-014` and `TD-LIB-002`. They share one goal: the operator always sees fresh data, and when something fails the app says what failed in plain words.

## 1. Decisions (each has a recommendation; the owner confirms)

| Id  | Decision                                                                                                                                                                                |
| :-- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Every request has a default time limit of 30 seconds. A caller can set a longer limit for a slow operation. The architecture spec lists the endpoints that need one.                    |
| D2  | A lost connection gives one red toast per outage (not one per failed request). When the connection works again, one green toast says so.                                                |
| D3  | Other failed loads give one red toast per distinct message, at most once per minute.                                                                                                    |
| D4  | The header shows a small connection indicator while the realtime connection is not open. It appears only after 2 seconds, so the first page load does not flash it.                     |
| D5  | A query that handles its own failure (for example a known "not found" that the page shows in its own words) can opt out of the toast with a flag on the query. The default is to toast. |

## 2. Requirements

### Time limit and unexpected responses (TD-LIB-002)

- R-HTTP-1: A request that gets no answer within the time limit (D1) fails with an `ApiError` that says the server did not answer in time. A request cancelled by its own caller is not turned into a timeout error.
- R-HTTP-2: A request that cannot reach the server at all (the browser reports a network failure) fails with an `ApiError` that says the server cannot be reached.
- R-HTTP-3: A successful response whose body is empty (and not a 204) or is not JSON fails with an `ApiError` that says the server sent an unexpected response. It is not a plain `SyntaxError`.
- R-HTTP-4: Request headers given as a `Headers` object or a list of pairs are merged like a plain object. They are not ignored.

### Readable connection messages (TD-WEB-008)

- R-NET-1: These failures show the same readable text, "Cannot reach the Aegis server. Check that it is running, then try again.", with the title "Connection problem": a network failure (R-HTTP-2), a timeout of a read (R-HTTP-1) and a 502, 503 or 504 answer without an Aegis error code (a proxy in front of a stopped server).
- R-NET-5: A timeout of a state-changing request (POST, PUT, PATCH or DELETE) shows its own text, because the server may still finish the work: title "No answer in time", "The server did not answer in time. The action may still be running. Check before trying again." (added after the security review; it replaces the shared text for this case only).
- R-NET-2: The raw text "HTTP request failed with status N" is never shown to the operator.
- R-NET-3: While the realtime connection is not open for more than 2 seconds, the header shows an indicator: "Reconnecting…" while the app retries and "Connection lost" when it has stopped. It is hidden while the connection is open and during the first connect. It is readable by screen readers and works on a phone.
- R-NET-4: When the connection is open again after an outage, one green toast says "Connection restored" (D2).

### Failed loads give a toast (TD-WEB-014)

- R-LOAD-1: A query that fails (after its retry) shows a red toast with the readable message (R-NET-1 or the server's own message) (D3).
- R-LOAD-2: During a connection outage the operator sees one toast, not one per failing query or per polling cycle (D2). The toast comes back only after a request has worked in between.
- R-LOAD-3: Background polling never toasts on every cycle. The rule in R-LOAD-2 and D3 applies.
- R-LOAD-4: A 401 answer is not toasted (the refresh and sign-out flow handles it). A query cancelled by the app is not toasted.
- R-LOAD-5: A query can opt out (D5). The queries that opt out are listed in the architecture spec with the reason.
- R-LOAD-6: Each toast is also added to the notification list, like other error toasts.

### Specific server text in toasts (TD-WEB-009)

- R-MSG-1: For the error codes whose catalog text is general (`STORAGE_PATH_INVALID`, `STORAGE_PATH_NOT_WRITABLE`, `INVALID_STEAMCMD_PATH`, `INSUFFICIENT_STORAGE_SPACE`), the toast description is the server's own message when there is one. The catalog text is the fallback.
- R-MSG-2: The inline field text then carries that specific message (for example "Path must be an absolute filesystem path.").

### Fresh data after a server save (TD-WEB-005)

- R-FRESH-1: After a server is saved successfully, the `serverDZ.cfg` card and its revision list reload. A path, port or name error shown before the save disappears when the data is now valid, without a page reload.
- R-FRESH-2: The reload happens through one shared "server changed" step, so a later change to the save flow cannot forget it.

## 3. Acceptance criteria

- AC-1: Stop the API, then open a page or press a save button: one red "Connection problem" toast with the readable text appears, not one per request. The header shows "Reconnecting…" or "Connection lost" after 2 seconds.
- AC-2: Start the API again: the header indicator disappears, one green "Connection restored" toast appears, and pages load data again.
- AC-3: A request that the server accepts but never answers fails after the time limit and shows the same "Cannot reach the Aegis server" text as a lost connection (tested with a fake slow server, with a short limit in the test).
- AC-4: A proxy page (HTML or empty body) as a successful answer gives the "unexpected response" error.
- AC-5: Save the Steam settings with a relative path: the inline text shows the specific message and no error toast is raised.
- AC-6: Save a corrected install path for a server whose config card showed "Installation directory does not exist": the card reloads and the error is gone without a reload.
- AC-7: Unit tests cover the client (timeout, network failure, unexpected body, headers), the message resolver, the global query error handler (dedupe, opt-out, 401), the header indicator and the save reload. Live check with Playwright for AC-1 to AC-6.

## 4. Out of scope

Retry and backoff changes for the realtime connection, an offline mode, per-field messages beyond `TD-WEB-009`, other languages, and the "server unavailable" page (the error page component can show it later, but no page is built here).
