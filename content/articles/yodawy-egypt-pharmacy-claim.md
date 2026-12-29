---
title: "Yodawy data offered for sale: what a pharmacy order history means, even before anyone confirms the breach"
date: "2026-12-29"
category: "Data Leaks"
slug: "yodawy-egypt-pharmacy-claim"
summary: "A user on the PwnForums hacking forum, posting under the alias Lenken, has offered a database he says was stolen from Yodawy, the Egyptian platform for online pharmacy orders and health insurance benefits. According to the seller's post, the set holds 550,858 customer records, 5.2 million order…"
cover: "/assets/covers/yodawy-egypt-pharmacy-claim.webp"
tags: ["Yodawy", "Egypt", "online pharmacy", "for-sale listing", "hacking forum", "phishing", "data protection"]
---

A user on the PwnForums hacking forum, posting under the alias Lenken, has offered a database he says was stolen from Yodawy, the Egyptian platform for online pharmacy orders and health insurance benefits. According to the seller's post, the set holds 550,858 customer records, 5.2 million order records and 839 employee accounts, with sample rows published as proof and the full set available through the forum's escrow service.

Al Arabiya reported the offer on 28 December, citing a report published by the Daily Dark Web account on X, and hify.ai carried it the same day. The first thing that has to be said plainly: these are claims that have not been independently verified, and Yodawy has neither commented nor confirmed any breach of its systems. What a reader has today is a for-sale listing on a forum, not a disclosure from the company.

The claims still deserve attention, because what is described is not banking data but a pharmacy purchase history. The customer records as described carry names in Arabic and Latin script, mobile and alternate phone numbers, street addresses, and information about the insurance company or employer linked to the customer. The order records carry order value, status, date and time, and delivery details. The employee records carry internal login names and corporate email addresses.

The difference between this and an ordinary email leak is inference. A pharmacy record does not say what illness a person has, but it says what they bought, when, for how much and from where, and that can be enough to infer a health condition with reasonable confidence: a repeated chronic medication, a product tied to a particular treatment, a purchase pattern that points to ongoing care. That is where the danger sits: a name, an address and a phone number joined to a pharmacy purchase history is a more sensitive profile than an ordinary account record, even with no medical file attached.

The likely uses come in three, in order of probability. First, sharper phishing: a message that names a specific order, a delivery slot or an insurance company becomes convincing because it knows a detail only someone who dealt with the platform would know. Second, impersonation or extortion built on the type of products bought, which is the most serious risk in this kind of leak and the least discussed. Third, targeting staff: internal login names and corporate addresses open the door to credential stuffing or to internal-looking impersonation messages.

Three questions should come before any confirmation. First, are the records recent? The published samples say yes, and that alone warrants a response from the company. Second, do they hold enough to tie a record to a real person? A name, a phone, an address and an order do exactly that. Third, has a regulator been notified? In Egypt the body concerned is the Personal Data Protection Center, and asking it is legitimate even before the company comments.

The technical lesson is not about Yodawy alone: any platform that combines identity, delivery, payment and insurance gathers in one place enough to build a profile of a person, and the value of that profile is not measured by record count but by how easily an attacker can tie a record to a person. A million records with no address and no phone are less dangerous than half a million with both.

The practical decision for a customer in Egypt or anywhere else does not wait for official confirmation. Change the password if it was used on Yodawy and on another account, stop reusing it, treat any message that mentions an order or an insurance benefit and asks for a code or card details as suspect, and verify through the platform's own published channels rather than a link inside the message. For staff, a different password for every internal system, and a word to the security team about any message asking for login details.

The corporate decision is about what is kept, not about what leaks. Does a pharmacy platform need to keep a full street address after delivery? Does it need order records at that level of detail for years? And how many people inside the company can read the table that joins name to phone to address to order? Those are design questions, and answering them before an incident is cheaper than any statement after one.

The Egyptian regulatory context: Law No. 151 of 2020 on the protection of personal data places protection and notification duties on the controller, and the question that stays open in every incident of this kind is enforcement capacity, meaning who checks, how fast, and what the practical penalty is for a company that neither comments nor discloses.

If the offer is genuine, the date that matters is not the date of publication but the date of extraction. The published order samples carry timestamps running to late December 2026, which, if accurate, means the data left recently and the breach is not old. If it is not genuine, what matters is that the company has neither denied nor confirmed, and silence in these cases is neither innocence nor guilt but a gap that a direct question from journalists and the regulator should fill.

The lesson beyond this platform and this country: the leaks that matter are not only the ones a large company announces with a polished statement, but the ones that surface first in a forum as a for-sale listing, and that everyone decides to ignore because nobody confirmed them. The customer's real deadline starts at the listing, not at the statement.
