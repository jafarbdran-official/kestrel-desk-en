---
title: "Thirty names in one night: why a Gentlemen drop does not mean thirty companies fell in one night"
date: "2026-12-18"
category: "Tech News"
slug: "thirty-names-in-one-night-why-gentlemen"
summary: "Between 12 and 16 December the ransomware group The Gentlemen added about thirty organisations to its leak site, including Brazilian miner Vale, Mexican cement maker Cemex, US data centre operator Digital Realty, and two names that matter to Gulf readers: Saudi shipping company Bahri and Saudi power and desalination developer ACWA Power."
cover: "/assets/covers/thirty-names-in-one-night-why-gentlemen.webp"
tags: ["Tech News"]
---
Between 12 and 16 December the ransomware group The Gentlemen added about thirty organisations to its leak site, including Brazilian miner Vale, Mexican cement maker Cemex, US data centre operator Digital Realty, and two names that matter to Gulf readers: Saudi shipping company Bahri and Saudi power and desalination developer ACWA Power. The account published by Wasteland, drawing on trackers such as ransomware.live and BreachNews, describes what happened as a single wave. The details say something different from what that word suggests.

Ransomware.live logged 31 new Gentlemen listings in eight minutes, between 7:35 and 7:43 PM Eastern on 16 December, according to BreachNews. Those eight minutes are when the tracker picked the posts up, not when the gang published them. The dates on the leak site itself are earlier: most of the biggest names went up over about four hours on the evening of 14 December, between 5:36 and 9:20 PM, the rest were spread between 12 and 16 December, and two listings carry a date of 11 December.

That small difference in dates is the point. What happened was not thirty breaches in one night but an announcement of breaches, some of which had taken place days or weeks earlier, published in a short window. The group controls the timing of the announcement, not the timing of the intrusion.

Every figure in this case comes from the group itself. Vale: 671,938 files, 1.1 terabytes. Cemex: 3.9 million "critical files", with no size in bytes. Digital Realty: 1.1 terabytes. Bahri: 1.1 terabytes. SAS Institute: 487,748 files, 662 gigabytes. Coca-Cola Beverages Florida: 375 gigabytes. ACWA Power: 351 gigabytes. None of the named companies has made a public statement confirming the incident, no regulator filing ties any of them to the group, and nobody had independently verified the stolen data when this was published.

Some names need correcting. A listing under "Coca-Cola" turns out to be Coca-Cola Beverages Florida, an independent bottler rather than the parent company. Athene Holding filed an SEC form with an event date of 14 December, but the cover page does not mention a cyber incident or the group, and the company was not among the published names.

Three reasons, all of them legible from the logic of extortion.

The first is pressure. When a board sees thirty other names appear on the same day, the question it asks is not "are we compromised?" but "how long do we have before we are listed?". A drop makes an incident look like a wave, and a wave creates the sense that resistance is futile.

The second is coverage. Thirty names in one day produce more headlines than one name in thirty days, and the group knows that coverage is part of the pressure on companies.

The third is the structure of the business. The Gentlemen operates ransomware-as-a-service, with independent affiliates carrying out attacks and sharing the ransom. Affiliates work in parallel and hand results to a central platform, which publishes them close together. Trackers say the group has targeted more than 1,200 organisations since it appeared in September 2025, and that Microsoft tracks it as Storm-2697.

The appearance of Bahri and ACWA Power deserves attention, because both are listed on the Saudi exchange, and disclosing a material cyber incident is not a management choice but a regulatory obligation. A listed company facing a claim of this kind has three questions at once: is the incident material enough to require immediate disclosure? What does it tell investors before the investigation ends? And who is responsible for assessing the claim itself?

Digital Realty is not an ordinary name either: it operates data centres. When a data centre operator is said to be breached, the question is not only about its own data but about the data of the tenants who put their servers in its halls. That kind of risk does not appear in a press line about operations continuing.

On 10 December Nvidia said most of what The Gentlemen published was technical information "originating from a third-party supplier's environment", and that it had no indication the attackers held customer or employee data, according to Reuters and The Register quoting a company spokesperson. That example teaches an important lesson: a group's claim can be partly true and misleading at the same time. The company did not deny that its files had left; it said they came from a supplier's environment. The right question before any listing is therefore not "were we breached?" but "which data, from which system, and from which supplier?".

Four markers separate a claim from an incident. The first is the existence of samples, a file tree or a verifiable archive; their absence means pressure, not proof. The second is a meaningful measure of size: 1.1 terabytes says nothing about content, and "3.9 million critical files" is not a unit. The third is a regulatory filing or an official company statement. The fourth is independent verification by an analysis firm.

In this case, at the time of writing, most names lack all four. That does not make the incident false. It means what exists today is a claim by a criminal organisation, and should be read as one.

First, do not negotiate on the basis of an unverified claim. Second, examine the systems that could be the source of the data described, starting with the supplier environment rather than only the internal network. Third, actually test restoration, because the most repeated mistake in these incidents is discovering that the backup does not work on the day it is needed. Fourth, prepare a disclosure statement that says what you know and what you do not, because silence in a case like this reads as an admission.

The wave is not the end of the world, but it is a test of one thing: does your organisation know, today and before any listing, what data it holds, where it is, and who can reach it? Those who do not know the answer will learn it from a leak site.

Read more: The invoices stop before production does: how a ransomware attack on Switzerland's Abacus halted document exchange for thousands of companies · Dismantling Akira after 1,800 victims and $400 million: what catching the network changes and what it never changes · Ransomware victims rise 60 percent while payments fall from half to under a fifth
