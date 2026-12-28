---
title: "Three hops between you and the company whose systems leaked your data: the story of 86,565 electricity meters"
date: "2026-12-19"
category: "Tech News"
slug: "three-hops-between-you-and-company"
summary: "On 18 December, Japan's Chubu Electric Power Grid, together with Chubu Seiki, published a joint notice saying customer information may have leaked, not from its own systems but from those of a parts supplier to its own supplier."
cover: "/assets/covers/three-hops-between-you-and-company.webp"
tags: ["Tech News"]
---
On 18 December, Japan's Chubu Electric Power Grid, together with Chubu Seiki, published a joint notice saying customer information may have leaked, not from its own systems but from those of a parts supplier to its own supplier. The utility buys meters from Chubu Seiki, Chubu Seiki buys parts from Osaki Electric, and Osaki suffered a ransomware attack on 17 November and reported on 16 December that information stored in its systems may have leaked, according to the notice and a report published by a specialist site the following day.

The number the utility announced was 86,565 records: 70,259 individual customers and 16,306 corporate ones. The data potentially involved is the customer's name, some of it including information that could identify an address, the customer number, the contract type, the contract change history, and metering readings. The utility said it has not confirmed an actual leak so far and that it reported the matter to Japan's Personal Information Protection Commission.

The idea worth pausing on is not the number but the route. Three hops separate the customer from the entity that was attacked: the customer deals with the utility, the utility dealt with the meter manufacturer, and the manufacturer dealt with the parts supplier. The data reaching the last link was not sent there to be leaked but because it was necessary for manufacturing: the contract's specifications, its type and the meter reading determine which meter is installed and how it is configured.

That means the question "who holds my data?" no longer has a simple answer. The customer knows the utility's name, does not know Chubu Seiki, and has never heard of Osaki. When the last link is breached, the formal notice comes from the first link, the data came from the fourth, and responsibility is split across two contracts nobody knows about.

The real value of the leaked data here is the metering readings, the kind nobody usually notices. A meter reading is not only a figure about consumption but an indicator of whether someone is at home or away, of working hours, and of how the pattern changes from week to week. Whoever holds a series of readings for a home can infer what names and numbers do not say: when the house is empty.

The utility said in its notice that it will work with the relevant ministries and the privacy commission, and urged customers to be wary of anyone impersonating the utility or the manufacturer. That warning is not a formality: whoever holds the customer's name, membership number and contract type can build a message demanding a data update or a payment, using accurate details to make it convincing.

Osaki said in its disclosure that production, shipments of existing orders and processing of new orders have been normal since 10 December, that some information it holds did leak, that the utility's information was not among the material published online at the time of its notice, and that the extent of data transferred externally is still under investigation. That wording is precise and should be read as it stands: "was not among what was published" is not "was not leaked".

The difference between those two phrases is the difference between a confirmed and a possible incident, and also the difference between two notices. The utility speaks of a "possibility" because the investigation is unfinished, and Osaki speaks of a confirmed leak because one occurred. A customer reading both understands that the truth lies between them, and that nobody yet knows whether the meter data left.

The decision a utilities manager needs comes down to five steps. First, inventory every supplier, not only the direct one, but everyone through whom any part of customer data passes. Second, set in the contract which data is shared, why, and for how long, because data shared "for manufacturing purposes" is usually shared as a whole file rather than specific fields. Third, reduce what is shared: does a parts manufacturer need the customer's name, or an identifier, a contract number and a reading? Fourth, there must be a binding notification path from the last link to the first, because the party that discovers the breach is not the party that owns the customer data. Fifth, test the chain before an incident by asking every supplier one question: what data of our customers do you hold, and do you know you hold it?

There is a lesson about timing. The attack was on 17 November and the notice of possible leakage on 16 December, about a month. That month is the time a supplier in the third link needed to learn what it held. The customer learned nothing during it, and still does not know whether their data left.

What remains unknown should be said: whether the meter data actually leaked, how many customers were affected if it did, and who is behind the attack. What is established is that an attack on a parts supplier reached a utility's customers' data across two hops, that what may have left is names, contract numbers and metering readings, that the notice came a month later, and that a customer does not yet know whether they are among the 86,565 or outside them.

Read more: 7.4 million records at Goldwin: the weak point was the bridge, not the storefront · 200,000 Coop customers in Sweden: the personal identity number left through a third party · 742,000 bookings on the attacker's server: Frontier's data left through an old door
