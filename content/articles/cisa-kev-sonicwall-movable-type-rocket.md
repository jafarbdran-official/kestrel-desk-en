---
title: "Three exploited flaws in one day: what a KEV listing means, and why the deadline is 31 December"
date: "2026-12-29"
category: "Vulnerabilities"
slug: "cisa-kev-sonicwall-movable-type-rocket"
summary: "The US Cybersecurity and Infrastructure Security Agency added three vulnerabilities to its Known Exploited Vulnerabilities catalog on 28 December, and set federal civilian agencies a deadline of 31 December to deal with them. The three are in SonicWall SMA 1000, Movable Type and Rocket Terminal…"
cover: "/assets/covers/cisa-kev-sonicwall-movable-type-rocket.webp"
tags: ["CISA", "KEV", "SonicWall", "Movable Type", "Rocket", "authentication bypass", "patching"]
---

The US Cybersecurity and Infrastructure Security Agency added three vulnerabilities to its Known Exploited Vulnerabilities catalog on 28 December, and set federal civilian agencies a deadline of 31 December to deal with them. The three are in SonicWall SMA 1000, Movable Type and Rocket Terminal Emulator, none of them needs a login, and all have a fix available.

The first matters most, because the device it hits sits on the network boundary. SonicWall SMA 1000 is a gateway for remote access to internal applications, and the flaw is an authentication bypass in the appliance's management REST API, rated 9.8 out of 10. An attacker who reaches the management interface can read the device configuration and change security-relevant settings, and if command-line access is also open they may reach the operating system itself. The company released a fix on 17 December and said it was aware of suspected exploitation, while saying impact on customers was not confirmed.

Before that, a simple question any network manager can answer: does your appliance's management interface show up in public internet scan results? Independent scanning found nearly 400 of these appliances reachable from outside on 18 December, a figure about what can be observed rather than how many are vulnerable, but it says something important: part of this estate is managed from the internet, which is itself against the vendor's guidance.

The second flaw is in Movable Type, a website publishing system, also rated 9.8, a code injection that lets an outsider run code on the web server, with the weak point in the Listing Framework that both the admin panel and the Data API use. Movable Type deserves a separate warning, because it has been running sites and blogs for many years, many older installs are administered from an admin panel open to the internet, and code injection there means the site itself can become a launch point toward the server hosting it. The third is in the web edition of Rocket's terminal emulator, rated 7.2, a missing authentication flaw, meaning whoever reaches it gets in without being asked.

The point worth pausing on is not the flaws but what the catalog means. KEV is not a security news feed, it is a triage instrument: a listing means the agency holds evidence of actual exploitation, not that exploitation is theoretically possible. And the published deadline is not a risk estimate but a mandatory floor for federal agencies. For everyone else the deadline is not 31 December; it is the day someone learns their device is exposed.

Which is the difference between an organisation that reads the news and one that asks about it. The first question is not "did we patch", it is "do we even have this device or this system". Remote access gateways are the kind of thing that gets forgotten, because they are installed once and then run for years, and updating them is the job of a small team that does not hold a complete list of them.

The practical decision fits in five steps. First, inventory: search asset records and network agent logs for SMA 1000 appliances on 12.4, for Movable Type servers, and for RTE Web 10.x installs. Second, establish whether the management interface is open to the internet, because the vendor itself says the management interface should never be reachable from the internet, and that sentence alone solves a large part of the problem. Third, update to the fixed versions: 12.4.3-04052 for the gateway, 9.3.3, 9.0.13 and 8.8.9 for Movable Type, and 10.3.1.5 for the terminal emulator. Fourth, look for signs of exploitation, specifically security settings changed with no request behind them, accounts or keys that appeared without explanation, and repeated reads of configuration from unfamiliar addresses. Fifth, assume the configuration was taken, because reading settings on a gateway device means knowing internal network paths, service names and possibly connection secrets.

The context that makes this batch matter: three flaws in three different products, in one day, and not one of them needs a password. This is not an exception but the pattern of the past year, in which attention has moved to the forgotten middle devices and platforms: access gateways, publishing systems, management tools. The reason is simple. An attacker does not need to convince an employee to open an attachment if they can walk in through a device whose update notice nobody read.

One detail in the catalog entry deserves attention: the known ransomware campaign use field reads "unknown". That does not mean the flaw is safe; it means the agency has no evidence yet of use in a ransomware campaign, which is a difference in time, not in severity.

If you have no asset list, start at the edge: everything that grants entry from outside, then publishing systems administered over the web, then any admin panel reachable with a browser. That order is not ideal, but it beats waiting for a complete list that never arrives.

And we should say what the advisories do not: there is no public figure for how many devices are exposed, and no confirmation that everyone targeted was targeted deliberately. The company said it was aware of suspected attempts and that impact on customers was unconfirmed, which means the picture is incomplete and a temporary absence of evidence is not evidence of absence.

The lesson beyond the United States: an organisation that does not know how many remote access devices it owns, or who updates them, is protected not by its late patching but by its luck. Inventory is not boring administrative work; it is the difference between reading an advisory and applying it.
