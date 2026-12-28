---
title: "Saudi Arabia now requires quantum-resistant encryption: what removing P-256 actually means"
date: "2026-12-18"
category: "Tech News"
slug: "saudi-arabia-now-requires-quantum"
summary: "On 13 December Saudi Arabia's National Cybersecurity Authority issued an updated version of its National Cryptographic Standards, a 52-page document that replaces the 2020 edition and sets the minimum encryption requirements national entities must meet for civil and commercial purposes. The document is not an advisory about a vulnerability or a report on an incident."
cover: "/assets/covers/saudi-arabia-now-requires-quantum.webp"
tags: ["Tech News"]
---
On 13 December Saudi Arabia's National Cybersecurity Authority issued an updated version of its National Cryptographic Standards, a 52-page document that replaces the 2020 edition and sets the minimum encryption requirements national entities must meet for civil and commercial purposes. The document is not an advisory about a vulnerability or a report on an incident. It changes the rule itself: quantum-resistant encryption is now a requirement, not a future option.

On the same day, Egypt announced its first national quantum technology strategy for 2027-2030, aiming to run at least 30 per cent of designated government and critical infrastructure systems on quantum-resistant encryption by the end of 2030, with a wider transition extending to 2035. Together the two moves show the region starting to treat quantum computing as a regulatory and procurement matter rather than a conference topic.

Four changes deserve explanation, because each one creates engineering work rather than a software update.

First, quantum-resistant encryption is mandatory. All encryption must be safe against quantum computers, using one of three approaches: post-quantum algorithms, pre-shared keys, or quantum key distribution. Crucially, new algorithms must be combined with approved classical ones in a hybrid design; they may not simply replace them.

Second, widely used curves are removed. The standards delete 256-bit curves, including P-256 and Curve25519, among the most widely used curves on the internet and in applications today, and the baseline minimum becomes 384-bit curves.

Third, legacy algorithms survive only for compatibility. Some older algorithms are kept to work with existing systems, the document states they will be removed in coming versions, and the advanced level does not accept them.

Fourth, quantum key distribution gets requirements for the first time: compliance with recognised international standards, hybrid deployment with post-quantum algorithms, an independent validation mechanism, and continuous monitoring to detect interference on the channel. All digital certificates must be signed with quantum-resistant algorithms, with maximum validity periods of two years for end-entity certificates at the baseline level and one year at the advanced level.

The reason this is urgent rather than academic is what the industry calls harvest now, decrypt later. An attacker able to intercept encrypted traffic today does not need to break it today; they can store it until quantum computers can. Data kept for years is what is exposed: health records, identity files, state secrets, infrastructure logs, contracts that stay confidential for a decade. If the life of the secret is longer than the life of the protection, delay is not an option.

To be clear: quantum computers that break current encryption at scale do not exist yet. But the standards for the new algorithms were published in 2024, and migrating takes years because encryption is not one program. It is a layer present in everything: website connections, private networks, certificates, signing devices, identity cards, internet-of-things devices, and code signing.

### What deleting P-256 and 25519 means in practice

Those two curves are the backbone of secure communications today. When a national standard deletes them, what is affected is not one website but everything that depends on them: virtual private networks, service-to-service authentication, device identity, internal certificates, applications calling their servers. Moving to 384-bit curves means larger certificates, heavier computation, and possibly performance problems on small devices and in packet sizes.

That is why the standards chose hybrid design over direct replacement: run the classical algorithm and the post-quantum one together so the system does not collapse if one is broken. The price is engineering: bigger keys, longer certificates, more processing time, and compatibility testing against old systems. The benefit is that migration becomes gradual and correctable, instead of a single day on which services break.

### Shorter certificate lifetimes force automation

Cutting end-entity certificate validity to two years at the baseline and one at the advanced level is not a small technical line. Certificates managed by hand always expire at the worst moment, and many large incidents in recent years were caused by an expired certificate rather than an intrusion. Shorter lifetimes force every organisation to automate issuance, renewal and monitoring. Those that do not will pay in outages.

### Two different instruments: Saudi regulation, Egyptian strategy

Saudi Arabia used binding regulation: standards national entities must follow, with two levels, a baseline equivalent to 128 bits and an advanced level equivalent to 256, each entity choosing by the sensitivity of its data. Egypt used strategy and procurement: time-bound targets, a national quantum risk assessment in the first year, a roadmap and an approved algorithms file, and an inventory of encryption in at least 80 per cent of government entities and strategic institutions by the end of the third year. Most importantly, the Egyptian side includes a procurement condition: future government ICT purchases will require crypto-agility, the ability to change encryption without rebuilding the system, approved transition paths and secure updates, designed in from the start for 75 per cent of new strategic government systems and purchases.

Together the two change the relationship between a public body and its supplier. The question is no longer "does your system use strong encryption?" but "can you change the encryption in your system two years from now without replacing it?". A vendor that built on a single algorithm hard-coded into the product becomes a problem for the entity that bought it.

Five steps, the same in Riyadh, Cairo, Dubai and Amman. First, inventory encryption in practice: algorithms, curves, keys and certificates across every system and application, because most organisations do not know what they have. Second, classify data by lifetime: a secret that lasts twenty years needs different protection from a browsing session. Third, start with systems using the removed curves, because they are closest to non-compliance. Fourth, test performance before rolling out, because larger keys show their problems on small devices and narrow networks. Fifth, write crypto-agility into every new contract, because the real migration happens in the contract, not in the announcement.

The regional lesson is that quantum computing is no longer a university laboratory subject. It is a clause in binding standards and a line in government tenders. An organisation that waits until quantum computers are ready will have signed contracts on algorithms it cannot change, and will pay the entire cost of migration at once.

Read more: A stolen identity-signing key: why upgrading VMware is not enough after the vCenter flaw was exploited · DevGating PyPI campaign uses the victim's own Python dependencies as a decryption key · Not a server breached but a relationship: how Russian intelligence tries to take a Finnish official's Signal account
