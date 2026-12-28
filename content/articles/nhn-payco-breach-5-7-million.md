---
title: "South Korea's NHN Payco Confirms a Breach Affecting About 5.7 Million Users and 360,000 Merchants: Encrypted Data, and Keys Not Leaked, the Company Says"
date: "2026-12-08"
category: "Tech News"
slug: "nhn-payco-breach-5-7-million"
summary: "NHN Payco, the South Korean digital wallet company owned by the NHN group, said on Tuesday, December 8, that a cyberattack led to the leak of personal information of about 5.7 million individual users and about 360,000 affiliated merchants. According to Yonhap, the breach was caused by malware installed by an unauthorized party."
cover: "/assets/covers/nhn-payco-breach-5-7-million.webp"
tags: ["Tech News"]
---
NHN Payco, the South Korean digital wallet company owned by the NHN group, said on Tuesday, December 8, that a cyberattack led to the leak of personal information of about 5.7 million individual users and about 360,000 affiliated merchants. According to Yonhap, the breach was caused by malware installed by an unauthorized party. This is the second Korean incident tied to the NHN name this week, after the breach of NHN Cloud's Gwangju data center, but nothing in the sources links the two, and I do not claim a link.

### What data was affected

The data varies from user to user. According to Yonhap it included names, addresses, phone numbers, account numbers and nationalities, and for some users resident registration numbers and ID photos. ChosunBiz listed names, mobile numbers, account numbers and resident registration numbers for some members.

The newspaper MK (Maeil Business) gave a detail taken from the company's notice to customers: in a check its reporter ran on his own account, eight kinds of information showed as exposed, four of them without encryption (nationality, gender, date of birth and linkage information, CI) and four in encrypted form (name, home address, mobile number and bank account number). That is one case and should not be generalized, but it shows the notice tells each user what applies to them.

### What the company says about encryption and what was not leaked

The company said the main information was leaked "in an encrypted state" and that the decryption keys were not leaked externally. It added that the initial investigation found no leak of Payco login IDs and passwords, payment passwords or card information. "Encrypted" does not mean absolute safety: protection depends on guarding the keys and on the strength of the algorithm. The company said the keys were not leaked, but that is its own statement, not checked by an independent party, and the investigation is continuing.

### The attack path and differences in the sources' dates

According to the company's notice as relayed by MK, information stored on its servers was exposed in an external attack on an infrastructure service it uses, and the attack ran from 2 p.m. until around 6 p.m. on December 5. Yonhap says the incident was detected on Sunday, December 6. These do not necessarily conflict, since the time of an attack differs from the time of its discovery. There is also a difference in numbers: Yonhap and ChosunBiz speak of 5.7 million individuals and 360,000 merchants, while MK's headline speaks of 6.06 million members, roughly the sum of the two groups.

### What the company did

It said it cut the connection to the compromised server immediately, isolated the servers used in the attack, revoked the leaked access rights, removed the malware and patched vulnerabilities, and strengthened login authentication and abnormal transaction monitoring. It reported to the financial supervisor and the Personal Information Protection Commission, notified those affected individually, and opened a dedicated help center. MK explained that those harmed may seek damages or statutory damages under the Personal Information Protection Act and may apply for mediation with the Personal Information Dispute Mediation Committee.

### What users can do

These are my general recommendations. Payco users should check the company's notice to see what applies to them. They should expect messages and calls that use their data to pretend to come from the company, a bank or an investigative agency, as the company itself warned. They should not give anyone a code or number over the phone, should review their account statement for top-ups or transfers they did not make, and should turn on an identity theft prevention service if one exists in their country. Affiliated merchants should review the bank account details linked to the service.

### My view

This is my personal opinion. I think what sets this incident apart is not only the scale but the nature of the data, since resident registration numbers and identity-linked information are hard to change, unlike a password. I credit the company for speaking plainly about the numbers, and I do not think it right to judge it before the investigation reports. But what is said about "encryption" deserves patience: "encrypted and the keys not leaked" is reassuring if true, and it should not replace independent verification. I am waiting for what regulators reveal about the attack path and the infrastructure that was targeted.
