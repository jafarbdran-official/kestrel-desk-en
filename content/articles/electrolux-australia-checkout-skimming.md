---
title: "Electrolux: a malicious script ran for three and a half months, and the company found it on Christmas Day"
date: "2026-12-27"
category: "Data Leaks"
slug: "electrolux-australia-checkout-skimming"
summary: "Swedish home appliance maker Electrolux said on Sunday 27 December that around 18,000 customers may be affected by a cyberattack that stole their data including credit card details from five of its Australian online stores, as Reuters reported and as the Australian Associated Press carried."
cover: "/assets/covers/electrolux-australia-checkout-skimming.webp"
tags: ["Tech News", "Data Leaks"]
---

The company said in a statement that it was investigating an incident "involving a malicious script" placed without authorisation "using access held by one of our third-party suppliers", that the script redirected customers to an unauthorised form asking for name, email and postal address, phone number and credit card details, and that data may "have been fraudulently collected by the malicious third party" between 1 September and 25 December.

The company said it resolved the issue, which mostly affected stores selling spare parts and accessories, on Saturday, that the sites have been operating since then including checkout and payment, that additional security measures were put in place and monitoring increased, that it will begin contacting customers who may be affected as soon as it has clarity on their contact details, and advised them to check card statements and contact their banks about any suspicious transaction.

The most important number in the story is not 18,000 but the duration: 1 September to 25 December. The script ran for about three and a half months, through a full shopping season, and was found only on Christmas Day, a day when teams work with fewer people. That leads to the question any official should ask: what was watching the checkout all that time?

The technical precondition here is not a flaw in the store software but in a supplier relationship. The statement says the script was placed using access held by a supplier company, meaning the door was not broken from outside but opened from inside the supply chain. That kind of access does not appear in logs of foreign logins, because it is a legitimate login with a legitimate account, and it does not appear in a firewall check, because it is not an attack on the firewall. It appears only if someone is watching what loads on the payment page, not who enters the network.

What makes the case more serious than its size is that the script did not steal a database, it intercepted what the customer typed at that moment. The difference matters: a database is stolen once and the door closed, while a fake form keeps working as long as someone types into it, collecting card after card.

Who is actually exposed? Whoever bought from one of the five stores and paid by card in that period, most likely a customer looking for a spare part for an old appliance, someone who reaches the store through a search rather than marketing, who may never have bought from the company before and will not return. Who thinks they are exposed and is not? Anyone who bought an Electrolux appliance from another retailer, and anyone who read "Electrolux" and assumed the whole global company was affected, when the statement concerns the Australian stores and the spare parts service.

What deserves note is that the incident sits in a connected Australian wave: Reuters reported that Kmart and Aldi disclosed separate attacks in the same week, that the home affairs department was hit on several online services, and that Woolworths suffered attacks earlier in December that disrupted distribution and stores and forced it to shut its online service. A company that treats an incident like this as a one-off misses the point that attackers are trying the same script on many sites at once.

The decision an official at an Arab online store should take comes down to four points. First, monitor what loads on the checkout page itself, not only who enters the network, because this kind of attack works from inside the page. Second, limit supplier access to the minimum and revoke it when the work ends, because an old supplier account still active is an open door under a legitimate name. Third, review every change to the checkout page automatically against a reference copy, because a script that redirects to another form is a change that can be detected if someone compares. Fourth, test checkout from outside regularly, meaning buy as a customer does and watch where the data goes, because an internal test does not see what the browser sees. Add a contract clause with every supplier: who holds access, to which part, when it is revoked, and who bears the cost of an incident if their access is used, because a company that does not know who opens its door cannot close it.

For the customer, the concrete steps are: review card statements for the last four months for a transaction he does not recognise, tell the bank immediately, request a replacement card if he paid at one of these stores in that period, and be wary of a message citing details of an old order, because whoever collected the card collected the name, address and phone with it.

What we do not know yet: how many of the 18,000 actually paid, whether the data was published or remains with the attacker, which supplier's access was used, and whether that supplier has been told its account was used. The company says the investigation continues.
