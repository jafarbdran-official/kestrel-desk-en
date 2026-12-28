---
title: "Japan's PAL CLOSET: About 9.6 Million Member Accounts Leaked From the 3COINS Online Store, Including Accounts of Members Who Had Cancelled"
date: "2026-12-08"
category: "Tech News"
slug: "pal-closet-3coins-data-breach"
summary: "PAL GROUP Holdings of Japan announced on December 8 that PAL CLOSET, the online store run by its subsidiary PAL that sells products of the group's brands including 3COINS, CIAOPANIC and salut!, suffered unauthorized access that leaked the information of about 9.6 million members."
cover: "/assets/covers/pal-closet-3coins-data-breach.webp"
tags: ["Tech News"]
---
PAL GROUP Holdings of Japan announced on December 8 that PAL CLOSET, the online store run by its subsidiary PAL that sells products of the group's brands including 3COINS, CIAOPANIC and salut!, suffered unauthorized access that leaked the information of about 9.6 million members. According to ASCII.jp, the figure is a count of accounts, includes data of members who had cancelled their membership, and includes about 4.08 million order records. The Japanese site ITmedia gives the same figure (about 9.6 million, of which about 4.08 million are order information).

### How the breach happened and the sequence

According to ITmedia, the unauthorized access was discovered on December 1. The company blocked access to the system concerned and analyzed the logs, and concluded that a third party exploited "a vulnerability that existed in part of the system" and took member information stored on the server. It isolated the compromised server, restricted outbound communication and took the store offline temporarily, then fixed the vulnerability, checked the security of the whole system and its links to outside systems, and reissued credentials used for those links. The site reopened on December 2 at 9:35 p.m. The company did not specify the type of vulnerability or identify the attacker.

### What data leaked

ITmedia and CyberSIXT list a long set of fields: member number, name, email address and password in hashed form; gender, date of birth, member rank and total purchases; member barcode, identification key, member token and external service IDs; recipients' names, phone numbers, postal codes and addresses; order data; and, for staff accounts, employee category and number. The company says credit card data is not involved because it does not hold it. It has not confirmed any misuse of the data so far, and says the scope and numbers may change as the investigation continues, according to CyberSIXT.

### Why a hashed password matters

Hashing a password means it is not stored as plain text but as the result of a one-way mathematical process. That makes it harder for an attacker to recover the password, but it does not stop large-scale guessing, especially for weak or reused passwords. That is why the company asked customers to change their password "as a precaution," and to change it on any other service where they used the same one. The sources do not say which hashing algorithm was used, so I cannot judge its strength.

### The practical risk to customers

The leaked personal data, meaning name, address, phone, email, date of birth and purchase history, is enough to build convincing scam messages. The group warns of messages, calls and texts impersonating it, delivery companies or online shops, and says it will never ask for passwords, card details or PINs by email or phone. The company is emailing those affected in turn, and reported to police, according to CyberSIXT.

### What users can do

These are my general recommendations. Change the store password and any account where you used the same one, and use a password manager to generate different passwords. Turn on two-step verification where available. Do not click links in "order confirmation" or "delivery problem" messages; open the store or the carrier from its official app instead. If you do not remember opening an account with the store, check the linked email messages, since the records include former members.

### What is not yet known

The sources I read do not state the type of vulnerability exploited, how long the attacker stayed inside the system, or whether the data has been published or offered for sale. They also do not say whether the numbers will change. Seven days passed between discovery on December 1 and the announcement of the record count on December 8, a period that may be needed to establish the scope of the leak, and the sources do not explain the delay. I therefore prefer to treat the 9.6 million figure as the result of the first announcement, not the final tally.

### My view

This is my personal opinion. I think the most important point is that the incident includes accounts of members who had cancelled. That means the company kept data on people who were no longer customers, which is a governance question worth asking: why is it kept and for how long? I credit the company for announcing numbers relatively quickly and explaining what leaked, but the phrase "a vulnerability in part of the system" is vague, and I am waiting for more detail. I hold back from stating the scale of the impact with certainty, since the company itself says the numbers may change.
