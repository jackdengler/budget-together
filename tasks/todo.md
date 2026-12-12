# Plan: refunds reduce spending instead of counting as income

Applies to **web** (`docs/index.html`) and **mobile** (`docs/mobile.html`).

## The rule

A credit (negative amount) is either **income** or a **refund**, decided by its category:

| Credit's category | Treated as | Example |
|---|---|---|
| Income | Income | Paycheck, Venmo |
| Other (no keyword matched) | Income (same as today) | "Interest earned" |
| Any spending category | **Refund**: subtracts from that category's spending | AMC refund → Entertainment |
| Ignored (Transfer/Investments/Insurance) | Nothing (same as today) | |
| Gambling | Gambling net result (same as today) | |

Keeping "Other" credits as income means credits nobody has categorized keep counting as
income, so past months don't quietly change. To turn a credit into a refund, put it in a
spending category during review.

Implement it as **one helper per file** (`isIncomeCredit(t)` / `isRefund(t)`) and use it
everywhere, instead of repeating `amount < 0` checks.

## Current state (why this needs fixing)

- Web headline spending counts only `amount > 0`; any credit counts as income
  (`index.html:1512`, `:1526`). A refund is therefore counted as income, **and** the
  category bars (`:1659`) and averages (`:1735`) also subtract it, so it's counted twice.
- Mobile counts only Income-category credits as income (`mobile.html:1169`), so refunds,
  and credits categorized Other, disappear from mobile completely.

## Tasks

### Web: `docs/index.html`
- [x] Add `isRefund(t)` / `isIncomeCredit(t)` helpers next to `moTxns`
- [x] Overview totals (`renderOverview`, ~1512/1526): spending = charges + refunds (netted);
      income = income credits only. Solo and shared per-person totals net automatically
- [x] Spending history (`renderSpendingHistory`, ~1472): include refunds in `exp`
- [x] Month summary bar (~2186/2187): same split of income vs. spending
- [x] Category bars (~1659) and averages (~1735): no logic change, but exclude
      income credits explicitly (today they're filtered only by accident)
- [x] Shared refunds: include in `calcSplit` (~2441) and the settle-batch functions
      (~3049, ~3062, ~3076) so a refunded shared charge lowers what's owed and gets
      marked settled with its batch
- [x] Settled history list (~2554): include refunds

### Mobile: `docs/mobile.html`
- [x] Add the same helpers
- [x] Totals (~1168/1169): `exp` includes refunds; `inc` = Income + Other credits
- [x] Category/budget totals (~1300, ~1370): include refunds
- [ ] ~~Shared split display on rows (~1705)~~ skipped: `fc0` drops the sign, so a refund's
      split would read like a cost. Row display left unchanged on both pages

### Verification
- [x] Load both pages in Playwright with a mocked `budget.json` holding the Nov 2026 CSV
      rows (GitHub API mocked with `page.route`), before and after the change
- [x] Expected after: Entertainment and total spending each **$70.07 lower**
      (AMC refunds $40.00 + $20.49 + $9.58); income = **$190.34** (interest only),
      down from $260.41 on web
- [x] 11/14 AMC $40 charge + $40 refund nets to $0 in Entertainment
- [x] Web and mobile show the same totals for the same month
- [x] Shared refund case: a $100 shared charge + $20 shared refund at 50/50 → $40 owed,
      not $50; check a fixed-dollar-split category doesn't misbehave
- [x] Refund in a month with no matching charge: a person's spending floors at $0 and the
      leftover refund counts as their income (same as a net gambling win). Combined = sum
      of both people. Applied to overview cards (desktop + phone layout), spending
      history, month bar, and mobile `compute()`

## Decisions (user approved recommendations)
1. "Other" credits stay income.
2. Shared refunds reduce what the other person owes.

## Review
Harness: Playwright loads both pages against a mocked GitHub API (Nov CSV via the app's
own parser + Oct shared case + Dec refund-only case), before vs. after. No GitHub writes,
no page errors.

| Check | Before | After |
|---|---|---|
| Nov income (web) | $260.41 | **$190.34** |
| Nov income (mobile) | $0 | **$190.34** |
| Nov spending (web + mobile) | $11,743.50 | **$11,673.43** (−$70.07) |
| Oct shared $100 − $20 refund, 50/50 owed | $50 | **$40** |
| Fixed-dollar ($30 p1) $100 − $20 | n/a | p1 $30 / p2 $50 ✓ |
| Fixed-dollar refund-only month | n/a | 50/50 ✓ |
| "Other" category bar, Nov | $2,848 (interest wrongly subtracted) | $3,039 |

Extra fixes found during verification:
- Top Merchants listed refunds as merchants; now only merchants with net spending > 0.
- `getCatSplitAmts` dollar mode gave p1 the whole credit on a negative month total; now
  falls back to 50/50 (matches `settleFracByMoCat`).

Refund overflow (follow-up, user approved): a person whose refunds exceed everything they
spent in the range shows $0 spending and the leftover as income; Combined is the sum of
both people so the cards always add up.

| Check | Result |
|---|---|
| Dec: p1 $30 charge, $50 refund | p1 spend $0, income $20; web, phone layout, mobile, month bar agree |
| Sep: p1 $50 refund only, p2 $100 charge | p1 $0 / +$50 income; p2 $100; Combined $100 / +$50; History $100 |
| Oct–Dec before vs. after overflow change | identical (only the overflow case moves) |
