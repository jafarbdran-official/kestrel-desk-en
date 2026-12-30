---
title: "Jordan: a ransomware group claims a restaurant chain breach and 38 gigabytes of data"
date: "2026-12-30T21:33:50+03:00"
category: "هجمات الفدية"
slug: "jordan-restaurant-chain-interlock-claim"
summary: "A group calling itself Interlock announced on 23 December that it had breached a well-known Jordanian restaurant chain, according to a report by Khaberni on 26 December. According to digital economy specialist Moath Khlayfat, the group claims to have taken more than 38 gigabytes"
cover: "/assets/covers/jordan-restaurant-chain-interlock-claim.webp"
tags: ["Jordan", "Interlock", "ransomware", "restaurant chain", "customer data", "data protection", "extortion"]
---

A group calling itself Interlock announced on 23 December that it had breached a well-known Jordanian restaurant chain, according to a report by Khaberni on 26 December. According to digital economy specialist Moath Khlayfat, the group claims to have taken more than 38 gigabytes of data including laptop backups, financial files, databases, employee, customer and supplier records, and designs, with no independent confirmation so far of the volume or nature of what was leaked.

The outlet also quoted the ransomware tracking platform Ransomware.live saying the group negotiated with the Jordanian company, which refused to negotiate, and that the matter ended with the data published on dark web sites. The company had published no official statement at the time of writing, and no Jordanian official body has confirmed or denied the incident.

A correct reading starts with separating three things: the group's claim, what leak-site monitors confirmed, and what is actually established. The claim is a large number and proves nothing. Publication on a leak site proves the group posted files it says belong to the company, which is not confirmation, since the files may be old, fabricated or taken from elsewhere. Real confirmation comes only from the company or from independent technical analysis.

Even so, the pattern deserves attention because it repeats across the region. A ransomware group reaches an internal network through a stolen account or an exposed remote service, copies what it finds, then negotiates. When the company refuses to pay, the data is published. Refusal is a legitimate decision with reasons behind it, because paying funds the next attack and does not guarantee deletion. But refusal has to be taken with a plan, not instead of one.

Restaurant data is not ordinary data. In any chain, three kinds of information sit in the same system: staff records with names, salaries, national ID numbers and bank accounts; customer records in loyalty programmes with names, phone numbers, dates of birth and order preferences; and supplier and invoice data. Laptop backups add a more dangerous layer, because they usually hold unstructured work files, from spreadsheets to photographed identity documents.

The technical precondition in these cases is usually one of two: access to an unpatched remote endpoint, such as a network access gateway or management tool, or stolen credentials for a user with broad permissions. In food service in particular, the separation between the point-of-sale network and the management network is often weak, because branches are many and staff turn over quickly, so one account is given wider rights than it needs to keep operations moving.

Who believes they are out of scope here? The branch manager who says the data is local. In practice backups and financial files are usually centralised, and a single account at a branch can open the road to the central server.

The decision for an organisation in the region, and not only for restaurants, has five practical items. First, separate the point-of-sale network from the management network and from the internet, and test the separation. Second, enforce multi-factor authentication on every remote access path, and review and delete old accounts. Third, test backups, because having them does not mean they work, and a backup that cannot be restored is not a backup. Fourth, prepare a written notification plan in advance, because the first 48 hours decide a company's credibility. Fifth, know your legal obligations before an incident: Jordan has Personal Data Protection Law No. 24 of 2023, enacted in September 2023 and in force from 17 March 2024, with a one-year compliance grace period that ended on 16 March 2025, supervised by the Personal Data Protection Unit at the Ministry of Digital Economy and Entrepreneurship.

For a customer in Jordan, one specific piece of advice: if you use a loyalty card at restaurants, assume your name and phone number may be in circulating files, and refuse any message asking for a verification code or card details, because it will probably be the first to arrive after a leak like this.
