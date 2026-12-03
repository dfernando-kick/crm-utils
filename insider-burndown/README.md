# Project Brief: CRM Quota Burn-Down Calculator (Single-Page App)

Single-file, zero-dependency HTML/CSS/JS SPA (`index.html`, no build step, state saved to `localStorage`). It tracks Insider One quota burn-down and projected overage cost from **December 2026 through the contract reset (default 15 March 2027)**. It has two tabs: **MTUs (monthly)** and **Emails (weekly)**. The KPI widgets sit above the tabs and are always visible.

> **For future chats:** this file describes the *current* behaviour of `index.html` (v2, driven by `INFO/UPDATESV1.md`). Section 6 lists decisions made with the user, so they aren't re-litigated. Per `CLAUDE.md`: ask before assuming quota semantics, and flag discrepancies rather than silently resolving them.

## 1. Configuration (top of the `<script>`)
`const DEFAULTS` (editable in the UI via Settings):
- `MTU_STARTING_POOL`: `104509528`. Annual MTU allowance remaining at the start of `MTU_POOL_START_MONTH`.
- `EMAIL_TOTAL_CAP`: `840000000`.
- `EMAILS_USED`: `0`.
- `CONTRACT_RESET_DATE`: `'2027-03-15'` (inclusive last day).
- `MTU_MONTHLY_GOAL`: `40000000`. A guideline only. Keep it on its own line (see gotchas).
- `MTU_OVERAGE_RATE_USD`: `0.0014`. `EMAIL_OVERAGE_RATE_USD`: `0.0039`. `USD_TO_AUD_RATE`: `1.54`.
- `MTU_PLAN_MODE`: `'goal'` | `'fit'`. `CURRENCY`: `'AUD'` | `'USD'`.

Code constants (not saved state, not in the UI):
- `PLAN_START_DATE = '2026-11-29'`. Week 1 of the email plan is **fixed**. Edit it to roll the plan forward.
- `MTU_POOL_START_MONTH = '2026-12'`. The first MTU month.

State is stored under `localStorage` key **`crm_quota_burndown_v5`**. On first load, `loadState` migrates from `crm_quota_burndown_v4`. It keeps MTU actuals, MTU plan overrides, emails used, pool/cap/goal/rates/FX and MTU mode. It drops monthly email overrides, the as-of date, the email split mode and the old reset date, so the new default reset date applies.

### Publishing shared state (GitHub Pages)
`localStorage` is per-browser, so shared data lives in **`state.json`** next to `index.html` (`{ version, publishedAt, state }`). The active tab and display currency are per-browser preferences: they are never published or overwritten.
- **To publish:** click **Export state.json** and commit the downloaded file to `insider-burndown/state.json`, then push. Until the push is live the pill reads "Exported · waiting for commit".
- **On load** the page fetches `state.json` (cache-busted). If the file is newer than what this browser last synced or exported, *and* the browser has no unpublished edits, it is adopted automatically. If the browser has edits, the page shows "Newer published version" and a **Load Published** button instead of overwriting them. Browsers that already had data from before this feature count as having edits, so nothing is lost.
- Sync bookkeeping is stored under `crm_quota_burndown_v5_sync` (`publishedAt` of the synced or exported version, plus a snapshot used to detect local edits).
- **Import** loads any `state.json` into this browser. If `state.json` is missing (404) or can't be fetched (offline, or opened via `file://`), the page works locally as before.
- "Newer" compares the `publishedAt` timestamps, which come from the clock of whoever exported. Keep one publisher, or make sure clocks are correct.

## 2. Header KPI widgets (always visible)
1. **Remaining MTUs.** Pool minus the sum of monthly actuals. The bar **fills** as the pool is used ("x% used") and turns rose at 100%. Footer: projected pool at reset, and this month's Actual / Plan.
2. **Remaining Emails.** Cap minus emails used. The bar fills ("x% used"). Footer: projected remaining at reset, and this week's planned emails.
3. **Est. Overage Cost.** MTU overage (from the MTU tab) plus email overage (from the Email tab). An **AUD/USD toggle** sets the display currency for *every* cost in the app; the other currency is shown underneath.
4. **Time Remaining.** Sun–Sat weeks not yet finished, days until reset, and open MTU months.

## 3. MTU tab (monthly grain)
- Rows run from Dec 2026 to the reset month. Month status follows the **real clock** (`new Date()`):
  - ended months are *Completed* and use their actual;
  - the current month uses `max(plan, actual so far)`;
  - later months use the plan.
