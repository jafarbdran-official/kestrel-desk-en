---
title: "Italy's Mooney Confirms a Cyberattack and Refuses to Pay a Ransom, While a New Group Claims 66 GB of Payments Data"
date: "2026-12-08"
category: "Tech News"
slug: "mooney-cyberattack-refuses-ransom"
summary: "Mooney, the Italian electronic money and payments company, confirmed on December 5 that it had been the victim of a cyberattack by a \"criminal organization\" and that it had not given in to ransom demands. The statement followed a claim made on December 4 by a group calling itself h4x0r LAaB that it had stolen about 66 GB of the company's data."
cover: "/assets/covers/mooney-cyberattack-refuses-ransom.webp"
tags: ["Tech News"]
---
Mooney, the Italian electronic money and payments company, confirmed on December 5 that it had been the victim of a cyberattack by a "criminal organization" and that it had not given in to ransom demands. The statement followed a claim made on December 4 by a group calling itself h4x0r LAaB that it had stolen about 66 GB of the company's data. Mooney belongs to the Intesa Sanpaolo group and, through a network of tobacco shops, bars and newsstands, lets people pay utility bills, fines and PagoPA public-sector notices, make bank transfers and top up phones and prepaid cards.

The figures below come from the attacking group itself unless stated otherwise, and no independent party has verified them.

### What the group claims

According to ransomware.live, a site that archives what gangs post on their leak sites, the claim first appeared on December 4 at 18:34 UTC. The group describes a full "identity kit" for more than 100,000 people and merchants, including 80,484 tax codes, 37,241 IBANs and 29,787 signed documents for anti-money-laundering checks, and says account balances exceed 17.3 million euros. It also claims control of 48,088 accounts (62.6 percent of the base) and says it holds production system credentials, such as databases, message queues and access tokens, plus the TLS certificates of a fleet of point-of-sale terminals.

According to the Italian site Fanpage, which examined the samples with an IT expert, they contain complete records of shop owners and operators with names, addresses, tax numbers, phone numbers and email addresses, almost 30,000 PDF files including contracts and anti-money-laundering forms, and identity cards with faces clearly visible. The samples therefore lean toward merchant and operator records more than ordinary customer files, because the owners of points of sale work through a dedicated portal.

### What Mooney said

Mooney's statement, dated Milan, December 5, as published in translation by Pasquale Pillitteri's site, says its monitoring systems detected the intrusion, countered it, contained its effects and stopped it from continuing, with no impact on business operations. It says it sent the required notifications to the competent authorities within the legal deadlines and informed the parties involved and the suppliers who could be affected by the same activity. It says the group made repeated extortion attempts, that the company did not give in, and that it reported those attempts to the authorities.

The most important sentence in the statement says that a "large part" of the problems highlighted by some media "does not appear to be directly attributable" to its own technology infrastructure. The company did not say how much data was taken, what kind, or how many people are affected. That is a gap in disclosure the reader should keep in mind.

### A disagreement over the date

The group's document places the data theft on July 10, 2026, almost five months before the claim, while the tracker places it on the day of the appearance, December 4, without confirmation. If July is right, the data may have sat idle for months, or been traded or bought from whoever took it first, a common path in the leak market. The group's document does not identify the entry point.

The expert Fanpage consulted proposed a possible chain starting from an IDOR flaw, which lets someone read other users' data by changing an identifier in the request sent to the server, from APIs without authentication, from passwords stored in plain text in the code of an Android app and from default passwords on two platforms. That is an interpretation of the samples and not a technical investigation of the systems, and Mooney's statement implicitly rejects attributing a large part of the problems to its infrastructure.

### The myCicero precedent

Pillitteri's site recalls a separate case: the breach of myCicero, the company that owns the MooneyGo app, in late March 2025, on which Italy's data protection authority, the Garante, issued an order on August 4, 2025 that referred to about 7.6 million data subjects. No link between the two incidents is known today. The company is different, the systems are different and the gap is about a year, and I draw no conclusion from it about the current incident.

### What customers and merchants can do

These are my general recommendations. Anyone who dealt with Mooney or its points of sale should expect scam messages that use real personal data, should not open links in messages claiming to come from the company, a bank or a tax body, and should contact the organization through its official channels. Merchants should change the password of the merchant portal, turn on two-step verification if available, and review the activity on their accounts. Anyone who thinks a copy of their ID is involved should watch for loan or subscription requests in their name.

### My view

This is my personal opinion. I think the most dangerous part of the story is not the 66 GB figure, which is a claim from a party that profits from fear, but the combination of tax codes, bank accounts, identity documents and contracts in one file, because that combination makes later fraud convincing. Mooney's statement is firm on one point, that the company did not pay, but vague on the most important one, what was actually stolen. I will wait for a more precise disclosure from the company or the data protection authority before drawing conclusions, since the group is new, trackers classify it as emerging, and its credibility has not been proven.
