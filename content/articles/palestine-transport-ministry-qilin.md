---
title: "Palestine's Transport Ministry: a gang claims, a ministry denies, and between them an exposed attack surface"
date: "2026-12-27"
category: "Ransomware"
slug: "palestine-transport-ministry-qilin"
summary: "The Qilin ransomware group claimed responsibility for breaching the systems of the Palestinian Ministry of Transportation and listed the ministry and its domain mot.gov.ps on its dark web leak site on 2 December, according to the record of the ransomware.live tracking platform and a report published by Raya citing Sada News."
cover: "/assets/covers/palestine-transport-ministry-qilin.webp"
tags: ["Palestine", "Ministry of Transportation", "Qilin", "ransomware", "citizens' data", "attack surface"]
---

The Qilin ransomware group claimed responsibility for breaching the systems of the Palestinian Ministry of Transportation and listed the ministry and its domain mot.gov.ps on its dark web leak site on 2 December, according to the record of the ransomware.live tracking platform and a report published by Raya citing Sada News.

The Raya report said threat-monitoring accounts indicated on 15 December that the group had announced the release of the stolen data after its deadline passed without a response, and that social platforms circulated claims of a leak of a million records of Palestinian citizens including full four-part names in Arabic, English and Hebrew, identity numbers, dates of birth, age, gender, blood type, mothers' names, home addresses, phone numbers, driving licence and vehicle details, and the last payments made to the ministry.

The site quoted an informed source denying that the breach reached citizens' data while confirming the breach itself, saying the ministry had been "hardened", that a damage assessment was under way, and that a statement would follow. That double denial, a breach that happened and data that was not touched, is the most important thing in the incident, because it leaves the central question hanging: which data exactly was on that system.

The more important part of the platform's record is not the claim but what it found on the attack surface: signs of infostealer malware on staff machines, an Outlook Web Access login portal exposed to the internet, and a list of weak passwords among employees and users. Those three together describe a possible way in that needs no zero-day: an infected employee machine hands over credentials, an exposed mail portal accepts them, and an account with no second factor lets them through.

Here the difference appears between what the ministry knows and what the attacker knows. After the incident the institution asks whether citizens' data was stolen. Before it, the attacker asks who can reach their mail from outside the network, on which device they work, and whether their password alone is enough. An institution that does not answer the second question in advance will answer the first too late, and in the form of "nothing was touched", which nobody can confirm or deny.

Who is actually exposed? If the claim holds, everyone who dealt electronically with the ministry's services: driving licences, vehicle registration, fees and payments. Who is exposed whatever the claim's truth? Employees whose credentials were stolen from their machines, because those credentials now sit with another party and will work later in another attack or in impersonation. Who thinks they are exposed and is not? Any Palestinian who read "a million records" and assumed every resident of the West Bank and Gaza is on the list, when neither the ministry nor the group has confirmed that number with documents anyone can examine.

What makes this kind of incident harder than others is that the victim is a government body, meaning the party holding the truth is the party that speaks last. A group posting on a leak site wants one thing: its name read. The citizen wants something else: to know whether his identity number, birth date and address are now somewhere else, and what to do about it today.

The decision an IT official at an Arab government body should take after an incident like this comes down to four points. First, close legacy login portals to the internet or force a second factor on them, because an exposed mail portal is the easiest door in any institution. Second, manage passwords at the institution's level rather than the employee's, and disable unused accounts, because a list of weak passwords is a management problem, not an awareness problem. Third, detect infection on staff devices, because infostealers do not show up in server logs, they show up on the machine, and an institution that does not watch its devices does not know its credentials are for sale. Fourth, a disclosure text written in advance that fixes what is said in the first 24 hours, who signs it, and how a figure is corrected if it turns out different, because silence here protects nobody and delay makes every number others circulate look true. In a case like this the delay is itself information: every day without a statement reads to the citizen as a sign the matter is bigger than described, and he fills the gap with numbers from social platforms that nobody can disprove.

What the citizen does in this case is limited but better than waiting: be wary of a message or call that cites details of a government transaction, do not send a photo of an ID or licence through any link, and follow any official statement from the ministry itself rather than from a page quoting it.

What we do not know yet: whether data was actually published or the matter remains a claim, how many records, of what kind, and whether the attackers reached citizens' databases or only internal systems. The ministry said a statement would follow, and none had appeared in the sources I read.
