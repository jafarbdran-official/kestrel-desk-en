---
title: "Bunnings and seventy thousand records: two incidents, two systems, one root cause"
date: "2026-12-18"
category: "Tech News"
slug: "bunnings-and-seventy-thousand-records"
summary: "On 18 December, the Bunnings retail chain published a guidance page for its customers and suppliers saying that on 9 December it identified unauthorised access to the records of about seventy thousand customers and suppliers, that the access came through a system vulnerability affecting accounts on its Australian and New Zealand sites, its Retail and PowerPass apps and limited supplier systems, according to the New…"
cover: "/assets/covers/bunnings-and-seventy-thousand-records.webp"
tags: ["Tech News"]
---
On 18 December, the Bunnings retail chain published a guidance page for its customers and suppliers saying that on 9 December it identified unauthorised access to the records of about seventy thousand customers and suppliers, that the access came through a system vulnerability affecting accounts on its Australian and New Zealand sites, its Retail and PowerPass apps and limited supplier systems, according to the New Zealand site Stuff, which reported it the previous day.

The sentence worth pausing on in the statement is not the number but what follows it: the company said its investigation then identified "further unauthorised access to customer information on our e-commerce platforms", meaning its websites, apps and Bunnings Marketplace, and that the two incidents "involve different systems but linked by the same root cause". That is a precise formulation and should be read slowly, because it means what was hit was not one application but something shared between two.

The difference between the two incidents is not an administrative detail. The first concerns account records; the second concerns customer information on platforms that process orders. The first has a published number; the second has none in the statement. Whoever reads the story as "seventy thousand records" reads half the incident, because the second half concerns people who actually bought something, and their number was not disclosed.

The company said what was accessed was names, addresses, email addresses, telephone numbers and order information, and what was not accessed was passwords, dates of birth and credit card details. That sentence is technically true and practically misleading if read as reassurance. Whoever holds your name, address, email and phone number and knows what you bought and when holds everything needed for a convincing phishing message, because a convincing message does not need your password; it needs to look like it came from a shop you know.

That is why the most important part of the statement looks administrative: Bunnings named the official domains its mail comes from, and asked customers to forward suspicious messages to a dedicated verification address. That measure is an implicit admission that the next risk is not money taken from a card but impersonation of the retailer. A company that knows its data is out knows the first use of it will be in its own name.

The technical condition that made both incidents possible is access to the account layer. The vulnerability, as the company described it, affected "accounts" across several sites and apps, not one page on one site. That is where the phrase "same root cause" comes from: the system that decides who gets in and who sees what is the shared system, and when it is hit, every interface that depends on it is hit, even if the customer sees separate sites.

The decision a security manager at an e-commerce company needs is not to patch the affected page. Patching handles the first incident and leaves the second question: what shared thing allowed one flaw to open two systems? The answer is usually one of three: a central authentication layer, an integration service between systems, or a service account with authority over both. Each needs a different action, and none is found by reading code rather than inventorying connections.

The second decision concerns containment. The company said it "restricted access to some systems, prioritising security over service availability", and that it increased monitoring and reviewed system access. That sentence should be read as an indicator of the size of what was not disclosed: restricting access to internal systems during a shopping season carries an operating cost, and a company bears it only when it judges the risk to be larger.

The third decision concerns notification. The company said it reported to regulators in Australia and New Zealand and contacted those affected. That is the part that matters more to a customer than the statement: did a message arrive or not. Whoever did not receive a message is not necessarily outside the incident; they may be in the second half that has no number.

A regional context makes this incident part of a pattern. According to Stuff, Woolworths had confirmed its online shopping services would not return until the new year, and had obtained an urgent court order in Australia after claims that stolen data belonging to millions of customers had been published online, claims the company said were unverified. The site added that SkyCity and Crown Law were dealing with separate incidents, and that New Zealand's National Cyber Security Centre reported about 1,700 incidents between July and September, about 600 more than the previous quarter.

That last figure is the most important in the whole context. One company reporting seventy thousand, another awaiting a court, and a national centre saying reported incidents almost doubled in a single quarter mean that what appears in the news is part of a wider movement. A reader following one incident reads a case; a reader following national figures reads a trend.

The group that thinks it is outside the count is the supplier. The Bunnings statement explicitly mentions "limited supplier systems", which means a small company selling to the retailer may be among the records without knowing, and its commercial data may be part of the incident. Suppliers are not usually notified the way customers are, because consumer notice is regulated by law while notice to a company depends on the contract.

The timing deserves a pause. The announcement came nine days after the first detection, in mid-December, at the peak of the buying season. Timing is not a journalistic detail: a company announcing at the peak of the season knows the announcement itself costs it money, and that delaying to January would be cheaper. Choosing to announce now, while restricting access to internal systems, is the part that deserves to be noted in its favour.

What remains unknown should be said: how many people the second incident covered, whether supplier data actually left, who is behind the flaw, and whether it was broad automated exploitation or targeting. What is established is seventy thousand records in a first incident, a second incident with no number, one root cause linking them, containment measures at the peak of the season, and a statement that gives customers what they actually need: how to tell that a message arriving in the retailer's name is not from it.

Read more: One parent company, three brands, one message: what the CDS breach of The Range and Wilko means · 200,000 Coop customers in Sweden: the personal identity number left through a third party · 742,000 bookings on the attacker's server: Frontier's data left through an old door
