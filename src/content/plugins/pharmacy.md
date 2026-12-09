---
title: "Pharmacy"
summary: "Patients, prescriptions and the controlled-drug register for a pharmacy. It comes with Product Plus and Alternatives."
description: "Patients, prescriptions and the controlled-drug register for a pharmacy. It comes with Product Plus and Alternatives."
---

Patients, prescriptions and the controlled-drug register for a pharmacy. It comes with [Product Plus](/plugins/productplus/) and [Alternatives](/plugins/alternatives/).

![Pharmacy](../../assets/shots/plugins/pharmacy.jpg)

- **Patients** are customers with allergies and a profile (NIC, phone).
- **Prescriptions** understand dose shorthand like `1-0-1` and work out how much to give.
- A **💊 Patient** panel at the till adds a script's medicines to the cart. The dispense (who was given what, for the controlled register) is saved with the sale itself, so it can't go missing; a receipt sold without a patient can be recorded later from the register. A dose label can print.
- **Refills due:** a call list of patients whose medicine is about to run out.
- **Refill due SMS** (with [SMS](/guides/sms/) set up): a patient on a repeat prescription gets one text when their
  medicine will run out within 5 days — once per hand-over, never after you've marked them Called, and not once it
  has already run out. The text leaves the medicine names out at first (a family may share the phone); add
  `{medicines}` in SMS Setup if you want them. It's automatic: **On / Off** in Setup, sent outside quiet hours.
  The call list marks those patients **SMS sent**.
- **Controlled-drug register:** a record to help you, not a check that you meet NMRA or other rules; the pharmacist
  stays responsible for those. It is read straight from stock movements, so it can't drift from the real stock. A controlled drug can't be [frozen](/guides/stock/#freezing-stock-while-a-shop-starts): count it in full on day one.
- With [AI Assistant](/plugins/aicatalog/), the prescription and controlled marks and usual doses can be suggested in bulk, for the pharmacist to check. A chatbot's answer is only a suggestion: it can miss a mark or be wrong about a dose.
- Medicines use core [packs](/guides/stock/#products) (a card of 10 sold whole or loose) and [batches](/guides/stock/#batches-and-expiry).

The admin page is under **Sales & customers → Pharmacy**.