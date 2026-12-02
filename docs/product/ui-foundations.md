# UI foundations

Status: Approved.

Scope: package R8 of the [fix roadmap](../engineering/fix-roadmap.md), which is packages 2, 3 and 4 of the [UI kit fix plan](../engineering/ui-kit-fix-plan.md). Findings from the tech debt register: `TD-UI-003` to `TD-UI-015`, `TD-UI-018` to `TD-UI-022`, `TD-UI-028`, `TD-UI-029`, `TD-UI-034`, `TD-UI-035`, `TD-UI-037`, `TD-UI-038`, `TD-UI-041` (heading name), `TD-UI-051`, `TD-UI-070`, and the provider part of `TD-UI-072`. Control-specific fixes stay in R12, overlays in R10, translations in R13.

## 1. Decisions

| Id  | Decision                                                                                                                                        |
| :-- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Three branches, in order, each merged before the next starts: `cr/ui-tokens` (part A), `cr/ui-button` (part B), `cr/ui-shared-blocks` (part C). |
| D2  | Token names and values below are the proposals from the register. They are fixed when this document is approved.                                |
| D3  | The design system has no hardcoded values. Every color, size, radius, shadow, z-index and font size comes from a token (product owner rule).    |
| D4  | Visible behavior of the app does not change except where a requirement says so (focus ring, small text sizes, reduced motion, `info` color).    |

## 2. Requirements

### Part A: tokens and global rules

- R-TOK-1: `themes.css` defines `--text-caption` (11 px) and `--text-micro` (10 px), each with a line height. The literals `text-[11px]`, `text-[10px]`, `text-[9px]` and `text-[13px]` in kit sources are replaced. The 9 px use maps to `--text-micro`, the 13 px use to `text-xs`. The two large literals (`text-[27px]`, `text-[32px]`) get named tokens as well.
- R-TOK-2: One form-label style (12 px, medium, main color) and one form-hint style (`--text-caption`, secondary color; errors in the danger color) exist as tokens. Every field uses them.
- R-TOK-3: One focus ring token: 2 px ring, 2 px offset, brand color. Every focusable kit component uses it. No `ring-1` focus style remains.
- R-TOK-4: New tokens: scrim, toggle knob, on-image text and on-image surface, a z-index scale (popup, toast, modal), popup surface shadow and radius (the `--shadow-dropdown` token is used), and tokens for the other recurring literals found by the inventory in R-TOK-6.
- R-TOK-5: `HeroBanner`, `Confirmation`, `KeywordConfirmation`, `Toggle` and the app sidebar scrim use the new tokens instead of `rgba(...)`, `black` and `white`. `HeroBanner` stays dark in every theme, and the design system documents it as the exception.
- R-TOK-6: A written inventory lists every arbitrary Tailwind value (`[...]` that is not `var(--...)`) left in `libs/ui`. Each is replaced by a token or listed with a reason. The lint rule that rejects new ones belongs to R14.
- R-TOK-7: One global `prefers-reduced-motion` rule in the kit styles stops or shortens animations and transitions. `Skeleton` is the model. The loader variants follow R-LOAD-2.
- R-TOK-8: Segmented `Tabs` are 36 px high.
- R-TOK-9: The [design system](../design/design-system.md) lists the new tokens and the rules above.

### Part B: Button

