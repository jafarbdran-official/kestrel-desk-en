---
title: "Singapore: 1.1 million records went out through a survey app, and the discovery came four months later"
date: "2026-12-24"
category: "Tech News"
slug: "singapore-11-million-records-went-out"
summary: "NHG Health and Synapxe, the agency that runs Singapore's public healthcare IT, said in a joint statement on Thursday 24 December 2026 that the personal data of about 1.1 million people had been accessed without authorisation through the group's customer relationship management system."
cover: "/assets/covers/singapore-11-million-records-went-out.webp"
tags: ["Tech News"]
---
What was reached was names, contact details, national registration identity card numbers, ages and administrative codes indicating chronic diseases. Patient medical records, credit card details and banking information sit in separate systems and were not touched, the statement said.

The discovery did not come from inside the health system but from watching patterns. Unusual access was flagged on 22 December during a routine threat check, and analysis of historical logs then showed suspicious activity going back to August and September, with preliminary findings pointing to unauthorised access on three occasions in those two months.

The entry point was not a patient records portal but an internet-facing customer satisfaction survey application attached to the CRM system. Health Minister Ong Ye Kung said the breach into the CRM was made through that app, and that the app went live in June with no breaches detected since a routine security update in October.

The weakness involved a vendor service used to support customer experience surveys. The minister named NTT, Avanade, Microsoft, Sitecore and Vercel among the vendors involved. That spread is itself part of the problem: the more parties touching one application, the slower it becomes to establish who owns the flaw that was exploited.

In a technical detail that explains the gap between activity and discovery, the statement said the unauthorised access used a misused session key, which makes it harder to separate authorised from unauthorised access. To monitoring systems the session looked legitimate, because the session was legitimate; the only difference was who stood behind it.

The affected system is hosted in an external cloud environment and physically separated from critical healthcare systems and medical records, which is why medical records stayed outside the incident. Physical separation does not protect what the administrative layer collects: a name, a national identity number, an age and a chronic disease code, together, are enough to build a convincing phishing message or an impersonation attempt.

The minister said there is no evidence so far that data was altered, corrupted, downloaded or extracted, that no ransom demand had been received, and that the incident appeared to be another opportunistic attack using AI tools to exploit vulnerabilities. Initial checks showed no similar breaches in the CRM systems of SingHealth or NUHS.

The incident was reported to the Cyber Security Agency of Singapore and the Personal Data Protection Commission, a police report was lodged, the affected account was disabled and the survey application was taken offline. A day earlier Singapore raised its national cyber threat alert level to a heightened state of alert after a surge of incidents in recent months.

What the case shows is not that a hospital was weak. It is that the layer which collects patient data for administrative purposes and satisfaction surveys is the least protected and the most cumulative. The medical record sits behind a wall; the survey app faces the internet; the same data meets in the middle. The statement has not yet answered who carries the four months between August and 22 December.

Read more: Three million notices: the breach did not come through the hospital's system alone, and the victims are not only patients · One employee copied data on 2.76 million patients: the incident no firewall stops · Egypt arrests both ends of the market: the one selling subscriber data and the one selling the tools to steal it
