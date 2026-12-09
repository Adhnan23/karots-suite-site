---
title: "Repairs"
summary: "Repair jobs from drop-off to pickup: the device and fault, parts and labour, deposits, a ticket label, warranty comebacks and the profit on each job."
description: "Repair jobs from drop-off to pickup: the device and fault, parts and labour, deposits, a ticket label, warranty comebacks and the profit on each job."
---

Repair jobs from drop-off to pickup: the device and fault, parts and labour, deposits, a ticket
label, warranty comebacks and the profit on each job.

![Repairs](../../assets/shots/plugins/repairs.jpg)

- A **job**: device, fault, parts and labour, promised date and warranty. Print a ticket label and a slip for the customer.
- **Deposits** are the customer's advance. **Pickup** goes through the normal till and Pay, so a repair's money is in the same reports as everything else.
- The outside repairer is paid as an **expense** tagged to the repair (cash or cheque), so **Profit** per job is right. If that cheque bounces, the job shows the repairer as not paid again.
- Jobs move through **Received → In progress → Ready → Collected** (or Cancelled). Overdue jobs stand out. A collected or
  cancelled job is closed: its details, parts and labour can't change any more. Returning a pickup's items through
  Returns refunds them but leaves the job collected, with its warranty.
- **Texts** (with [SMS](/guides/sms/) set up): **Repair received** when a job is taken in, **Repair ready to collect**
  when it's marked Ready (with what's left to pay), and **Couldn't repair** when it's cancelled (with the advance to
  give back). Taking an **Advance** on the new-job form opens the deposit straight away, and the Received text then
  carries it — one text, not a separate Payment received. A quick fix opens no job and sends nothing. Each asks
  **Send / Don't send** at first (press Don't send for a small job); set it to Send or Off in SMS Setup.
- **Warranty**: a job that comes back under its warranty is tracked, and its re-repair is free.
- The **report** shows each collected job's own bill lines, so two jobs picked up on one bill (or a part sold loose
  beside them) never count each other's.

The admin page is under **Sales & customers → Repairs**.