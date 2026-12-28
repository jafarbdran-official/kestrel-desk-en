---
title: "Four of Korea's five biggest banks: small numbers, and a story that is not small"
date: "2026-12-17"
category: "Tech News"
slug: "four-of-koreas-five-biggest-banks-small"
summary: "Woori Bank and Standard Chartered Bank Korea reported separate data breaches on Thursday. At Woori, an external system used to process applications for the bank's affiliated services was breached, exposing 14,175 records: 13,437 belonging to bank employees and 738 to people who had applied for those services."
cover: "/assets/covers/four-of-koreas-five-biggest-banks-small.webp"
tags: ["Tech News"]
---
Woori Bank and Standard Chartered Bank Korea reported separate data breaches on Thursday. At Woori, an external system used to process applications for the bank's affiliated services was breached, exposing 14,175 records: 13,437 belonging to bank employees and 738 to people who had applied for those services. The fields were names, user IDs, phone numbers and email addresses, with no resident registration numbers and no financial data, according to the bank.

At SC Bank Korea, the bank detected unusual access attempts on an add-on service tied to internet banking on Sunday evening. Data on 236 customers was exposed, including internet banking user numbers and deposit account numbers. The bank suspended the service and began a full review.

### The small number is the point

Read alone, both look minor: 14,000 and 236, against 25,000 at Shinhan in October, or the millions in other incidents. The Korean context says something different. The Financial Services Commission reported that 37 financial institutions logged 40 security incidents between September 30 and November 3, with roughly 473,000 personal data records confirmed exposed. Four of the country's five largest banks have now acknowledged an incident. The fifth, NH NongHyup, is the only exception.

The wave began two months ago. In October, Shinhan disclosed around 25,000 customers in an incident suspected of being AI-assisted, while separate breaches touched 2,210 customers at KB Kookmin and 89 at Hana. At the same time attackers tried Woori, whose intrusion prevention system blocked them. Reporting also names Korea Development Bank, BNK Busan Bank, insurers, securities firms and card companies. The picture is not one large incident but a series of small ones in sequence.

### Side systems, not the core

The important technical observation is that both attacks hit peripheral systems: the affiliate-application platform, and an add-on inside internet banking. Nothing at the heart of the banking system. That is not a comfort; it is a precise description of a pattern. Core systems sit inside regulatory controls, penetration tests and constant monitoring. Side systems are built to serve an administrative purpose, are sometimes run by a small team or a vendor, and still carry permissions over databases full of names and phone numbers.

Woori said the IP addresses used in the attack traced to locations in South America and Europe, and that AI is believed to have been used. The second part deserves care: the bank offers no evidence, and Korean press is reporting its account. Even without AI, what is happening is better described as automation: broad scanning of exposed systems, replaying stolen credentials, fast exploitation of published flaws, and Korean-language phishing written with fewer mistakes.

Attribution is hard in this kind of incident. The addresses trace to South America and Europe, which may mean hosting infrastructure or a relay network rather than the attacker's location. Tooling shared across several groups, and software sold as ready-made platforms, make the technical fingerprint less telling than a reader might expect. "AI-assisted" therefore remains a description of method, not proof of identity.

### Why account numbers matter

The SC fields look thin: a user number and an account number. In South Korea that combination is the raw material of phone fraud. A caller knows your name and your account number, asks about a "suspicious transaction", and pushes you to install an app or move money to a "safe account". The incident does not end with a database dump. It ends with the first call made a week later.

Woori says no bank customers were affected. That is true in the narrow sense, but 13,437 employees are not an administrative figure. They are people with names and contact details, and they can be the easier target precisely because they are known inside the industry.

Who benefits from employee data? Someone who wants to sound internal. A staff member's name, phone number and email address are enough for a call that convinces a colleague that "IT" needs a code or a password, or for a message with a genuine signature sent to another person at the bank. The 738 applicants are the weaker group: people who handed their details to a small portal, and who usually do not know which system holds them or whom to complain to.

There is also an incentive problem in how breaches get reported. An institution that announces a small incident faces immediate questions about why it happened. One that stays quiet faces none. When 37 institutions report 40 incidents in five weeks, the aggregate becomes the real story, and no single institution produces that number. Which is why the regulator's tally, not the scattered press releases, is the thing worth following.

### What has to change

The operational lesson is clear and expensive: inventory every internet-facing system, including small add-on services, assign an owner to each, require two-factor authentication on all of them, and monitor data leaving rather than only traffic arriving. Systems built once for an administrative purpose are the ones that fall out of the inventory, and one of them was the way in here.

Disclosure remains the open question. A figure of 473,000 records across 37 institutions in five weeks means a Korean customer received scattered notices rather than a single picture. Aggregated sector disclosure, which the FSC produced after the fact, is what lets a customer understand the scale of exposure instead of reading one small story each week.

What a customer can do now is limited but not nothing: never share a code or a password on any call, call the bank on the number printed on the card rather than the one that appears on the screen, and assume that their name and account number may be used in a convincing call in the coming weeks.

Read more: Twenty-five thousand customers and an outside email company: how a small leak in Lithuania becomes a test of customers’ trust in their bank · Hargreaves Lansdown confirms theft of client data including National Insurance numbers · Munich Re restores its systems in stages after cyberattacks hit several group companies
