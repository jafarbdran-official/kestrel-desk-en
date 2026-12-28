---
title: "Nestlé Investigates a Cyberattack Claimed by Two Extortion Groups: About 987,000 Directory Records and an $80 Million Ransom Demand"
date: "2026-12-08"
category: "Tech News"
slug: "nestle-cyberattack-two-groups-claim"
summary: "Swiss food and beverage company Nestlé says it is investigating \"indications of a cybersecurity incident\" after two online extortion groups claimed they breached its systems and stole data. BleepingComputer and SecurityWeek reported on December 8 that the company has not confirmed that any data was stolen and has not said how the incident happened."
cover: "/assets/covers/nestle-cyberattack-two-groups-claim.webp"
tags: ["Tech News"]
---
Swiss food and beverage company Nestlé says it is investigating "indications of a cybersecurity incident" after two online extortion groups claimed they breached its systems and stole data. BleepingComputer and SecurityWeek reported on December 8 that the company has not confirmed that any data was stolen and has not said how the incident happened. Everything below that comes from the two groups is a claim the company has not confirmed.

### What the company said

A Nestlé spokesperson told BleepingComputer: "Nestlé is currently investigating indications of a cybersecurity incident. We have engaged third-party cybersecurity experts to work along with our teams to assess its nature and scope." He added: "At this stage, we have not identified any impact on our operations, which continue as normal." SecurityWeek quotes the company as saying it will take appropriate steps as the investigation progresses.

### The first group: Emperador

On the evening of Sunday, December 6, a group calling itself Emperador listed the company on its extortion site, published 218.4 KB of what it said was stolen data, and demanded an $80 million ransom. The group claims it stole 51 GB in about 360,000 files, including Microsoft Entra ID (formerly Azure Active Directory) records, employee ID photos, payment logs, financial information, customer personal information and SAP job data. SecurityWeek adds that the group wants payment in Bitcoin or Monero and gives the company until December 26 before leaking the data, and that it speaks of more than 138,000 ID photos and data on social benefits and the NestPay payment system.

### The second group: The Cabal

On Monday, another group known as The Cabal also claimed to have breached Nestlé, and published a 62 MB compressed archive that it says holds 987,400 records from the company's Entra ID directory. According to BleepingComputer, Emperador gave a nearly identical figure of 987,909 records.

The site says it reviewed samples of data from both groups and confirmed that they contain matching Entra ID user records, with identical account identifiers, names, email addresses, job titles and departments, covering both internal employee accounts and external guest accounts. The Cabal's set has extra information such as office locations, phone numbers, company names and account status. Emperador also published internal logs dated October 8, 2026 that appear to come from the NestPay payment processing infrastructure, but BleepingComputer says the logs it reviewed contain no customer personal data or card numbers. Both groups threatened to release more data.

SecurityWeek adds that a French site, Cyberattaque, obtained a sample from Emperador and confirmed the presence of Microsoft accounts for Nestlé employees and guests, personal information, identifiers, and mentions of Amazon Web Services, internal services and the payment provider Adyen.

### Are the two groups connected?

BleepingComputer says the matching records and near-identical counts suggest the data came from the same source, but it is unclear whether the groups are connected, got the data from a common third party, or breached Nestlé independently. SecurityWeek suggests they either share an initial access broker, have overlapping affiliates, or one is republishing the other's data. Those are the outlets' estimates, not confirmed facts.

According to BleepingComputer, The Cabal is a relatively new data-theft extortion group that claimed an AI-assisted breach of DoorDash last week and published a sample of 6.9 million consumer records. Have I Been Pwned later analyzed a larger dataset allegedly stolen in that breach and found about 274 million unique email addresses.

### What to watch for

These are general recommendations from me. Directory records with names, emails, job titles and departments suit targeted phishing against the company's staff and suppliers, so fake messages posing as HR or IT support are likely to rise. Guests and partners who hold guest accounts at Nestlé should be wary of any message asking for a password or login code, and should open systems only through official links.

### My view

This is my personal opinion. What stands out is not the number but the match between two different groups on the same directory records, which suggests the data is passing through more than one party before it is published. The $80 million demand is an opening extortion figure and says nothing about the real damage. Nestlé has not confirmed that anything was stolen, and what the groups published may be entirely a user directory, not manufacturing or payment systems. I am waiting for the company to say where the data came from before judging the size of the incident.
