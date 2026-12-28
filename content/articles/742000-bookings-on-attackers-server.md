---
title: "742,000 bookings on the attacker's server: Frontier's data left through an old door"
date: "2026-12-17"
category: "Tech News"
slug: "742000-bookings-on-attackers-server"
summary: "In mid-September, researchers at Cybernews were watching a server that had been left open to the internet. When they opened its files, they found nine CSV files holding bookings for Frontier Airlines: more than 742,000 reservations, the oldest from 2018, the newest from September 2026. The files were not on the airline's systems. They sat on a server controlled by the attacker."
cover: "/assets/covers/742000-bookings-on-attackers-server.webp"
tags: ["Tech News"]
---
That detail changes how the incident reads. In most breaches, the company's statement tells us what was taken and when. Here the evidence sits with the other party: the exploit code, the login scripts and the booking files in one place. The server was observed closed on September 25. Frontier was notified on October 2. The airline has not confirmed or denied the researchers' account.

### What the files held

The field list is heavy: full names, phone numbers and email addresses, home addresses, booking references, origin and destination airports, booking and modification timestamps, and in some records full payment card details rather than the last four digits.

That combination is the real risk, not the headline number. A full card opens the door to payment fraud. A genuine itinerary opens a second door: a message that looks like it came from the airline, quotes a real booking reference, and asks a passenger to confirm details before a "cancelled flight" or a "rebooking". The two kinds of fraud feed each other, which is why the airline has been warning passengers about a phishing campaign since November.

It is also worth being precise: 742,000 booking records are not 742,000 passengers. One booking can carry several travellers, and a file is duplicated every time a reservation is amended. Frontier has not said how many cards or how many passengers are involved.

### How the attacker got in

The exploit material on the server traces a chain that reads backwards. The attacker used secrets from a web.config file that appears to have leaked, forged a login cookie, and bypassed authentication. That allowed a malicious file upload, which was used to exploit a known remote code execution flaw in older versions of the Umbraco content management system, tracked as CVE-2019-25137. The version the code refers to reached end of life in September 2023.

At the end of the chain, the attacker installed a web shell disguised as a legitimate API endpoint. That is the most instructive part technically. The door was not opened by a zero-day. It was opened by an old key, a known window, and a system nobody was patching any more, sitting on the edge where it met the internet.

### Why the full card was there at all

The technical question worth putting to the airline is why complete card data sat inside a booking system in the first place. Large retailers normally keep payment tokens at the processor, so the booking engine sees a reference with no value if it leaks. A full card reaching reservation files means either the payment path ran through a system that stored it, or old records stayed where they should not have. Any audit that follows should start there rather than at the record count.

The same applies to asset management. The entry chain did not need a new flaw. It needed an end-of-life system left in service, a configuration file holding secrets nobody had rotated, and an upload path nobody had restricted. Each of those is cheap to fix, and each one alone would have broken the chain.

For scale, the incidents with larger numbers have not always been worse. British Airways in 2018 touched roughly 380,000 cards, easyJet in 2020 about nine million customers, Cathay Pacific 9.4 million passengers. The difference is that the first carried payment data and the others did not carry cards at that scale. The record count attracts the headline; the data type decides the harm.

The regulatory gap makes this worse. The United States has no single federal breach notification law, only state laws with different thresholds. A passenger may therefore never learn that their card was in those files, unless a phishing message quoting their booking reference arrives first.

### Uncomfortable context

Frontier has not had a quiet year. It faces consolidated litigation over breaches in May and June that exposed data on at least 11,482 people, including Social Security numbers. On October 2 it issued a separate incident notification about its customer care database, which included driver's licence numbers. In November it warned passengers about phishing messages that carried genuine reservation details.

No link between the three has been established. The sequence still says something about exposure: an ultra-low-cost carrier with around 170 aircraft and revenue above $3.7 billion last year, holding full card data inside its booking system while running an end-of-life content system on its edge.

### What can actually be concluded

Investigators usually ask whether the company found the intrusion itself. There is no clear answer. The researchers noted that the internal URLs and files referenced in the attacker's material were no longer reachable when they investigated, which proves nothing in either direction.

What is established is that the server stayed open for ten days after discovery. In that window, anyone could copy the same files. Any response to the incident therefore has to assume the data left more than once, and that closing the server ended the public display rather than the distribution.

For anyone who flew Frontier in the past eight years, the usual steps are no longer enough: watch the card statement, replace a card saved in the account, and treat any message quoting a correct booking reference as a warning rather than proof. The reference number is no longer a mark of trust. It is the material of the campaign.

The larger question remains with the airline: how many cards, which passengers, and why no statement yet.

Read more: One reviews platform and dozens of shops: how the Yotpo breach reaches Barnes & Noble and Rip Curl customers at once · Japan’s PAL CLOSET: about 9.6 million member accounts leaked from the 3COINS online store · Australia’s Woolworths halts online shopping after a second cyber incident in four days
