---
title: "One breach, a whole country: how the KARTE intrusion exposed the data of tens of millions at ZOZO, WOWOW, JINS and major banks"
date: "2026-12-09"
category: "Tech News"
slug: "japan-plaid-cartier-supply-chain-breach"
summary: "The story began at dawn on 13 November, when the Japanese company PLAID detected unauthorised access to its marketing platform KARTE and shut the entire service for emergency maintenance. Four weeks later the incident has become one of Japan's largest data exposures, not because one company was breached, but because hundreds of companies were storing their customer data on the same platform."
cover: "/assets/covers/japan-plaid-cartier-supply-chain-breach.webp"
tags: ["Tech News"]
---
According to a BreachNews report that has tracked the incident from the start, PLAID said in its 16 November notice that a third party exploited a vulnerability on one of its servers early that Friday, stole credentials used to reach systems and databases, read data out, and then used the stolen credentials to take over accounts on the platform and reach its management console. The company said it detected the intrusion at 8:59 a.m. Japan time, disabled the stolen credentials, began stopping servers at around 2:27 p.m. and finished containment at around 3:23 p.m.

### What PLAID has acknowledged

The company confirmed the leak of 79,249 email addresses registered as KARTE accounts, and of authentication secrets used to connect KARTE to outside services, such as secret keys and access tokens. More importantly, some of the customer data that client companies imported into the platform also leaked, and that data may include personal information because each client chooses which fields to send.

In the findings of its investigation published on 20 November, PLAID said data loaded by client companies leaked for 570 companies, keys or passwords used to connect KARTE to outside services leaked for 754 companies, user behaviour data such as page views and clicks leaked for 487 companies, and temporary cached data may have leaked for an estimated 409 companies. It also disclosed that the data included companies whose contracts had ended, whose data should have been deleted under its terms but was kept because of failures in manual operations and management. Contact details for 45,816 people from PLAID's own sales and support work also leaked.

The company said it notified affected clients, reported the matter to Japan's Personal Information Protection Commission and consulted the police, and that it is targeting a phased restart of KARTE in mid-January 2027 after rebuilding its systems.

### The client tally

Eyewear retailer JINS said in its 17 November notice that about 18.29 million member accounts may have been affected, describing that figure as its registered-account total, and that the data includes member ID, email address, surname, date of birth, age, gender, postal code and prefecture, without passwords or card details.

Sumitomo Mitsui Banking Corporation said data on up to about 14 million customers may have leaked, but that it covers dates of birth, age bands, gender, whether a phone number is registered and flags used to decide which notices customers see, and is not linked to names, so no individual can be identified from it. Raksul reported about 4.19 million accounts, TV Tokyo up to 628,212 email addresses, and MUFG Bank about 50,000 converted customer management numbers.

### ZOZO and WOWOW on 9 December

In its second notice published on 9 December, ZOZO said data on about 15.24 million ZOZOTOWN customers is now in scope, up from about 15.18 million in its first notice of 20 November, after PLAID found about 63,000 more customers on 3 December. It said the records of the newly identified group contain only an internal member ID, without age, gender, postal code, display name, email or phone. For about 47,000 customers the data also includes display name, email and phone, according to the first notice.

ZOZO added that about 13.93 million records on its WEAR platform and about 24,000 brand representatives at the store were in scope, and that KARTE account data for 673 of its employees leaked, including company name, name, email address, phone number and two-factor authentication data, which cannot be used to log in on its own and will be invalidated by PLAID before the service restarts. It said it has found no secondary harm so far and contacted the newly affected customers individually on 9 December.

WOWOW said in its second report on 9 December that 5,312,081 records may have leaked, that the data includes dates of birth, gender and an internal management ID, and that it has confirmed the email addresses and postal codes it flagged on 17 November are not in scope. It added that card details, bank account information and passwords were outside the scope from the beginning, and that it has found no misuse linked to the incident.

### My view

This is my personal opinion. The incident is a lesson in the risk of concentration on one vendor: a mid-sized marketing company, because it held copies of the customer databases of hundreds of companies, became a single point where everyone lost control at the same time. The most painful detail is the data of companies whose contracts had ended, because a deletion that is supposed to be automatic was in part manual.

The practical lesson for anyone working at a company that uses marketing or analytics tools: ask which fields we send the vendor, why we send a name and email when an internal number would do, who deletes the data when the contract ends, and how we verify it. These are general recommendations from me, not an assessment of any particular company.
