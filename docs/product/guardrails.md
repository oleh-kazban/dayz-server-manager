# Guardrails

Status: Approved.

Scope: package R14 of the [fix roadmap](../engineering/fix-roadmap.md), which is package 10 of the [UI kit fix plan](../engineering/ui-kit-fix-plan.md). Findings from the tech debt register: the lint rule of `TD-UI-018`, the `customClassName` rule of `TD-UI-013`, the test id rule of `TD-UI-038`, and `TD-11`. The non-null rule is already enforced (`@typescript-eslint/no-non-null-assertion` is an error outside tests, fixtures and stories), so it needs no work.

## 1. Decisions

| Id  | Decision                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| :-- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | The arbitrary value rule covers `libs/ui` and `apps/web`. Existing values that have a token are replaced with it (for example `text-[11px]` becomes `text-caption`). A value with no token form stays, with a one-line `eslint-disable` comment that gives the reason. No file is exempt as a whole.                                                                                                                                                                                                           |
| D2  | Type-aware linting is not turned on in R14. A trial found no floating promises, but type information also wakes 380 findings of the `sonarjs` type-aware rules and doubles the lint time. Both go to a new tech debt entry, `TD-16`, for a later package.                                                                                                                                                                                                                                                      |
| D3  | One branch, `cr/guardrails`. No visible change: replacing a value with its token keeps the same size. Where the nearest token differs from the old value (for example `text-[13px]`), the value stays with a disable comment unless the product owner picks the token on the running app. The text tokens also set a line height (`text-caption` 16 px, `text-micro` 14 px), so text that inherited a taller line moves by up to 1 px; the product owner accepted this after the live comparison (2026-12-08). |

## 2. Requirements

- R-GRD-1 (`TD-UI-018`): `pnpm lint` fails on a Tailwind class with an arbitrary value (`[...]`) in `libs/ui` or `apps/web` production code, unless the value is a CSS variable (`[var(--...)]`). Variant selectors such as `has-[...]`, `data-[...]`, `aria-[...]`, `group-[...]` and `peer-[...]` are not values and stay allowed. Tests and stories are not checked.
- R-GRD-2: every arbitrary value left in production code has an `eslint-disable-next-line` comment with the reason. The design system inventory lists the kit's exceptions, as today.
- R-GRD-3 (`TD-UI-013`): `pnpm lint` fails on a `customClassName` prop in `libs/ui` and `apps/web`.
- R-GRD-4 (`TD-UI-038`): `pnpm lint` fails on a fixed `data-testid` string in `libs/ui` production code. A `data-testid` that the caller passes in stays allowed.
- R-GRD-5 (token check): a unit test fails when `libs/ui` or `apps/web` production code uses a `var(--name)` that no theme stylesheet defines.
- R-GRD-6 (`TD-11`): a unit test fails when the API client calls a method and path that the server does not register, and when the web listens for a live event type that the contracts do not define.
- R-GRD-7: the [conventions](../engineering/conventions.md) list the new rules, and the tech debt register marks `TD-UI-018`, `TD-UI-013` (rule part), `TD-UI-038` (rule part) and `TD-11` as resolved, and adds `TD-16`.

## 3. Out of scope

- Type-aware linting, `no-floating-promises` and the sleeping `sonarjs` findings (D2, `TD-16`).
- New tokens for the remaining values: each one stays with its reason until a design change needs it.
