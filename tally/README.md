# Tally

Money in one place: accounts, credit cards, budgets, bills, net worth and a
portfolio, in any currency. A home-screen web app, separate from Pockets.

**Open it:** https://masoodshaheer49.github.io/Buget-App/tally/
In Safari tap Share → Add to Home Screen **first**, then open Tally from that
icon and set it up there: on iPhone a Home Screen app keeps its own data,
apart from Safari (and apart from Pockets).

## Getting started

The first time you open it, Tally asks for your main currency and the
accounts you have (bank, second bank, cash, savings, a credit card) with
what's in each. Tick the ones you want and type the amounts; you can add
more later in Wallet.

### Bring in your money from Pockets

1. In Pockets: Settings → **Back up** (saves a file).
2. In Tally: Settings → **Bring in from Pockets** → choose that file.

You see what comes across before anything changes: your spending money as a
bank account, each savings goal as a savings account, the tip jar as cash,
every income and spending entry with a category, and your bills. Your weekly
limit and the card-payment address come too. Doing it again later replaces
what came from Pockets last time instead of adding it twice, and keeps the
categories you picked in Tally and anything you deleted there. Pockets itself
is not touched.

## What it does

| Tab | What you see |
| --- | --- |
| **Home** | Net worth and how it moved this month (with a line of the last 60 days), a "Type it: lunch 12.50" box that shows what it understood as you type, what's left this week (or this month), bills left, your cards, a calendar of daily spending, and the latest entries. |
| **Spending** | Any month: total, the same point last month, a ring of categories, six months of money in and out, a calendar (tap a day for just that day) and every entry grouped by day. Tap a category for its own page: month by month, its budget, its trend and its entries. A search box finds any entry in any month by name, category, account or amount. Moves between your own accounts are tucked away under one link. When a good slice sits in Other, **Sort them** lists those names with a row of categories under each: one tap files every entry with that name, and later ones follow. |
| **Budgets** | A **weekly limit** (like €165 a week): spent, left, days to go and safe per day, starting Monday or Sunday, with bills left out or given a weekly share (Phone €20 every 28 days counts €5 a week). Savings accounts and the tip jar don't count. Then a monthly limit per category: left, safe each day, on pace or too fast. |
| **Bills** | Bills and subscriptions by due date: paid, due today, overdue, in N days. What's left to pay this month, % paid, and versus last month. Pay records the payment; Undo takes it back. Money you expect in (salary every two weeks) goes in its own section with **Got it**. Monthly, weekly, yearly or every N days (28 for a phone plan), and a set number of payments for instalments. You can look ahead to next month. |
| **Wallet** | Net worth over 1 month, 3, 6, a year or all time; slide a finger along the line to see any day. What you own and owe. Bank accounts, cash, savings, cards, property and loans, each in its own currency. Cards show what's left of the limit, the statement balance, the due date, points and the annual fee, and **Pay it off** fills in a transfer from your bank, with one tap for the statement balance or all of it. Hide an account you no longer use; it still counts in net worth. Portfolio: stocks, funds and crypto with value, total gain and the change since you last updated prices. |

### Quick entry

Type a sentence: `lunch 12.50`, `12.50 lunch`, `Tesco 23.40`, `+42.50 tips`,
`got 300 salary`, `coffee 3.20 cash yesterday`. A `+`, or the words salary,
wage, tips, got or received, mean money in. An account's name (or "cash",
"card") picks the account, and "yesterday" sets the date. The category is guessed from the words, and from what you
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

If Pockets already collects your card payments from a private ntfy.sh
address, Settings → Card payments → **Collect automatically** reads the same
address (it comes across with the Pockets backup). Tally checks it whenever
you open the app, and anything Pockets already brought in isn't added twice.

### Your data

Everything stays in this browser on this phone, under its own key
(`tally.v1`). No account, no bank login, no server. Back up and restore from
Settings, or export a CSV. Example data lets you try everything first.

## Files

- `index.html`: the whole app (markup, styles, logic)
- `sw.js`: offline cache, its own (`tally-…`), scoped to `/tally/`
- `manifest.json`, `icons/`: home-screen name and icon
