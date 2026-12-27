---
title: "Rogers of Canada: what leaked was not cards or passwords, but the fields that build a convincing call"
date: "2026-12-27"
category: "Data Leaks"
slug: "rogers-internal-system-customer-data"
summary: "Rogers Communications of Canada said on Saturday 26 December that it had identified a cybersecurity incident affecting some of its internet and television customers, and that a third party gained unauthorised access to an internal system used by employees serving customers in Ontario, New Brunswick and Newfoundland and Labrador, as Reuters reported from the company and as CBC reported from a state"
cover: "/assets/covers/rogers-internal-system-customer-data.webp"
tags: ["Rogers", "Canada", "telecom", "internal systems", "identity fraud", "customer data"]
---

Rogers Communications of Canada said on Saturday 26 December that it had identified a cybersecurity incident affecting some of its internet and television customers, and that a third party gained unauthorised access to an internal system used by employees serving customers in Ontario, New Brunswick and Newfoundland and Labrador, as Reuters reported from the company and as CBC reported from a statement by spokesperson Sarah Schmidt.

Schmidt said the third party potentially accessed names, addresses, emails, phone numbers and account numbers, and that the incident did not include financial information such as credit card numbers, dates of birth or passwords. The company said it identified the incident on 20 December through "proactive monitoring", immediately secured the platform, started an investigation, engaged law enforcement, is notifying anyone potentially affected, and advised customers not to click suspicious links or give sensitive information in response to unsolicited requests.

CBC reported that the incident comes amid a rising wave of attacks on companies, and that meal-kit company HelloFresh said on Friday that unauthorised actors used artificial intelligence to gain access to some customer information across its brands, that the information may include names, mailing and billing addresses, emails, phone numbers and order information, and that the company discovered the breach on Monday and is investigating.

The part worth stopping at is not the list of what was not taken but the list of what was. The company reassured that cards, dates of birth and passwords are intact, which is true and matters, but it answers the customer's question rather than the attacker's. The fields that left, name, address, email, phone and account number, are exactly the material from which a call or a message is built that makes a person trust it: this is the company, we have your account, we are confirming your address.

The difference between the two cases is a difference in the kind of harm. A stolen card means a financial loss that can mostly be reversed, while a name, an address and an account number mean impersonation that runs for months: a change of address to redirect mail, a request for a replacement SIM, or a call to the service desk where the caller looks like the account holder because he knows what the employee knows.

The technical precondition here is not a flaw in a public application but in an internal system used by staff. That kind of system usually holds more data than any public site, because it was built to work rather than to publish: an employee opens it to see a whole customer account, it stays open on a desk machine or a shared browser, and it does not get the security review the public front end gets, because it is "internal" and nobody sees it. The incident is a reminder that internal is a network description, not a security one.

Who is actually exposed? The internet or television customer in the three named provinces, most likely the one who dealt with an employee using that system, meaning whoever called support or was asked to update their details. Who thinks they are exposed and is not? The mobile subscriber in Toronto or Vancouver who read the news and assumed every Rogers customer in Canada is in scope, when the statement names services and a geography. The company has not published the number affected or the period during which the system was open, and that is a large difference between a statement and a count.

What is worth noting is that the company found the incident through proactive monitoring, meaning it did not learn from a customer complaint or from published data but from spotting unusual behaviour. That is the difference between an organisation that knows it is a target and one waiting for a newspaper to tell it.

The decision an IT official at an Arab company with an internal customer service system should take comes down to four points. First, limit what the system shows an employee: not every agent needs the full account number or the full address, and cutting here cuts the effect of any later breach. Second, log every lookup and tie it to the employee and the time, because the real question after an incident is who looked at which account and when, and most organisations cannot answer. Third, separate internal systems from the ordinary office network behind conditional access, because the employee opening the system from a cafe or a shared laptop opens a hole that appears in no report. Fourth, prepare the customer notice in advance, because a company writing it on the day of the incident writes what reassures itself, not what the customer needs.

What the customer does in the coming weeks is clearer than any technical advice: be wary of a message or call that names him, his address and his account number, confirm nothing to a party that contacted him, call the company on the number printed on the bill rather than the one in the message, and ask for an alert on any change to account details.

What we do not know yet: how many are affected, how long the unauthorised access lasted, whether a copy of the data left or the third party only looked, and who the third party is. The company says the investigation continues.
