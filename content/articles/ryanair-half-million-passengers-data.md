---
title: "Ryanair: half a million passengers' data leaked through a payment provider, and the risk is not the card but the booking reference"
date: "2026-12-12"
category: "Tech News"
slug: "ryanair-half-million-passengers-data"
summary: "Ryanair has said a breach at a third-party payment services provider, APEXX, exposed the personal data of about 500,000 passengers, including names, contact details and booking reference numbers. The airline said no payment information was affected and that its own IT systems were not impacted, according to The Irish Times and Al Jazeera."
cover: "/assets/covers/ryanair-half-million-passengers-data.webp"
tags: ["Tech News"]
---
The company said it is working closely with APEXX to understand the nature and extent of the incident and assess its impact on individuals, that it is notifying all affected customers, and that it is implementing measures to protect those bookings from unauthorised interference. It added that APEXX is not processing any Ryanair payments pending full resolution of the incident.

The sentence worth stopping at is not the number of people affected but "protect these bookings from unauthorised interference". The question many will ask is what the danger is if the card was not stolen. The answer is that what leaked is the administrative key to the booking, not the means of payment. On most airlines a flight booking is managed with a short booking reference plus a surname, and whoever holds both can open the booking, change a seat or a flight or contact details, and sometimes request a refund or add services. The booking reference is in practice a password, but it is not treated as one: it is short, permanent, never changed, and shared by email with everyone connected to the trip.

That is not theoretical. On most airline websites, entering the booking reference and the family name opens the "manage booking" page, from which seats and bags are changed, contact details added and paid services ordered. No second factor is requested there, because the design assumes that whoever holds the reference and the name is the passenger. That assumption was reasonable when the reference was printed on a sheet handed over in person; it is no longer reasonable when the reference passes through payment providers, intermediaries and email.

Because the leaked data includes name, contact details and booking reference together, an attacker does not need to guess. They can build a message that appears to come from the airline, carrying the passenger's name, travel date and booking reference, and ask them to "confirm payment details", "pay a fare difference" or "update their travel information". With those details, the phishing message reads less like an attempt and more like an official notice.

That produces the second layer of risk, which arrives before the flight itself: a passenger who knows their data leaked becomes more willing to cooperate with anyone claiming to protect their booking. Campaigns after every leak exploit exactly that, not only in the first days but weeks later, when people have forgotten the incident and the leaked data is still valid.

It helps to separate who is actually exposed. Not everyone who ever flew with the airline, but those with a current or recent booking made through the affected payment path. Those at highest risk are people with a flight in the coming weeks, people who booked for others (and so hold several bookings in other names), and anyone who paid through that path and has not travelled yet. Someone who travelled and whose booking is closed is less exposed, but their data is still in the leak.

Al Jazeera's report adds that other companies reported similar incidents in the same days, which suggests what happened is not a one-off error at a single provider but pressure on the payment provider layer itself. That layer in particular gathers a different mix of sensitive data: it sees names, contact details and order references, may see part of card data, and operates at the junction of many systems it does not control.

The question to put to airlines is not "were we affected" but "what does a booking reference authorise its holder to do". If the reference alone is enough to change a flight or request a refund, then it is a credential and should be treated as one: additional verification for any sensitive change, immediate notice to the passenger of any change, and the ability to reissue the reference. Those are simple technical measures, but they collide with an old industry habit of treating the booking reference as information rather than authority.

There is a wider lesson about the payment chain. The airline said its own systems were not breached, which is probably true, and which does not help the passenger. From the traveller's point of view, data about them sat with a third party working for the airline, a party they had no relationship with and no way to assess. Travel payments are full of such parties: gateways, travel service providers, distribution intermediaries. A large company is now judged by what it does at its edges, not only in its own servers.

What an affected traveller should do: never use a link in a message claiming to be from the airline, open the airline's app or type its address by hand, review the booking themselves, report any change they did not make immediately, and refuse any call asking for a verification code or card details. And if they paid through a shared path used for other bookings, they should review their card statements rather than rely on the airline's account of events.
