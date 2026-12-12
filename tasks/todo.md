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
- [ ] Add `isRefund(t)` / `isIncomeCredit(t)` helpers next to `moTxns`
- [ ] Overview totals (`renderOverview`, ~1512/1526): spending = charges + refunds (netted);
      income = income credits only. Solo and shared per-person totals net automatically
- [ ] Spending history (`renderSpendingHistory`, ~1472): include refunds in `exp`
- [ ] Month summary bar (~2186/2187): same split of income vs. spending
- [ ] Category bars (~1659) and averages (~1735): no logic change, but exclude
      income credits explicitly (today they're filtered only by accident)
- [ ] Shared refunds: include in `calcSplit` (~2441) and the settle-batch functions
      (~3049, ~3062, ~3076) so a refunded shared charge lowers what's owed and gets
      marked settled with its batch
- [ ] Settled history list (~2554): include refunds

### Mobile: `docs/mobile.html`
- [ ] Add the same helpers
- [ ] Totals (~1168/1169): `exp` includes refunds; `inc` = Income + Other credits
- [ ] Category/budget totals (~1300, ~1370): include refunds
- [ ] Shared split display on rows (~1705): show split for shared refunds too

### Verification
- [ ] Load both pages in Playwright with a mocked `budget.json` holding the Nov 2026 CSV
      rows (GitHub API mocked with `page.route`), before and after the change
- [ ] Expected after: Entertainment and total spending each **$70.07 lower**
      (AMC refunds $40.00 + $20.49 + $9.58); income = **$190.34** (interest only),
      down from $260.41 on web
- [ ] 11/14 AMC $40 charge + $40 refund nets to $0 in Entertainment
- [ ] Web and mobile show the same totals for the same month
- [ ] Shared refund case: a $100 shared charge + $20 shared refund at 50/50 → $40 owed,
      not $50; check a fixed-dollar-split category doesn't misbehave
- [ ] Refund in a month with no matching charge: total nets correctly; category bar
      hidden when that category's net is negative (existing behavior at :1660)

## Open questions
1. Should "Other" credits stay income (recommended, no historical shift), or should
   only the Income category count as income?
2. Should shared refunds reduce what the other person owes? (recommended: yes)

## Review
_(filled in after implementation)_
