---
title: "Equifax Australia: one lender's credentials opened the credit files of people who had never heard of it"
date: "2026-12-31T14:02:55+03:00"
category: "تسريبات البيانات"
slug: "equifax-australia-lender-credentials-credit-files"
summary: "Equifax Australia said an unauthorised third party used credentials assigned to one of its lending customers to access a number of individual credit files over a three-day period, that it has disabled that access and is working to understand how the credentials were used. The com"
cover: "/assets/covers/equifax-australia-lender-credentials-credit-files.webp"
tags: ["Equifax", "Australia", "credit file", "credentials", "identity theft", "loans", "credit ban"]
---

Equifax Australia said an unauthorised third party used credentials assigned to one of its lending customers to access a number of individual credit files over a three-day period, that it has disabled that access and is working to understand how the credentials were used. The company did not say how many files were accessed.

Pepper Money, an ASX-listed non-bank lender managing a loan book approaching 40 billion Australian dollars, said the credentials in question were its own, that it did not request those enquiries and has no known relationship with the people concerned, that no related loan applications have been received, that there is no evidence its systems or customer database were compromised, and that it is working with Equifax to understand the extent of the incident.

The Sydney Morning Herald reported that fraudsters impersonated the lender to obtain scores of credit files, and that the credentials used belonged to Pepper Money as a corporate customer of Equifax. The ABC said it was aware of at least ten people who had been notified that someone had tried to take out a 1,000 dollar loan in their name from the same lender, and that they were not its customers.

The technical precondition here is not a hacked server but a hijacked enquiry right. Equifax's business runs on automated queries sent by lenders using credentials the company issues, and each credential does not open one file but grants the right to ask about anyone whose details are presented. The unit of compromise is therefore not the file but the capability to query, which is what makes an incident of this kind more serious than its announced size.

The small number on the loan is not a detail. A thousand dollars normally passes automated checks without human review, which makes it suitable as a probe: the fraudster first needs to know that your file is clean enough to pass, and then needs to establish that your identity is usable. The enquiry at the credit bureau is therefore the first step in the theft, not a consequence of it.

Three days is a long enough window for the fraudster to stay hidden. A legitimate lender queries hundreds of files a day, so the attacker's queries do not stand out as anomalies unless they are matched against the loan applications they should correspond to. Anyone who does not compare the enquiry with the application sees nothing, and that is the gap the attacker used for three days.

So who is actually exposed? Not Pepper Money's customers, since the company says it received no applications. The exposed person is someone with no relationship to either company whose credit file was read because a fraudster could impersonate a lender. A credit file is not a single sheet: it carries your name and address, your address history, your licence number, your employers, everyone who has enquired about you over the years, and your repayment and default history. It is a complete description of a person who can be impersonated, not of a single transaction.

The practical problem is that notification arrives by ordinary post, to an address that may be old, as both companies said those affected will be notified by mail with a temporary block placed on their files. That means anyone who has moved will not know, anyone who does not open their post will not know, and the temporary block expires while the information stays with whoever read it.

The only measure that actually works is the one the individual can pull themselves: a credit ban, which stops any organisation from enquiring about them or opening a new account in their name until it is lifted. The ABC quoted a woman who said the ban she had placed on her file was what prevented a loan being taken out in her name. That is the difference between a measure that prevents harm and one that reports it after the fact.

The defender's decision has three layers. The first is at the bureau: corporate credentials should not be a master key but a query bound to a specific person's consent and a specific purpose, with detection of anomalous patterns, such as dozens of enquiries from one credential in a few hours with no matching loan applications. The second is at the lender: credentials are a secret like any other, needing rotation, two-factor authentication, restriction to known network addresses and a log showing who queried whom. The third is at whoever approves small loans: a thousand dollars should not pass on a credit check alone, because the check says the file is good, not that the applicant is the person who owns it.

Nor is the incident isolated in Australia. The ABC noted that more than fifty major companies had suffered attacks in the past month, including Woolworths and Australia Post. On the same day, CommSec, Commonwealth Bank's trading platform, told some customers with international trading accounts that their driving licences, passports and digital headshots had been stolen in a breach at an external identity verification service called AU10TIX. The pattern is the same: the layer that verifies identity is the one targeted, because it holds the key to everything behind it.

The lesson has to reach the Arab reader too, because the "lender checks on you" model is global. Your credit file is not a row in a database, it is permission to borrow in your name. Protecting it is not a matter of a stronger password but of making the query answerable: who asked, on whose behalf, and with whose consent. Until that becomes the standard, the step in your hands is to know where your file is held, and to know how to shut the door on enquiries about it.
