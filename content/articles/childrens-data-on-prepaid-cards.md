---
title: "Children's data on prepaid cards: the processor nobody will name"
date: "2026-12-17"
category: "Tech News"
slug: "childrens-data-on-prepaid-cards"
summary: "On December 12, a third-party card processor told HyperJar, which issues prepaid cards for under-16s linked to a parent's account, that its customer data had been breached. The company suspended card payments and transfers, then emailed every customer on December 14. It has not said how many people are affected, and it has not named the processor that was breached."
cover: "/assets/covers/childrens-data-on-prepaid-cards.webp"
tags: ["Tech News"]
---
The data involved, as the company confirmed to The Register and as customers' copies of the email show: names, home and email addresses, phone numbers, and some card details, which per the email include the card number and expiry date. HyperJar says it found no evidence that CVVs or PINs were accessed, and that a child's date of birth was not among the data.

That last reassurance deserves a second look. The email argues that because the date of birth was not accessed, a child's data "cannot be identified as belonging to a child". That may hold inside some systems, but it means little when the data is a child's name, home address and a card number issued under a product built for children. The link sits in the nature of the product, not in a date-of-birth field.

### What a card number without a CVV is still worth

The missing CVV lowers the risk; it does not zero it. A card number with an expiry date is enough for some card-not-present attempts at merchants that do not enforce the code, and enough for convincing targeting: a message carrying the name and the number, asking to "confirm" more details. And because the cardholders here are children, the person actually targeted is the parent, who holds the account and the email address.

The money side is separate from the data side, and that distinction matters. Funds in HyperJar accounts are held with a regulated e-money company and are unaffected, the company says, and any unauthorised payment is refunded in full. A refund does not return data that has already left.

### How a processor falls in the first place

A processor is not one box. Behind it sit merchant APIs, administrative panels, batched payment files moved on a schedule, and sub-processors that run one component of the chain. Each link is a door, and most of them never face the kind of security review the customer-facing surface gets. When a processor is breached, the attacker does not receive one merchant's data. They receive a table that joins the card to the merchant and to the date.

The Spanish case also carries half a good story. Redsys said it detected no fraudulent activity resulting from the incident, while press reporting said fraudulent payment attempts worth €200 million to €300 million were detected and blocked. Detection and blocking are the difference between a breach that is managed and one that turns into direct losses.

### One processor, everything behind it

The notice does not name the processor, and there is no technical reason to withhold it. But the incident is not alone this week. On December 11, three airlines disclosed breaches caused by a break-in at a shared payment provider, APEXX: Ryanair with around 500,000 customers, Jet2 with about 75,000, and Virgin Atlantic with roughly 100. In Spain, Redsys, the country's main payment processor, disclosed an attack it spotted on November 30, and local reporting put the figure at around 500,000 cards, 397,000 domestic and 103,000 international.

That is the pattern. The merchant hardens its own front door, the processor holds data for thousands of merchants, and when one processor falls, brands with nothing in common fall with it. The consumer then receives three or four apology emails in the same week from companies they cannot connect to each other.

### Children's data specifically

Data about minors carries different weight because misuse surfaces years later. A child does not watch a bank statement, does not read a credit report, and does not notice that their name was used to open an account. The harm appears when they apply for a loan or a phone line and find a trail they did not create. That is why the quietest line in the email, the one saying the date of birth was untouched, needed a longer explanation rather than a clause.

### Disclosure without numbers

HyperJar said what it knew: which fields were involved, which were not touched, and which services it restored. Transfers and chip-and-PIN payments are back; online purchases were still suspended at the time of writing. But it did not say how many customers, which processor, or how the attacker got in. In an incident involving children's data, silence on the count is not an administrative detail.

The timing here was good by the usual standard: two days between the processor telling HyperJar and the company telling customers. But the speed was not entirely HyperJar's choice; it was set by the processor that informed it. In this model a customer knows what the last link in the chain knows, which is another reason to press the three questions nobody has answered yet.

For consumers, three practical steps: treat any message asking for card data or a code as hostile, watch the statement over the coming weeks, and replace the card if it is saved with online merchants. For companies, the question this whole week forces is: who holds our customers' data on our behalf, under what contract, and what notice reaches us if they are breached?

The harder question is structural. One payment service serving hundreds of merchants turns a single incident into a sector event. Until disclosure rules reach a level that lets a customer know who is holding their card, the letters will keep arriving late, and with as few numbers as possible.

Read more: Four million records from one payment interface: what Japan’s Pizza Hut breach means · One parent company, three brands, one email: what the CDS Superstores breach means · Your face is not a password: what the leak of skin images from Japan’s Kose means
