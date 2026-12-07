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
more later in Accounts.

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

Tally is dark by default (Settings → Look switches to light or to match the
phone). Three round buttons float at the bottom: **search**, **+** to add an
entry, and the **grid**, which opens a menu of every screen with its number
on it. The month sits in a capsule at the top: the arrows step a month, the
name opens a list of every month.

| Screen | What you see |
| --- | --- |
| **Overview** | A white tile with what's left this week (or this month, or what you've spent), net worth and how it moved this month, a "Type it: lunch 12.50" box that shows what it understood as you type, this month's spending piling up against last month's, your top categories as blocks, bills left with the next one due, your cards, and the latest entries. |
| **Spending** | Any month as a ring of categories, the total in the middle and the biggest slices named around it (tap a name for that category). The button at the top swaps the ring for three months of days as squares, brighter where more went out; tap a day for just that day. Under it: today, the daily average and the change against the same days last month, six months of money in and out, a search box that finds any entry in any month, and every entry grouped by day. Moves between your own accounts are tucked away under one link. When a good slice sits in Other, **Sort them** files those names with one tap each. |
| **Budget** | A **weekly limit** (like €165 a week): what's left, a bar with a mark for where you should be by today, days to go, the limit, what you spent, the bills' share and what's safe per day. Weeks start Monday or Sunday; bills are left out or given a weekly share (Phone €20 every 28 days counts €5 a week). Savings and the tip jar don't count. Then a monthly limit per category, each with a ring round its icon that fills as you spend. |
| **Bills** | What's left to pay this month, % paid, total, paid and the change against last month, then every bill as a coloured card, stacked like a wallet: overdue, due today, tomorrow or in N days, and paid ones at the bottom. Tap a card for its details, **Pay** (or **Mark as unpaid**) and Edit; each bill can have its own colour. Money you expect in (salary every two weeks) has its own stack with **Got it**. Monthly, weekly, yearly or every N days (28 for a phone plan), and a set number of payments for instalments. You can look ahead to next month. |
| **Accounts** | Net worth over 1 month, 3, 6, a year or all time; slide a finger along the line to see any day. What you own and owe. Bank accounts, cash, savings, property and loans as coloured cards (pick a colour in Edit), credit cards side by side. A card shows the remaining limit and how much is used, the statement balance with Paid or To pay, the due date, points and the annual fee, and **Pay it off** fills in a transfer from your bank. Bank, cash and the rest get a drawn icon; savings get one from their name (Tuition 🎓, Emergency fund 🛟, Traveling ✈️). Pick another or type any emoji in Edit. Hide an account you no longer use; it still counts in net worth. |
| **Portfolio** | Stocks, funds and crypto: value, total gain, the change since you last updated prices, and a bar of how it's spread. Each kind is a card; tap it for its holdings. |

### Salary and savings

Like the cuts in Pockets, a savings account can take its share of each
salary the moment it lands: open it → Edit → **From each salary**, then an
amount from every pay (Tuition €100), an amount each month, or a percentage.
A percentage never takes the pay below your weekly limit, and fixed amounts
come out before percentages. "Stop once it holds" ends it at a target.
Record the pay as money in with the Salary category (+, or type
`got 280 salary`) and the moves happen by themselves; the message says
where it went. Change the pay and they follow; delete it and they go too.
Bringing Pockets in carries these settings across.

**Salary this week** on Overview and Budget shows what landed, each amount
that went to savings, and what you kept. Tap it for the last eight weeks.
If your salary comes a week late, say so there and each week's pay is
labelled with the week it's for.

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
