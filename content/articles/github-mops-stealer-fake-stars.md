---
title: "More Than 3,500 GitHub Repositories Spread Mops Stealer After Months of Preparation: Fake Stars and Forks Do Not Make a Project Legitimate"
date: "2026-12-09"
category: "Vulnerabilities"
slug: "github-mops-stealer-fake-stars"
summary: "Researchers at Socket published on Monday, December 7 a campaign of the Mops Stealer infostealer spanning more than 3,500 GitHub repositories and more than 350 accounts, using fake software downloads as bait, according to Dark Reading, which reported the details on December 8. The researchers say the campaign spent months building fake activity before releasing thousands of malicious repositories in less than a day."
cover: "/assets/covers/github-mops-stealer-fake-stars.webp"
tags: ["Tech News", "Vulnerabilities"]
---
### How the victim is caught

The report describes a simple path: the user downloads a zip file from a lure repository and enters a password to open a 5 MB archive, then runs an EXE inside, a small program that unpacks the payload and downloads Mops Stealer from an attacker's command server. Dark Reading describes Mops as a newer malware family able to take browser login data, cryptocurrency wallets, browser extension data, game accounts such as Steam, Epic Games and Rockstar Social Club, social media accounts, and developer and administrator accounts. It also includes functions that make analysis harder and disable it when it detects a virtual machine. The site cyfar, another summary of the same research that I read only in summary form, adds that the malware adds Defender exclusions and connects over WebSocket to fetch plugins that steal browser, wallet, game and AI credentials.

### Bait from popular games and apps

The report quotes Brian Baskin of Socket saying each repository referenced a popular game or application: Roblox scripts, game cheats, cracked software, local AI tools, emulators and crypto trading bots. Many also targeted specific languages, including Turkish, Polish, German and Brazilian Portuguese. One example is a fake game mod advertising a customizable heads-up display for Forza Horizon 6.

Oscar Sanchez of Aikido told Dark Reading that gamers have long been a target for infostealers: Steam and Discord accounts resell easily, gaming PCs often hold crypto wallets and saved browser sessions, and cheat users are routinely told to disable their antivirus, which makes the attacker's job easier. That is his view as relayed by the site.

### Manufacturing legitimacy with forks and stars

According to Dark Reading, the accounts were registered in batches between June and September of this year, and most malicious repositories were created on November 24 and 25. The accounts forked each other's repositories more than 3,400 times, and the original gained up to 206 stars within a day. Suspected compromised accounts were also seen hosting malicious repositories, and automated commits ran every hour so the repositories looked maintained. Cyfar's summary calls it a 22-hour burst, while Dark Reading says "less than a day," and the two descriptions agree.

The report says the accounts appeared in good standing and did everything a normal account might, which made the campaign harder for basic scans to catch, and the stars and forks make the repositories look legitimate to potential victims.

Baskin concluded that the main lesson is that forks and recent commits should not be taken as evidence that a project is legitimate. He wrote: "The campaign relied upon scale and patience over any new exploit. The accounts were registered months in advance and left unused. Then, in under a day, they produced thousands of repositories that forked one another, starred one another's lures and ran hourly commits to look actively maintained."

### Why it is hard for the platform to catch

Baskin told Dark Reading that detection on the provider side "largely depends on clustering large amounts of activity in a short time frame, and that is harder than it sounds": a famous streamer showcasing a new tool can send thousands of viewers to create accounts and star a repo within minutes. He noted a "noticeable improvement" in how providers like GitHub recognize and react to malicious use, and said the platform took down many of the malicious repositories while Socket was cloning and investigating them. Dark Reading says GitHub responded to the campaign accounts by the time Socket published. Baskin called for extra safeguards such as making accounts harder to mass-create and making legitimacy signals like stars and forks harder to fake.

### What users can do

These are general recommendations from me. Do not download cheat tools, cracked software or game mods from unknown repositories, and treat a request to disable your antivirus or enter a password to open an archive as a warning sign. Check the age of the account and the real history of the repository, not the star count. If you suspect you ran a file like this, change passwords from another device, end sessions on important accounts, and move any funds from crypto wallets to a new wallet.

### My view

This is my personal opinion. What matters most is that the campaign needed no technical brilliance: it needed patience and timelines that imitate real accounts. That means the trust signals users rely on, such as stars, fork counts and recent commits, can be manufactured cheaply. The platform is not the only one responsible, since each user decides whether to run an unknown program.
