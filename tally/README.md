# Tally

Money in one place: accounts, credit cards, budgets, bills, net worth and a
portfolio, in any currency. A home-screen web app, separate from Pockets.

**Open it:** https://masoodshaheer49.github.io/Buget-App/tally/
In Safari tap Share → Add to Home Screen. It gets its own icon and keeps its
own data, apart from Pockets.

## What it does

| Tab | What you see |
| --- | --- |
| **Home** | Net worth and how it moved this month (with a line of the last 60 days), a "Type it: lunch 12.50" box, what's left to spend and safe per day, bills left, your cards, a calendar of daily spending, and the latest entries. |
| **Spending** | Any month: total, the same point last month, a ring of categories, a calendar (tap a day for just that day) and every entry grouped by day. |
| **Budgets** | A monthly limit per category. Left to spend, safe each day, on pace or too fast (the tick on the bar is where you'd be at an even pace), and how each category is doing. |
| **Bills** | Bills and subscriptions by due date: paid, due today, overdue, in N days. What's left to pay this month, % paid, and versus last month. Pay records the payment; Undo takes it back. Monthly, weekly, yearly or every N days (28 for a phone plan), and a set number of payments for instalments. You can look ahead to next month. |
| **Wallet** | What you own and owe. Bank accounts, cash, savings, cards, property and loans, each in its own currency. Cards show what's left of the limit, the statement balance, the due date, points and the annual fee, and **Pay it off** fills in a transfer from your bank. Portfolio: stocks, funds and crypto with value, total gain and the change since you last updated prices. |

### Quick entry

Type a sentence: `lunch 12.50`, `12.50 lunch`, `Tesco 23.40`, `+42.50 tips`,
`got 300 salary`. A `+`, or the words salary, wage, tips, got or received,
mean money in. The category is guessed from the words, and from what you
picked the last time you typed the same thing.

### Currencies

Choose a main currency in Settings; every account and holding keeps its own.
Exchange rates update once a day from the European Central Bank when you're
online. The ECB doesn't publish every currency (PKR, AED and SAR, for
example), so type those rates in Settings → Exchange rates.

### Card payments from a Shortcut

The same iPhone automation as Pockets works here. Each line looks like
`Tally | 2026-12-06 13:02 | €5.65 | Tesco` (lines starting `Pockets |` work
too). Settings → Card payments → **Paste card payments** adds the new ones,
cleans up the shop name, files it by category and skips anything already in.
A link also works: `…/tally/#pay=Tesco&amount=5.65`, or `#add=lunch 12.50`.

### Your data

Everything stays in this browser on this phone, under its own key
(`tally.v1`). No account, no bank login, no server. Back up and restore from
Settings, or export a CSV. Example data lets you try everything first.

## Files

- `index.html`: the whole app (markup, styles, logic)
- `sw.js`: offline cache, its own (`tally-…`), scoped to `/tally/`
- `manifest.json`, `icons/`: home-screen name and icon
