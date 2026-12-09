---
title: "SMS"
summary: "Text your customers from the shop: overdue reminders that go by themselves, Remind now from a customer's page or the dues list, and a message to anyone typed by hand. Send them free from an Android phone with a SIM in it, or through a paid SMS service. Replies come back to the Suite, and a customer can text STOP to stop getting updates (news and offers)."
description: "Text your customers from the shop: overdue reminders that go by themselves, Remind now from a customer's page or the dues list, and a message to anyone typed…"
---

Text your customers from the shop: overdue reminders that go by themselves, **Remind now**
from a customer's page or the dues list, and a message to anyone typed by hand. Send them
free from an Android phone with a SIM in it, or through a paid SMS service. Replies come back
to the Suite, and a customer can text **STOP** to stop getting updates (news and offers).

SMS is free in every plan. The SMS charges and the phone are the shop's.

![The SMS page](../../assets/shots/sms/log.jpg)

## Setting it up with a phone

Any Android phone with a SIM can send for the shop. It stays in the shop, on the
same Wi-Fi as the main PC, plugged in.

1. On the phone, install **SMS Gate** (`app-release.apk` from its releases page; the Suite is
   tested with version 1.79.4).
2. Let it send SMS. On Android 13 or later: **App info → ⋮ → Allow restricted settings** first,
   then allow SMS.
3. In SMS Gate turn **Local server** on. Note the address it shows (like `192.168.1.23:8080`),
   the username and the password.
4. Give the phone a **fixed address** in the router, so it doesn't change next week.
5. Set the phone's battery for SMS Gate to **Unrestricted**. So it still answers with the screen locked, also
   allow it to run in the background and auto-launch, lock it in the recent apps (OnePlus, Xiaomi, Oppo and Vivo
   close it otherwise) and keep Wi-Fi on while the phone sleeps. On OnePlus: Settings → Battery →
   Battery optimization → ⋮ → Advanced optimization → turn off **Sleep standby optimization** (it cuts the
   network while the phone sleeps) and **Deep optimization**; re-check after a phone update. "Not reachable" until you unlock the phone means
   one of these is off; messages wait meanwhile, none is lost.
6. In Google Messages turn **RCS chats off**. A reply sent as an RCS chat never reaches SMS Gate.
7. In SMS Gate's settings: messages **FIFO** (oldest first), a **delay of 5–15 seconds**
   between messages, and a **limit of 300 a day**. The phone paces itself; the Suite never
   needs to.
8. In the Suite: **SMS → Setup**, Send with **Android phone**, type the address, username and
   password, pick the **SIM** (or the phone's default) and **Save**.
9. Type your own number under **Send test** and press it. The status line shows the phone
   online, its SIM, battery and charging.

![Setup](../../assets/shots/sms/setup.jpg)

The first time sending is switched on, the Suite tells you how many customers are overdue and
asks: **Send them a reminder now**, or **Start from today** (nobody gets one today; each gets
their next after the gap).

## A paid SMS service

**SMS → Setup → Send with: SMS service**. Pick Notify.lk, Text.lk or Other and fill in the
address, the method and your key. `{to}` and `{message}` can go anywhere in the address, the
headers or the body. A paid service can't read replies: add a number to the stop list by hand
when a customer asks.

## What gets sent, and when

- **Overdue reminders** go by themselves. A customer gets the first on the day the dues list
  calls them overdue, then one every **7 days** (the shop's gap; a customer can have their
  own) while they stay overdue. Any payment, however small, starts the gap again. Once they're
  no longer overdue, they get nothing. The text says what they owe **that day**.
- **Remind now** on a customer's page or on each row of **Customer dues** sends the reminder
  at once, to anyone who owes, overdue or not. It counts as their last reminder. After one
  went today the button reads **Reminded today**.
- **Payment received**: when a customer pays toward what they owe (Collect on their page, the
  till's Credit tab), they get a thank-you with the amount and what they still owe.
- **Cheques**: a customer's cheque sends **Cheque received** when it's taken (at the till or for
  a debt — then instead of Payment received), **Cheque cleared** when you mark it cleared and
  **Cheque bounced** (with what they owe again) when you mark it bounced. A cheque marked
  cancelled sends nothing.
- **Debt moved**: when you move part of a customer's debt to someone else, both get a text —
  **Debt moved** to the one who owed it and **Debt taken over** to the one who took it. Undo it
  and any of the two not sent yet is cancelled; whoever already got one gets **Debt move undone**.
- **Plugins' texts**: a plugin compiled in adds its own kinds to Setup — Repairs sends
  **Repair received**, **Repair ready to collect** and **Couldn't repair** ([Repairs](/plugins/repairs/));
  Pharmacy sends **Refill due**, Customer requests **Request came in** and Rentals **Rental due back** on their own,
  On / Off ([Pharmacy](/plugins/pharmacy/), [Customer requests](/plugins/requests/), [Rentals](/plugins/rentals/)).
- **Deals this week**: once a week, on the morning of the shop's **deals day** (Friday at first; SMS → Setup →
  When and how), everyone who said **yes to updates** gets one text listing the deals that started since the last
  one — from Combos and Clearance: "This week at Kamal Stores: Rice + Dhal Rs 1,950.00 (save Rs 200.00, until
  15 Dec), Milo 400g Rs 850.00 (save Rs 150.00) and 3 more." No new deals, no text that week. It ends with the
  updates footer, so they can reply STOP. Turn it Off in the kinds list.
