# Overlays and modals

Status: Approved.

Scope: package R10 of the [fix roadmap](../engineering/fix-roadmap.md), which is package 6 of the [UI kit fix plan](../engineering/ui-kit-fix-plan.md). Findings from the tech debt register: `TD-UI-042` to `TD-UI-046`, `TD-UI-048`, `TD-WEB-006`, and the remaining part of `TD-UI-047`. Control-specific fixes stay in R12, view structure in R11, translations in R13.

## 1. Current state

- The kit has no `Modal`. `Confirmation` and `KeywordConfirmation` use the native `<dialog>`. Nine app modals use a `div role="dialog"` and the app hook `useModalDialog`, which re-implements Escape, the Tab trap, the scroll lock and a workaround for stacked native dialogs.
- A native modal paints over everything outside the top layer. A toast raised while a `Confirmation` is open sits under its backdrop, and every `usePopup` popup rendered inside a native modal is covered. This breaks the feedback contract.
- Every toast lasts 4 seconds, errors included. When a confirm button is clicked the native dialog closes first, so `isLoading` is never visible.
- `usePopup` returns refs and leaves ARIA, keys and open state to nine components. The two floating menus share about 90 lines.

## 2. Decisions

| Id  | Decision                                                                                                                                                                                                                                                                                                                                   |
| :-- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Three branches, in order, each merged before the next starts: `cr/ui-modal` (part A), `cr/ui-top-layer` (part B), `cr/ui-menus` (part C).                                                                                                                                                                                                  |
| D2  | The native `<dialog>` is the only modal mechanism (product owner decision, `TD-UI-042`).                                                                                                                                                                                                                                                   |
| D3  | The dialog stays open with a spinner while its action runs, then closes. On failure it stays open and the red toast shows (product owner decision, `TD-UI-043`).                                                                                                                                                                           |
| D4  | An error toast stays until the user dismisses it (product owner decision, `TD-UI-045`).                                                                                                                                                                                                                                                    |
| D5  | A tooltip does nothing on touch devices. It is a hint for hover and keyboard focus (product owner decision, `TD-UI-044`).                                                                                                                                                                                                                  |
| D6  | `Select` is for form fields. `FloatingMenu` is for toolbar and filter choices (product owner decision, `TD-UI-046`).                                                                                                                                                                                                                       |
| D7  | Toasts and popups render inside the topmost open modal when there is one, and in the page body otherwise. A native modal makes everything outside it inert, even elements in the top layer (`popover`), so only content inside the modal stays clickable. A popup opened in a modal stays above its content, and a toast stays above both. |
| D8  | The modal keeps the current call-site shape: the caller mounts it while it is shown and passes `onClose`. No `open` prop.                                                                                                                                                                                                                  |
| D9  | `SteamGuardChallengeModal` is mounted once in the signed-in shell (`SteamGuardProvider`). A persistent banner under the header opens it from any page; it opens by itself only while the Steam settings page is mounted (`TD-WEB-019`). Closing it aborts the sign-in.                                                                     |

## 3. Requirements

### Part A: Modal and confirmations

- R-MOD-1: The kit has one `Modal` on the native `<dialog>` opened with `showModal()`. Props: `title`, `description` (optional), `icon` (optional), `size` (`sm`, `md`, `lg`), `onClose`, `isBusy`, `footer` (optional) and children. It renders the header with the title and a close button (the icon-only `Button`), a scrollable body and an optional footer.
- R-MOD-2: Escape and a click on the backdrop call `onClose` unless `isBusy` is true. While `isBusy` is true the close button is disabled and Escape does nothing.
- R-MOD-3: The page behind a modal does not scroll. This comes from one global style rule, not from code in each modal.
- R-MOD-4: Initial focus goes to the first form control in the body, or to the first focusable element that is not the close button, or to the dialog itself when there is none. An optional `initialFocusRef` overrides this. This closes `TD-WEB-006`. Focus returns to the element that opened the modal when it closes.
- R-MOD-5: The modal is labelled by its title and described by its description (`aria-labelledby`, `aria-describedby`). The dialog panel has the radius, border, shadow and backdrop tokens of the design system and no literal color.
- R-MOD-6: A native dialog opened over another one (for example "Discard unsaved changes?" over an edit modal) works without special code: the top dialog owns Escape and focus, and the one below does not react. The `hasStackedDialog` workaround is removed.
- R-MOD-7: The nine app modals (`StopServerDialog`, `AddModModal`, `EditModModal`, `ExportPresetModal`, `ImportModsModal`, `CreateServerModal`, `SteamDiagnosticsModal`, `SteamGuardChallengeModal`, `FaqModal`) use `Modal`. Their discard guards, busy states and behavior stay as they are. `useModalDialog` and its tests are deleted.
- R-MOD-8: `Confirmation` and `KeywordConfirmation` are built on one shared shell on top of `Modal` (header, icon, close, cancel, confirm, countdown). The corner close button and `Cancel` stay, both disabled while loading.
- R-MOD-9: Confirm does not close the dialog. `isLoading` shows the spinner on the confirm button and blocks Escape, backdrop click, close and cancel. The caller closes the dialog (unmounts it) when the action succeeds. On failure the caller leaves it open and the error toast shows. The eleven call sites are migrated and each is checked in the running app.
- R-MOD-10: The `KeywordConfirmation` input has a visible label, and the instruction text is linked to it with `aria-describedby`.
- R-MOD-11: Stories show each state, including a confirm that stays open with the spinner and then closes.

