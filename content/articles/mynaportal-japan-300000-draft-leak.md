---
title: "Japan: data of 300,000 people leaks from Mynaportal, and most of it is applications that were never submitted"
date: "2026-12-28"
category: "Data Leaks"
slug: "mynaportal-japan-300000-draft-leak"
summary: "Japan's Digital Agency announced on 25 December that the data of about 300,000 people may have leaked from the government's Mynaportal, after unauthorised access to the online application system and to the one-stop service for setting up companies."
cover: "/assets/covers/mynaportal-japan-300000-draft-leak.webp"
tags: ["Tech News", "Data Leaks"]
---

The detail worth pausing on is where the leaked data came from. The agency says what may have leaked is part of the application data for local government services and for company incorporation, specifically "when the application was suspended without being completed". In other words, data people entered and then walked away from, closed the page on, or never finished at the last step, stayed stored on the server, and the unauthorised party reached it.

The figures the agency published: about 300,000 names and addresses, the My Number national ID of about 9,000 people, and a bank account number for about 11,000, with email addresses and phone numbers still being counted. It said information such as deposit amounts did not leak, and that accounts used to receive public money were not affected.

It matters to read those numbers in context: about 87 million people are registered in the system, according to Agence France-Presse quoting Digital Transformation Minister Toshiharu Furukawa, so those affected are a small share of a large base. That does not make the incident smaller, but it shows the harm is not in the volume; it is in the kind of field: a national ID number and a bank account in a file that was never completed.

The technical precondition here is not an obscure vulnerability but a design decision. The system keeps the application draft on the server so the user can come back to it, which is a feature in itself. The problem is that the draft holds sensitive fields, the national ID number and the bank account number, and that how long it is kept is tied neither to its owner's wishes nor to any real need. An attacker does not have to break into the central database if old open paths carry the same copies.

What was not hit is the reassuring part of the statement: the portal itself, the health insurance card system and the tax and pension information system were not breached according to the agency, and the network separation between the application system and those systems appears in the diagram it published. That means the segmented design limited the spread, and what broke was the front layer and the applications.

So who is actually exposed? Three kinds. The applicant who never finished: their data is stored without their knowledge, and they may not know they are affected because in their view no application was ever filed. The applicant who completed: their data is in the main system, and the risk is lower as long as protection there holds. And the local authority receiving the applications: the data was collected in its name, and the damage shows in public trust in its services, not only in its systems.

One practical step for anyone affected: the leaked data does not allow tax or pension records to be pulled with the ID number alone, according to the agency, but it does allow convincing email that impersonates the agency. The agency said plainly that it does not ask for passwords or card details by email or phone, and that sentence alone is what a person should remember when a call arrives asking them to "update their details".

The decision a manager of a digital government service needs can be put in five points. First: do we keep sensitive fields in application drafts, or collect them only at the last step once the application is complete, because a field that is not stored cannot leak. Second: do we have a deletion period for abandoned drafts, 24 hours or seven days, or do they stay forever. Third: is the front-end path isolated from the sensitive databases, or is one query enough to reach them. Fourth: do we monitor anomalies in applications, because multiple errors in a single day were a signal available before the breach was discovered. Fifth: do we notify those actually affected, and those who do not know they are affected, because notification here includes someone who believes they never filed anything.

One dimension of this concerns the Arab region more than Japan: many Arab governments have moved services onto unified portals in recent years, many of those portals keep application drafts, and many collect the ID number at the first step before checking whether the application is even eligible. The question Mynaportal raises is: do we know how many abandoned drafts holding ID numbers sit on our servers right now, and who can reach them.

And we should say what the statement does not: the agency has not said how the attacker got in, who they were, or whether this was a known vulnerability or stolen credentials. The statement cites an ongoing investigation and a promise of updates, and gives no final number for those affected. What is established is that services have been down since 19 December, that the admission came six days after the shutdown, and that the published figures are preliminary.

The lesson beyond Japan: the worst part of a leak is not what was stolen but what was kept for no reason. An application that was never submitted is not a government record, and should not be treated as one.
