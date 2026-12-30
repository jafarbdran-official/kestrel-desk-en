---
title: "Ireland's pre-Christmas checkout breaches: Dunnes Stores is the latest"
date: "2026-12-30T10:50:06+03:00"
category: "تسريبات البيانات"
slug: "ireland-christmas-checkout-breach-wave"
summary: "The Irish retailer Dunnes Stores said on 29 December that it had notified the Data Protection Commission of a breach affecting customer data, and that what may have been copied includes payment card details, phone numbers, email addresses and order values. The commission said it"
cover: "/assets/covers/ireland-christmas-checkout-breach-wave.webp"
tags: ["Ireland", "Dunnes Stores", "checkout breach", "payment cards", "third-party supplier", "Data Protection Commission", "e-commerce"]
---

The Irish retailer Dunnes Stores said on 29 December that it had notified the Data Protection Commission of a breach affecting customer data, and that what may have been copied includes payment card details, phone numbers, email addresses and order values. The commission said it is assessing the notification, and the detail that matters most to shoppers is the narrow window the company set out: from 4.15am on 21 December to 2pm on 22 December, on the checkout page of its fashion and home website only, not the grocery site.

The company attributed the unauthorised activity to a third-party supplier that handles part of its checkout, said the supplier had fixed the issue and that an investigation continues. That short sentence is the whole problem. A checkout page on any modern store is not one page but layers: an analytics script, a loyalty script, an address verification script, a payment script, and sometimes a script added by a content management vendor or a marketing agency. Each runs inside the browser at the moment the customer types a card number. Whoever compromises one supplier does not need to breach the store; they place a line in a file loaded from their own server, and wait.

The pattern is not new, but it returns every time the shopping season presses on technical teams. The merchant sees nothing unusual in its logs, because the data is read on the customer's device and sent to a domain that looks legitimate. That is why discovery usually waits for bank complaints.

What matters about the Dunnes case is that it is not isolated. Over the past eight weeks Ireland has recorded a cluster of incidents. The property portal MyHome.ie was taken offline after unauthorised access to data provided by people making property enquiries, and now carries a warning about fraudulent emails using its name. Bauer Media said names and contact details of participants in a cash competition across its radio stations were stolen on 17 December. The Harvey Norman website was taken down, and Woodie's, The Range, Brown Thomas and Arnotts dealt with similar incidents. A month earlier it emerged that data from hundreds of thousands of credit union accounts was breached in October through payments software supplied by a Belfast firm, that the information viewed included IBAN and BIC numbers, and that 1.4 million requests were made to view account details. Irish media reported that police have identified a suspect.

The monitor FM CyberSecurity counted 52 publicly known breaches in 12 months and said the number tripled in the last eight weeks, with Ireland disproportionately hit compared with the United Kingdom. Published figures are always lower than reality, because they count only what becomes known through regulators, companies or the press.

Who thinks they are affected here? A customer who bought from the grocery site. They are not, and the company said so plainly. Who thinks they are not affected? Someone who bought a piece of clothing in those hours and paid by card, then forgot about it. That is the affected person, and they need to act rather than wait for an email.

The decision facing a merchant is clearer than it looks. First, inventory every script running on the checkout page, who owns it, when it last changed, and who can publish to it without review. Second, enforce a content security policy that allows only known domains, and monitor for changes to page elements, because malicious scripts usually run in the page itself. Third, do not assume a supplier's fix means your problem is over, because the next question is how long the script ran and how many cards passed through it. Fourth, card data creates two obligations, notifying the data protection authority and notifying the payment provider or acquiring bank, each with its own route and deadlines.

For the shopper, three things help: check the statement for small unfamiliar charges, ask for a replacement card if they paid inside the stated window, and never trust a message that asks for full card details under any pretext. A bank does not need your PIN to refund you.

One question the press coverage does not ask: how many of these incidents could have been prevented by reading one supplier contract? Usually more than anyone assumes.
