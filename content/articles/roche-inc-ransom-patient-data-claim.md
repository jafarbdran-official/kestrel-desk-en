---
title: "Switzerland's Roche investigates Inception's claim to have stolen data on about 2.9 million patients, as the listing disappears from the leak site"
date: "2026-12-10"
category: "Tech News"
slug: "roche-inc-ransom-patient-data-claim"
summary: "Swiss pharmaceutical company Roche said it is investigating claims by an extortion group known as Inception that it stole a large cache of company data including millions of patient records, and that it has activated incident response protocols with internal experts and outside specialists."
cover: "/assets/covers/roche-inc-ransom-patient-data-claim.webp"
tags: ["Tech News"]
---
Swiss pharmaceutical company Roche said it is investigating claims by an extortion group known as Inception that it stole a large cache of company data including millions of patient records, and that it has activated incident response protocols with internal experts and outside specialists. Company spokesperson Karsten Kleine told news outlets that Roche is aware of "reports" concerning a potential cyber incident, that it is actively investigating, and that it will provide further information "as appropriate and in accordance with applicable requirements".

According to Cybersecurity Dive and BreachNews, the group added "F. Hoffmann-La Roche AG" to its leak site on the evening of 2 December, in a batch that also included Delta Air Lines, Hilton, Vail Resorts and Texas Roadhouse. The group says it holds 169 gigabytes across 406,147 files, and that the data identifies 3,061,816 unique people, about 2,889,464 of whom it describes as patients and the remaining roughly 172,352 as healthcare professionals, employees, caregivers and partners. It adds that the collection holds 3,534,580 total person records, including more than 300,000 rows with no name attached.

### What the listing does not say

The listing does not identify the patients' countries, the programmes or the business units the records came from, and it does not describe what fields the patient records contain. That is a material gap, because the difference between a name and an email address and a full medical record is the difference between a nuisance and a disaster. Roche said it has not confirmed that any data was taken and has not said which systems, if any, were affected. The group set a deadline of 4 December, and by midday that day the Roche listing had disappeared from the site, according to BreachNews, with no public explanation.

Roche also said it continues to "safeguard the supply of our medicines and diagnostics with patient safety as our top priority". That sentence is not a formality: in a pharmaceutical company, stressing continuity of supply means the incident has not reached production or distribution systems, or that the company wants to reassure hospitals before it knows the full extent.

### Who Inception is

Researchers at Okta say Inception is linked to a threat cluster previously tracked as O-UNC-053, that it specialises in data theft and extortion and relies on social engineering including voice phishing, and that it was previously aligned with ShinyHunters. Cybersecurity Dive describes the group as financially motivated.

That link matters because it sets the expected method: a group that relies on a convincing phone call or message more than on exploiting a complex vulnerability. If that is the route, the first question in the investigation is not about the firewall but about the person who answered the call.

These are general recommendations from me: anyone dealing with pharmaceutical and healthcare companies should not base a decision on a leak-site listing, since such listings are sometimes used as pressure rather than proof. Waiting for official confirmation is the right position. As for employees, any call asking them to install software or grant remote access should be refused and verified again through a known internal channel.

### How to read extortion claims

The pattern in these incidents is for the group to publish a small sample to prove seriousness, set a deadline, then either disappear or publish. Serious verification comes not from the number of gigabytes or files, both of which can be inflated or duplicated, but from matching a sample against real records, which companies usually do quietly before any disclosure. Silence from a company therefore does not necessarily mean there was no breach, just as a listing does not necessarily mean the data is real.

One detail worth noting is that the listing appeared in a single batch spanning entirely different sectors, from airlines to hotels to restaurants, a pattern closer to an organised campaign hitting many companies with one method than a targeted attack on a drugmaker.

### My view

This is my personal opinion. The story here is not "the Roche breach" yet, but "the Roche breach claim", and the difference between the two is everything. The company behaved correctly by saying it is investigating, neither denying nor confirming, but the notable absence is one that recurs in every incident of this kind: nobody says whether the listing disappeared because the company paid, because the group withdrew it, or because negotiations began. A listing vanishing after a deadline usually signals negotiation, but it is not proof.

The wider meaning concerns patient data specifically: a global drugmaker does not normally hold clinical patient records, but rather trial data and information about patients in particular programmes. If the claimed size is accurate, the question is which programme and which country, and nobody has answered it. I am not pre-empting the result, but I note that the most dangerous part of this kind of incident is that a company may not know exactly what a supplier or partner is holding.