- Actual MTU inputs are shown for completed months and the current month.
- **Plan modes:**
  - **Goal:** unlocked months = `max(goal, actual)`.
  - **Fit Remaining Quota:** the remaining pool is split equally across open months, honouring locks; actuals act as floors.
- Per-month plan overrides lock that month (× to unlock).
- Pool running balance = `MTU_STARTING_POOL − Σ month totals`. **Overage is charged only when the annual pool runs out.** A month above the goal just gets an "Above 40M guideline" badge.
- A chart shows the pool remaining at the end of each month, with an Overage Zone.

## 4. Email tab (weekly grain, spreadsheet-like)
- Weeks are Sun–Sat, from `PLAN_START_DATE` to the reset date. With defaults that is 16 weeks: W1 Nov 29 – Dec 5 … W15 Mar 7 – 13, plus **W16 Mar 14 – 15, a 2-day stub**.
- Each week's value is **stored** (`state.emailWeeks[sundayISO] = { value, locked }`).
  - Editing a week sets and locks it (amber). **No other week moves.**
  - × unlocks a week. Its value stays until the next Balance.
- **Balance** re-splits `max(0, cap − emailsUsed − Σ locked)` evenly across unlocked **full** weeks. Unlocked stub weeks get 0.
- Changing the starting balance, the cap or the reset date never auto-rebalances. A banner shows planned vs remaining and flags "Not balanced".
- On the very first load, the plan is seeded by one Balance. Weeks added later (if the reset date moves) start at 0.
- Going over the cap is allowed. Email overage = `max(0, emailsUsed + Σ weeks − cap) × rate`.
- **Projected Emails per Month:** each week counts toward the month its **Sunday** falls in. With defaults:

  | Month | Weeks |
  |---|---|
  | Nov 2026 | 1 |
  | Dec 2026 | 4 |
  | Jan 2027 | 5 |
  | Feb 2027 | 4 |
  | Mar 2027 | 2 (incl. stub) |

- A chart shows remaining under the cap at the end of each week, with an Overage Zone.

## 5. Cost
`MTU_overage × MTU rate + Email_overage × Email rate`, in USD. It is converted with `USD_TO_AUD_RATE` when AUD is the display currency.

## 6. Decision Log / Gotchas
- **MTU non-additivity:** MTUs are distinct users per calendar month, so they are modelled monthly only. The old weekly month-to-date MTU ramp was removed in v2.
- **Overage is annual-only** for MTUs. The 40M/month figure is a soft guideline.
- **v2 decisions (Dec 2026):**
  - Week 1 is fixed at Nov 29 (not today-relative).
  - The short final week is excluded from Balance.
  - Weeks go to the month of their Sunday in the monthly projection.
  - Week values stay put; only the Balance button re-balances.
  - The as-of date and the "MTUs Used" summary field were removed.
  - The default reset date is 15/03/2027.
- **Caveat:** because Week 1 is fixed, past weeks stay in the email plan. If the "Email Remaining at Dec 1" starting balance already reflects sends from weeks that are still planned, those sends are counted twice. Roll `PLAN_START_DATE` forward when that matters.
- Keep `MTU_MONTHLY_GOAL` on its own line in `DEFAULTS`. It was once merged into a comment, which made the goal 0.
- Table rows are built once per row set and updated in place, so typing doesn't lose focus. They are rebuilt only when the reset date changes the set of months or weeks.
- v2 also fixed a CSS token typo (`--Ovpage` → `--bg-page`) that had left the page background unset.

## 7. Verification done
- A Node script ran the page's own JS and checked:
  - default seed = 15 × 56M + 0 for the stub, landing exactly on 840M;
  - a locked week stays put and the plan shows overage;
  - Balance shrinks the unlocked weeks;
  - locked weeks above the cap produce the right overage;
  - MTU defaults give 55,490,472 overage = US$77,686.66 / A$119,637.46;
  - Fit mode ends at exactly 0;
  - v4 → v5 migration works.
- A jsdom smoke test (inputs, Balance, tabs, currency toggle, persistence) ran with no script errors.
- Not yet checked visually in a real browser.

## 8. Unimplemented Ideas (not requested)
Roll `PLAN_START_DATE` forward automatically; K/M suffix input parsing; CSV export; accessibility pass; a weekly emails-actuals log.
