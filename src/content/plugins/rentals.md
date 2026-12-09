---
title: "Rentals"
summary: "Items the shop hires out by the period: ladders, drills and scaffolding taken away for a few days, or PCs and consoles used in the shop by the hour. See at a glance what is free, who has what and when it comes back, and charge for the time on the normal till."
description: "Items the shop hires out by the period: ladders, drills and scaffolding taken away for a few days, or PCs and consoles used in the shop by the hour."
---

Items the shop hires out by the period: ladders, drills and scaffolding taken away for a few days, or PCs and
consoles used in the shop by the hour. See at a glance what is free, who has what and when it comes back, and charge
for the time on the normal till.

![Rentals](../../assets/shots/plugins/rentals.jpg)

- **Rental items** (Rentals → Rental items): one row per unit — Ladder #1, Ladder #2, PS5 — 1 — so the board shows which one is
  out. Each has a **rate per period** (15 or 30 minutes, an hour, a day, a week, or any number of minutes), a
  **minimum** (charged at least this many periods), **grace minutes** (late by this much isn't another period) and how
  it's **used**:
  - **Taken away**: it leaves the shop, so it needs the **customer**, a **due back** time and, if you like, a
    **deposit** (a suggested amount per item).
  - **In the shop**: a timer — no name needed, a note such as "Table 3" is enough.
  Got several of the same — ten PS5s? Type **PS5** and **How many 10**: they're added as PS5 #1 to #10. **Add more
  like this** on one of them adds more, numbered on from the last.
  An item that was hired is never deleted: **Retire** it and its history stays. Changing a rate only changes later
  hires; one already out keeps the rate it started on.
- **At the till**, **🛠 Rentals** opens the **board**: every item as a tile — **Free**, **Out** (who, for how long,
  the charge so far and when it's due) or **Overdue** in red. Tap one or several free tiles and **Start**: a group
  taking three PCs starts them in one go.
- **The deposit** is taken on the customer's credit form and kept as **their advance**, the same as a repair deposit.
  When the item comes back, **Put on the bill** puts the charge on the cart — "Ladder #1 · 3 days", worked out on the
  server — plus any **extra charge** you add (damage, cleaning), and fills in **On account** with the deposit, never
  more than the bill. **Pay** as usual. What the bill didn't use stays the customer's advance: **Give back** hands it
  over.
- **How the time is charged**: whole periods, plus one more once it's later than the grace. A PC at Rs 200 an hour with
  10 minutes' grace: 40 minutes → Rs 200, 1 h 8 min → Rs 200, 1 h 15 min → Rs 400.
- **Started by mistake?** **Cancel the hire**: it closes with no charge; a deposit stays the customer's advance.
- Returning a rental line through **Returns** refunds the money only; the item stays back.
- **Text** (with [SMS](/guides/sms/) set up): **Rental due back** goes to the customer once, when a taken-away hire is
  past its due time and still out — On / Off in SMS Setup.
- **What each item really earns**: open an item (Rentals → Rental items) and its **Money** section shows what you
  **bought it for**, everything **spent** on it since (repairs, parts, fuel…), what it has **earned**, and **Paid back
  64%** until it has earned its cost, then **Paid for itself + Rs …**. **Add the expense** there records the money
  as a normal expense (paid from the drawer, a locker or by cheque, in Expenses as "Rental — repair" and so on) and
  ties it to that item. The **Income** tab shows each item's income, costs and profit for the period.
- **Rentals → History** lists every hire (find by H-number, item, customer or phone); **Income** shows each item's
  hires, time out, how busy it was and what it brought in (also on Reports as **Rentals — income**).

The admin page is under **Sales & customers → Rentals**.