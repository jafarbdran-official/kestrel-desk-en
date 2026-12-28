---
title: "Jordan: a ransomware group claims 38GB from ATICO-Fakhreldin Group, and the company has said nothing"
date: "2026-12-28"
category: "Ransomware"
slug: "atico-fakhreldin-interlock-jordan"
summary: "The Interlock group announced on 23 December that it had breached Jordan's ATICO-Fakhreldin Group and taken more than 38 gigabytes of its data, and posted the claim on its own leak site. Two Jordanian outlets, Khaberni and Klyoum, carried the story on 26 December, described the target as a well-known Jordanian restaurant group, and quoted the tracking platform Ransomware.live as saying the group tried to negotiate…"
cover: "/assets/covers/atico-fakhreldin-interlock-jordan.webp"
tags: ["Tech News", "Ransomware"]
---

As of 28 December we have found no official statement from the company confirming or denying the incident, and no statement from any Jordanian authority. That means everything known about the incident so far is the attackers' claim, with independent tracking platforms confirming the name did appear on the leak site, and no confirmation from the victim.

The group is well known in the Jordanian market for its restaurant and food business, which is precisely the kind of operation that holds the most customer data, because loyalty programmes, delivery and online payment collect a name, a number, an address and an order history, and then keep them for years because the account is still open.

What the attackers claim is specific: backups from laptops, financial files, databases, employee, customer and supplier records, and designs. The Jordanian reports put the volume at 38 gigabytes, a figure that comes from the group's own claim and has not been independently verified.

It is worth knowing who Interlock is before taking its word at face value. Ransomware.live describes it as a group that appeared in September 2024, works by double extortion, meaning theft followed by the threat of publication, and has 169 recorded victims, mostly in education, then manufacturing, then healthcare, with 76 percent of them in the United States. One figure deserves attention: the average gap between attack and public claim in its cases is 57.4 days, about two months. In similar cases that means the intrusion precedes the announcement by weeks, and the target has lived through those weeks before it knew, or before it said it knew.

The technical precondition is not mysterious. Modern ransomware crews do not start from nothing: they buy initial access, or use credentials stolen by infostealer malware, and the same platform notes that 39.1 percent of Interlock's victims that had a registered domain had infostealer exposure. Once inside, the crew moves to one place: the backups. Laptop backups in particular are the most dangerous item in the file, because they usually hold the mail archive, saved browser data and stored passwords, which are the keys to everything else.

Who is actually exposed in an incident like this? Four groups, with different harm. The customer: name, phone number, address, order history, enough for convincing phishing that uses real details. The employee: identity documents, salary, bank account, the most damaging thing to publish because it cannot be changed. The supplier: contracts, prices, volumes, which turns the incident into a commercial problem for a third party that was never breached. And the partner or franchisee, whose data sits in the parent group's systems without their knowledge.

The decision a manager at the target company needs is not only whether to pay, because this company chose not to. The real decision starts at five points. First, are the backups intact and isolated from the network, or did the crew reach them too, which is the difference between recovery in days and two weeks of manual work. Second, do we treat every password stored on the stolen machines as burned and change them, including mail accounts, domain control panels and payment dashboards. Third, do we tell employees and customers with specifics, or stay silent and let them find out later, and silence here is worse than admission because it makes every later email suspect. Fourth, do we review what we shared with suppliers and branches, because a leak does not stay inside one company. Fifth, do we report to Jordan's National Cyber Security Centre and preserve incident records, because an investigation later needs evidence that was not wiped in the first day.

There is a sixth decision, about timing: after publication on the dark web, the second extortion begins, and this time it goes straight to individuals. Ransomware crews email customers themselves with the line that their data has leaked and a small sum demanded, and those messages look convincing because they carry real details from the leak. A customer who does not know their company had an incident is the easiest victim.

And we should say plainly what we do not know: no statement from ATICO-Fakhreldin, no independent confirmation of the volume or the type of data, no figure for how many people are affected, and nothing on when the intrusion began. The Jordanian reports that carried the story rest on the same source and on the tracking platform, not on independent verification with the company. That does not mean the incident did not happen; it means the correct label today is "a claim recorded on a leak site", and it becomes "a confirmed incident" on the day a statement or an official report appears.

The practical lesson for any company in the region is not about this company alone: a backup administered from the same network is not a backup, data kept on employees' laptops is not the company's data alone, and silence after a leak is not reputation protection but a postponement of the damage.
