# UI kit: known limits after R12 parts A to C

Status: Draft. A working list of limits and unchecked points found while implementing R12. Each item is a candidate for a register entry, a backlog item or a decision. Part D (editor and log viewer) is not covered yet.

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
