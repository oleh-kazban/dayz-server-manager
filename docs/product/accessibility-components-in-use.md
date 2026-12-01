# Accessibility fixes in components in use

Status: Implemented.

Scope: package R5 of the [fix roadmap](../engineering/fix-roadmap.md). Eight findings from the tech debt register: `TD-LIB-001`, `TD-UI-047`, `049`, `052`, `053`, `055`, `059`, `071`. Only components the app uses today are changed. Kit strings (`TD-UI-072`) go to R13, the kit `Button` and shared popup shell go to R8.

## 1. Decisions

| Id  | Decision                                                                                                                                                                                                                     |
| :-- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | The `serverDZ.cfg` parser becomes iterative (an explicit stack instead of recursion). There is no nesting limit.                                                                                                             |
| D2  | `Table` selection stays as it is, minus the invalid `aria-selected`. No checkbox column and no keyboard access for clickable rows are added, because no screen uses them. They are added when a consumer needs them.         |
| D3  | The dismiss button of a notification is always visible.                                                                                                                                                                      |
| D4  | R5 fixes only accessibility and overflow. Strings as props go to R13. The kit `Button` and the shared popup shell go to R8.                                                                                                  |
| D5  | Horizontal scrolling inside a table and a scrollable tab list are accepted on phones (earlier product decisions `TD-UI-054`, `TD-UI-055`). Pagination keeps keyboard focus while loading with `aria-disabled` (`TD-UI-071`). |

## 2. Requirements

### Parser depth (TD-LIB-001)

- R-PARSE-1: `parseServerConfig` and `analyzeServerConfig` do not throw for any text within the 64 KiB config limit, including a text of about 6,500 nested `class a {` blocks.
- R-PARSE-2: For all inputs that parse today, the result (entries, ranges, diagnostics and their order) is unchanged.
- R-PARSE-3: The editor and the server `validate` and `save` calls return diagnostics for such a text. No request ends as a 500 and the editor does not reach the error boundary.

### Notification panel (TD-UI-047)

- R-NOTE-1: The panel is never wider than the viewport. At 360 px it fits with an 8 px margin on both sides (it uses the `maxWidth` from `usePopup`).
- R-NOTE-2: The dismiss button of each item is visible without hover or focus, and has an accessible name.
- R-NOTE-3: The panel keeps its current content, focus handling and keyboard behavior.

### Table (TD-UI-049)

- R-TABLE-1: The scroll region can be focused with the keyboard (`tabindex="0"`), so a table wider than its container can be scrolled without a mouse.
- R-TABLE-2: When a consumer passes `aria-label`, only the scroll region carries it. The `<table>` does not repeat it.
- R-TABLE-3: A sortable column header contains a `<button>` that sorts on Enter and Space. `aria-sort` stays on the `<th>`. A consumer's own `onKeyDown` does not remove the sort behavior.
- R-TABLE-4: Rows do not set `aria-selected`. Selected rows keep their visual style.

### Column menu (TD-UI-052)

- R-COLS-1: When the menu opens, focus moves to its search field once the panel is visible. Escape closes the menu and returns focus to the trigger.
- R-COLS-2: The search field has an accessible name.

### Bulk actions bar (TD-UI-053)

- R-BULK-1: At any width from 320 px up, the bar wraps its actions and none of them overlap or leave the bar.
- R-BULK-2: The selected count is in a polite live region, so a screen reader announces a change.

### Tabs (TD-UI-055)

- R-TABS-1: A tab list wider than its container scrolls horizontally, with no visible scrollbar and no page overflow at 320 px.
- R-TABS-2: The active tab scrolls into view when it changes (by click, by keyboard or by the `value` prop).
- R-TABS-3: Keyboard behavior (arrows, Home, End) is unchanged.

### Read-only editor and diff (TD-UI-059)

- R-EDIT-1: The read-only code editor can be reached with Tab, and the keyboard can scroll and select its text. The focus ring is visible.
- R-EDIT-2: Each pane of the diff view can be reached with Tab and scrolled with the keyboard, with a visible focus ring.
- R-EDIT-3: In edit mode Tab behavior is unchanged.

### Pagination (TD-UI-071)

- R-PAGE-1: At 320 px the pagination footer wraps and the page does not overflow. The consumer needs no workaround class.
- R-PAGE-2: While the consumer marks the control as loading, page buttons keep keyboard focus. They use `aria-disabled` and ignore activation instead of being `disabled`.
- R-PAGE-3: A change of page is announced in a polite status ("Page 3 of 10").
- R-PAGE-4: `getPaginationItems` has its own unit tests.

## 3. Out of scope

- Strings as props and translations (R13), the kit `Button` and the shared popup shell (R8), a checkbox column and clickable-row access in `Table`, `Tabs` fixes other than scrolling (`TD-UI-056` to `058`), the search panel and theme of the editor (`TD-UI-060`).

## 4. Open points

- None at this time.