### Part B: overlay host, toasts, tooltip and `usePopup`

- R-TOP-1: One shared overlay host gives `PopupSurface` and the toaster their parent: the topmost open `Modal` while one is open, the page body otherwise. A toast raised while a modal is open is visible and its close button works. A popup opened inside a modal is visible above it and its options can be used.
- R-TOP-2: A toast stays above an open modal and above its popups, including a modal that opens after the toast (the toaster moves into the new modal and back to the body when the last modal closes). With stacked modals the host is the topmost one. The stacking is checked in the running app with a hit test.
- R-TOP-3: The `z-popup`, `z-toast` and `z-modal` tokens stay: they order popups and toasts inside the host. The register notes this.
- R-TOP-4: Toast durations are per type: `success` and `info` 4 seconds, `warning` 6 seconds, `danger` until dismissed. A caller can still pass `duration`. The close button of a toast is at least 24 px (already done in R8).
- R-TOP-5: The toast title is not a heading element. Its live region is announced once.
- R-TOP-6: `Tooltip` opens on hover and keyboard focus only, and ignores touch. The two delays come from tokens, the two fixed test ids are gone (done in R8), and the trigger wrapper is removed when the child can take the handlers directly. It renders in the overlay host (R-TOP-1).
- R-TOP-7: `usePopup` owns the open state and returns props for the trigger (ref, `aria-expanded`, `aria-controls`, `aria-haspopup`; key handling stays in each component) and for the popup (ref, id, position styles). `aria-controls` is only set while the popup exists. Escape closes the popup through the same state the component reads, so the `TagInput` mismatch of `TD-UI-031` cannot happen. The nine components that use the hook (`Select`, `Autosuggest`, `DatePicker`, `TagInput`, `TagSelect`, `FloatingMenu`, `DotsFloatingMenu`, `NotificationMenu`, `TableColumnVisibility`) drop their copies of the surrounding code.
- R-TOP-8: Popup positioning keeps the current behavior (flip, viewport padding, max height and width) and works inside a modal.

### Part C: menus

- R-MNU-1: One `useMenuKeyboard` hook serves `FloatingMenu` and `DotsFloatingMenu` (open, arrow keys, Home, End, Escape, focus on the first option, typeahead is not added).
- R-MNU-2: Both menus support disabled options and key their options by a stable id, not by label.
- R-MNU-3: The menu triggers use `Button` with the standard focus ring. `aria-controls` follows R-TOP-7.
- R-MNU-4: The component docs and stories state the split of D6, with one example each.
- R-MNU-5: `NotificationMenu` keeps its behavior and uses the shared popup props. The duplicated row layout of `TD-UI-047` is merged into one row component.

### Every part

- R-ALL-1: Each changed component keeps or gets a story for each behavior, and its tests pass. Tests query by role, label and text.
- R-ALL-2: The register marks each finding resolved with a one-line note, and the fix roadmap shows the part as implemented. The design system documents the modal, the overlay host rule and the toast durations.
- R-ALL-3: A live pass in the browser checks every modal and every confirmation in the app, both themes, with the keyboard, with a toast raised over an open modal, and with reduced motion emulated.

## 4. Out of scope

- Control-specific fixes (R12), the split of the large views (R11), translations (R13), the lint rules (R14).
- A `Drawer`, a general `Popover` component, and tooltips for touch (D5).
- Changing what each modal contains or when a toast is shown.

## 5. Open points

- None at this time. Decided: three branches (D1); toast durations of R-TOP-4 and the initial focus of R-MOD-4 as written.