- These ask first at the start: whoever took the payment or marked the cheque sees
  **Send / Don't send**. Set any of them to **Send** (no question) or **Off** in Setup.
- **Send** (SMS → Send): a message to a customer or any number, written by hand. `{name}`
  and the other words in braces are filled in for you.
- **Quiet hours** (20:00–08:00 at first): reminders and updates wait for morning. Anything a
  person sends goes at once.
- **One a day**: a customer gets at most one automatic message a day.
- A message that couldn't go within **24 hours** is dropped (Expired), so stale text never goes.
- Every message is sent once, even if the power goes while it is being handed to the phone.
- Messages and replies are kept for **one year**, then deleted by themselves. The stop list and each
  customer's switches stay.

Each kind of message has its own text under **Setup → Messages**: chips put in the words in
braces, the preview shows it filled in, and it counts the SMS parts (Sinhala and Tamil use
more). **Reset text** puts the default text back.

## The customer's say

On each customer's page, under **SMS**:

![A customer's SMS switches](../../assets/shots/sms/customer.jpg)

- **Bills and reminders** is on for everyone with a mobile number. Turn it off when a customer
  asks for no texts: they get no reminders and no messages typed by hand.
- **Updates** (news and offers from the shop) is off until the customer says yes. Turning it on records when and who.
- **Remind every … days** is their own gap; empty means the shop's.

A reply of **STOP** (any case, with or without a full stop) puts the number on the **stop
list**: no more updates. Reminders still go: they stop only with the customer's switch. Staff
can **Allow again**, or add a number by hand.

## Replies and the log

- **Replies** shows what customers texted back, by number, like a chat, with what the shop
  sent. Only customers and numbers the shop texted are kept; the phone's other SMS (bank codes,
  the network's messages, family) are never stored or shown. Write back in the box under the
  chat (Enter sends; Shift+Enter is a new line). **Clear chat** empties a chat; the Log keeps
  every message and reminders go on as before.
- **Send SMS** on a customer's page (in their SMS card) opens Send with their number filled in.
- **Log** has every message: when, to whom, its text and how it went: Waiting, Sent,
  Delivered, Failed (with the phone's reason), Not sent (with why: the customer turned
  messages off, not a mobile number, already one today …), Cancelled or Expired. **Send
  again** on a failed one.
- The dashboard warns when the phone hasn't been reachable for an hour, or a message failed today.

## Ask before sending

Messages a plugin sends when someone does something (a repair marked ready, say) can be set to
**Send**, **Ask** or **Off** under Setup. With Ask, the screen that caused it shows the message
first: **Send** or **Don't send**. One left unanswered for 15 minutes isn't sent.

## Slips by SMS

Any slip can go to the customer as a text instead of paper (or as well): the **bill**, a **refund**, a **credit
payment receipt**, a **cash receipt** and a **warranty swap**. Each is its own message in **Setup → Messages**, Off
at first: turn on the ones the shop wants and pick a **style** (Short, Detailed, …), then change the text as you
like, like any other message.

While one is on, the **Print the receipt?** prompt has **SMS** (key **S**) beside Print, and the till's sale-done
screen has **SMS bill**. The customer's mobile is filled in; type any other number instead. **Send** (Enter) sends
it straight away. A customer who turned texts off gets none.
