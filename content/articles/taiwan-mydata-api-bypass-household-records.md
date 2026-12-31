---
title: "Taiwan: a government data platform had 458,000 household records pulled through an API, not a hacked server"
date: "2026-12-31T15:03:22+03:00"
category: "تسريبات البيانات"
slug: "taiwan-mydata-api-bypass-household-records"
summary: "Taiwan's Ministry of Digital Affairs said on 29 December that about 458,986 household records, equivalent to 4.6 per cent of households in the country, may have been improperly downloaded or accessed from its MyData government platform, that it had disabled the path used, and tha"
cover: "/assets/covers/taiwan-mydata-api-bypass-household-records.webp"
tags: ["Taiwan", "MyData", "government data", "household registration", "API", "identity verification", "artificial intelligence"]
---

Taiwan's Ministry of Digital Affairs said on 29 December that about 458,986 household records, equivalent to 4.6 per cent of households in the country, may have been improperly downloaded or accessed from its MyData government platform, that it had disabled the path used, and that it had classified the incident as Level 3 under the Cyber Security Management Act.

According to the ministry, at twenty past four on the afternoon of 16 December it detected an abnormal surge in traffic to the platform, an investigation indicated a possible data leak, it reported the case to the Administration for Cyber Security and the Executive Yuan within an hour, and it took measures to block the attack. It added that the attackers used artificial intelligence tools and routed traffic through an internet address in San Jose, California, to bypass the identity verification mechanism, then obtained household registration and national ID data through an application programming interface linking the Ministry of the Interior's household registration database to the platform.

The central point the ministry stressed is that neither the platform nor the household registration system was directly breached, and that what happened was abuse of the API between them. It said the data that may have leaked is limited to the fields a household registration transcript carries, and does not include financial data such as card or bank account numbers, nor phone numbers, email addresses or social media accounts.

MyData is a government platform that lets a person view and download their own data held by government agencies and authorise its sharing when applying for a service or completing a procedure, instead of carrying papers to a counter. Its core value is that it puts the key to a person's data in that person's hands. The incident shows the key itself became the target.

The technical precondition here is not a flaw in the database but in the layer in front of it: verifying that whoever requests the data is the person it belongs to. When the API is guarded by an automated check asking for an ID number, a date of birth and a name, defeating the guard does not require breaking the database, only answering correctly thousands of times. AI tools make that repetition fast and adaptive, which is why the guard that was sufficient two years ago is no longer sufficient today.

That is where the volume came from. 458,986 records in a short period cannot be the product of manual work but of automation: consecutive requests, each of which looks legitimate to the system, with the anomaly visible only in the aggregate. The ministry did not detect it from a single suspicious login but from a jump in service volume. What saved the situation was monitoring the rate, not monitoring the error.

So who is actually exposed? The announced figure counts households, not people, and that is a large difference. A household record concerns one dwelling and normally covers its members with their ID numbers, family relationships and address. Pull the record of a family of five and five people are affected, including children and elderly parents who have never used the platform and do not know it exists. The party that thinks it is safe is anyone who never signed up, while their data sat in the system because someone else in their household used it.

The incident also has an accountability layer that matters no less. The Taipei Times quoted the ruling party's caucus chief demanding a strict investigation, accountability for whoever is responsible and a swift judicial inquiry, and the opposition caucus secretary-general asking where the ministry's annual cybersecurity budgets had gone, noting the system passed security tests in September and again in November without the flaw being detected. Legislators demanded compensation for those affected under the Personal Data Protection Act, citing an article that sets damages.

That observation about testing is the most important one for a defender. Passing a security test means the test found nothing, not that the system is safe. A test run by a human team against a list of known weaknesses does not simulate an automated attacker trying thousands of inputs an hour. What should be measured is therefore not the number of tests but whether there is detection of anomalous behaviour at the boundary, who reads the alert, and how long it takes to become a decision.

Even the notification decision was made in a way worth explaining. The ministry sent no text messages, no email and no messaging app notices, and said explicitly that it would not, because the leaked data does not include contact details in the first place, and because a wave of notifications would itself become a phishing channel run by fraudsters. It instead set up an official lookup page on a government domain that a person types themselves, entering their ID number, name and date of birth. That is the correct design: a notification that cannot be imitated.

The cost is that the burden shifted to the individual. Anyone who does not follow the news will not know, and anyone wary of links will ignore it, which is acceptable only if the official page is known, easy to reach and announced through every other available channel. The ministry published the address and asked the public to be careful, and that is the minimum.

The lesson goes beyond Taiwan: a household registration record knows where you live and who lives with you, and it is the most valuable thing a state holds about you after your number. The incident did not need to break it, only to ask it politely 458,986 times. Anyone building a government service on an API today should treat the guard in front of it as the vault itself, and measure what comes out rather than what goes in.