- R-BTN-1: `Button` has a typed icon-only form: an icon, a required `aria-label` and no children. `isIconOnly` is removed. A call without `aria-label` does not compile. The 11 call sites are migrated.
- R-BTN-2: `ButtonIcon` accepts components only. The `cloneElement` branch is removed.
- R-BTN-3: Roles are written in the component docs: `ghost` is a padded, low-emphasis action for toolbars and dialog footers, and the icon-only form. `text` is an inline action that does not change line height. A `text` button gets the standard focus ring and a hit area of at least 24 px that does not change the line height. A navigation is a link, not a button.
- R-BTN-4: A button without a left icon keeps its width when loading starts. A fixed slot for the spinner is reserved, or the width is kept. `rightIcon` also keeps its place while loading.
- R-BTN-5: `Button` tests check behavior: click, Enter and Space, loading and disabled states, the `aria-disabled` path used by `SaveButton`, accessible names. Class-name assertions are removed.
- R-BTN-6: Stories match the API (the controls are wired) and the two application showcases move out of the Button stories.
- R-BTN-7: Cleanups: duplicate `font-medium` in `text`, the always-rendered `aria-busy="false"`, and the repeated `className` in `TableColumnVisibility`.
- R-BTN-8: The `PasswordInput` toggle and every other raw `<button>` in the kit that is an icon action (the `Select` clear button, the `Tag` remove button, the notice close button and similar) use the icon-only `Button` at a target of at least 24 px. `Toggle` tracks and `Checkbox` boxes get a 24 px minimum target.

### Part C: shared building blocks

- R-BLK-1: One `useMergedRef` hook in `libs/ui/src/hooks`, with its own tests, replaces the 10 copies and the `Checkbox` variant.
- R-BLK-2: One `FormField` shell renders label, hint and error for every form control, and one control-surface helper provides border, ring and disabled state. `Input`, `Select`, `Autosuggest`, `DatePicker`, `TagInput`, `TagSelect`, `Checkbox`, `Toggle` and `FileUploader` use them. Control-specific fixes (R12) are not part of this item.
- R-BLK-3: `customClassName` is removed everywhere. `containerClassName` is the one name for the outer wrapper, and `Loader`, `Tag` and `StatusTag` get `className`.
- R-BLK-4: One `PopupSurface` and one `OptionRow` serve `Select`, `Autosuggest`, `DatePicker`, `TagInput`, `TagSelect` and the menus. They use one shadow, one radius, one motion and one z-index token.
- R-BLK-5: One tone map (`tone.utils.ts`) serves `Tag`, `StatusTag`, `Notice` and the toast. `StatusTag` is built on `Tag`. `Tag` `variant="neutral"` is removed. `info` uses the info token everywhere, including `Notice` and the toast.
- R-BLK-6: `danger` is the only name. `error` is removed from `Notice` and from the toast type, and the call sites are migrated. `Notice`, `Card` and `EmptyState` share one heading prop, `titleAs`, with a default.
- R-BLK-7: One `Loader` (or `Spinner` primitive) serves `Button`, `Autosuggest`, `FaqModal`, `RootFallback` and `SteamDiagnosticsModal`. It takes its color from `currentColor` by default, its sizes from tokens, and keeps the `dots` and `pulse` variants.
- R-BLK-8: `TableEmpty` and the `NotificationMenu` empty state render `EmptyState` with a compact variant.
- R-BLK-9: Fixed `data-testid` values leave the production DOM (`kpi-sparkline`, `kpi-skeleton`, `empty-state-icon`, `hero-banner-bg`, `hero-banner-scrim` and similar). A `data-testid` passed in by the caller still works. Tests query by role, label and text.
- R-BLK-10: A message provider gives the kit its strings, with English defaults, so a missing provider changes nothing. It carries the infrastructure only. The kit strings move into the default map; translations and plural rules are R13.

### Every part

- R-ALL-1: Each changed component keeps or gets a story for each behavior, and its tests pass.
- R-ALL-2: The register marks each finding resolved with a one-line note, and the fix roadmap shows the part as implemented.
- R-ALL-3: A live pass in the browser checks the changed components in both themes, with the keyboard, and with reduced motion emulated.

## 3. Out of scope

- Control-specific findings (R12), overlays and the modal (R10), translations (R13), the lint rules (R14).
- The `ProgressBar`, `Skeleton`, `HeroBanner` and `KpiCard` specific findings (R12), apart from their tokens.

## 4. Open points

- None at this time. Decided: three branches (D1); the loader keeps a slow spin under reduced motion (R-TOK-7); the `Toggle` `success` color is removed in part B.
