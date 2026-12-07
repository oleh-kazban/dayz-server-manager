# App shell fixes

Status: Implemented. The error page design was chosen by the product owner on the running pages.

Scope: five small fixes in the web app shell, from the tech debt register: `TD-WEB-001`, `002`, `003`, `007`, `011`. The not-found fix grew into one shared look for every full-page error (see "Error pages").

## 1. Decisions

| Id  | Decision                                                                                                                                                                                                                                                                          |
| :-- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | The header search box is removed. Global search is not designed yet. It comes back as its own feature.                                                                                                                                                                            |
| D2  | The browser tab title is built from the route label, the active server name (when there is one) and the product name, separated by " · ".                                                                                                                                         |
| D3  | The dashboard keeps its two cards. The session user id is removed and the uptime is shown as a readable duration. A full redesign waits for the server overview (`DSM-00184`).                                                                                                    |
| D4  | Every full-page error uses one shared layout, the "error page". It uses the app's own type scale (heading as on other pages, small body text), is left aligned, fills the free space of the content area and centers its content vertically. It has no card and no list of links. |
| D5  | The unexpected-error page does not show the raw error text by default. It is available behind a "Technical details" control. The text holds the error name and message, the route and the time. It never holds a stack trace or request data.                                     |
| D6  | The Aegis mark is a faint background on every page of the app shell, not only on error pages.                                                                                                                                                                                     |

## 2. Requirements

### Unknown URL (TD-WEB-001)

- R-404-1: A signed-in user who opens a URL that matches no route sees the error page inside the normal shell (header and menu): label "ERROR 404", heading "Page not found", the sentence "The page you are looking for does not exist or has been moved.", a small monospace "Path" chip under the sentence with the unknown address (truncated, the full address in its tooltip), a primary "Back to dashboard" button, a secondary "Go back" button that is shown only when there is an earlier Aegis page to return to, and the hint "If you entered the address manually, check it and try again." The header breadcrumb ends at the active server for an unknown address, or at "Servers" when there is no server.
- R-404-2: A signed-out user who opens such a URL is sent to the sign-in page.
- R-404-3: The not-found page has one `h1` and its tab title is "Page not found · Aegis". Neither the tab title nor the address changes after the server list loads.

### Error pages

- R-ERR-1: One shared component renders the error page layout (D4). The not-found page and the unexpected-error page both use it.
- R-ERR-2: The unexpected-error page (a crash in a route or in the app) replaces the former "Application Error" card. Label "ERROR" in the danger color, heading "Something went wrong", the sentence "The console hit an unexpected problem. Try again, or reload the console.", a primary "Try again" button, a secondary "Reload console" button and the hint "If the problem continues, contact your administrator." When a retry is not possible there is no "Try again", "Reload console" is the primary button and the sentence reads "The console hit an unexpected problem. Reload the console to continue."
- R-ERR-3: The raw error text is not part of the page. A "Technical details" control (closed by default) shows it, with a "Copy" button that confirms on the button itself (the toast area can be gone after an app crash).
- R-ERR-4: Each error page has one `h1` that takes focus when the page opens. Buttons are 36 px high with a mouse and at least 44 px on touch devices. Colors come from semantic CSS variables. The page works in light and dark theme.
- R-ERR-5: A crash in one route keeps the app shell (header, menu, footer). A crash outside the shell takes the whole window.
- R-ERR-6: Other error states (lost connection, server unavailable) are not built here. They belong to `TD-WEB-008` and will reuse the component.
- R-ERR-7: The page works on every device class, desktop to phone, with no horizontal scroll. Buttons are full width on a phone.
- R-ERR-8: The page is neither empty nor heavy: the faint background mark (R-MARK-1) is its brand element, and it has no illustration, no looping animation and no extra network request or font.

### Background mark (D6)

- R-MARK-1: A faint Aegis mark (about 6% opacity) sits fixed at the bottom right of the app shell, behind all content. It is whole (not cropped), static, ignores the pointer, is hidden from assistive technology and is hidden on short landscape screens. It also shows on the full-window error page.

### Tab title (TD-WEB-002)

- R-TITLE-1: Every page sets the tab title on navigation. Format: `<Page> · <Server name> · Aegis`. Pages that are not tied to a server, or that open with no server selected, use `<Page> · Aegis`.
- R-TITLE-2: The page label is the one already used in the breadcrumb (`ROUTE_BREADCRUMBS`). The sign-in page uses "Sign in · Aegis"; the setup page keeps its own title; the crash page uses "Something went wrong · Aegis".
- R-TITLE-3: The title changes when the active server changes, and returns to the previous value when the user leaves the page.

### Heading without a registered server (TD-WEB-003)

- R-H1-1: A page that shows the "No DayZ Servers Registered" state still has exactly one `h1`, the page name (for example "Mods"). The empty state itself is a section below it.
- R-H1-2: Pages that already have an `h1` keep it and do not get a second one.

### Header search box (TD-WEB-007)

- R-SEARCH-1: The header shows no search box and no `⌘ K` hint. The other header controls stay where they are.

### Dashboard internals (TD-WEB-011)

- R-DASH-1: The dashboard does not show the session user id.
- R-DASH-2: Server uptime is shown as a readable duration (for example "2h 14m", "45s") instead of raw seconds.
- R-DASH-3: Role, backend status and the active console line stay as they are.

## 3. Acceptance criteria

- AC-1: Open `/no-such-page` signed in, with and without a registered server: the shell and the "Page not found" page appear, the address and the tab title stay as typed and set, the console has no `notFoundComponent` warning, "Back to dashboard" goes to the dashboard.
- AC-2: Open `/no-such-page` signed out: the browser lands on the sign-in page.
- AC-3: Each of the 21 routes has its own tab title in the agreed format; with a server selected the server name is in it.
- AC-4: `/settings/server`, `/mods` and `/maintenance` with no server each have one `h1`.
- AC-5: The header has no search box at any width.
- AC-6: The dashboard has no user id and shows the uptime as a duration.
- AC-7: A thrown error in a route shows the unexpected-error page inside the shell with "Try again" and "Reload console", no raw error text until "Technical details" is opened, in light and dark theme and at phone width.
- AC-8: The background mark is whole and visible on a wide screen, on the not-found page and behind other pages.
- AC-9: Unit tests cover the title builder, the error page component, the not-found page, the unexpected-error page, the background mark, the empty-state heading and the duration format. Live check with Playwright for AC-1 to AC-8.

## 4. Out of scope

Global search, the server overview (`DSM-00184`), a notification redesign, the other dashboard content, and lost-connection or server-unavailable screens (`TD-WEB-008`).

## 5. Known limits

- The full-window variant of the crash page (a crash outside the shell) is covered by unit tests only. It could not be triggered in the live check.
- If the server list loads after a route crash, the page title can change from "Something went wrong · Aegis" to the page title. The crash page itself is not affected.
- The "Copied" label on the copy button does not reset to "Copy".
- The header breadcrumb touches the notification bell on a 390 px wide screen. It was like that before this change and is not part of it.
