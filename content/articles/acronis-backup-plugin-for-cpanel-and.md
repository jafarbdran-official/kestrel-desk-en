---
title: "Acronis Backup Plugin for cPanel and Plesk Hit by a New Zero-Day Exploited in the Wild"
date: "2026-12-06"
category: "Vulnerabilities"
slug: "acronis-backup-plugin-for-cpanel-and"
summary: "Acronis has shipped emergency fixes for a high-severity flaw in its backup plugin for the cPanel and WHM hosting control panels, and says attackers exploited it before a patch existed. The US cybersecurity agency CISA added the bug to its Known Exploited Vulnerabilities (KEV) catalog."
cover: "/assets/covers/acronis-backup-plugin-for-cpanel-and.webp"
tags: ["Tech News", "Vulnerabilities"]
---
### The flaw

Tracked as CVE-2026-87887 with a CVSS score of 7.5, it is an improper authorization issue that lets a remote, unprivileged attacker access sensitive information. According to SecurityWeek, it needs no user interaction, attack complexity is low, and it does not affect integrity or availability. Acronis has not published technical details. It says exploitation was seen in "limited, targeted attacks" against the cPanel and WHM plugin.

### Who is affected and how to fix it

The cPanel and WHM plugin is affected before version 1.9.3.1031, as is version 1.9.4 through build 1.9.4.1022. The Plesk extension is affected before build 1.8.12.659. Fixes exist for 1.9.3 and for Plesk. Users of 1.9.4 are told to downgrade to 1.9.3 and apply the fix until a patched build is released. Plesk users who do not see the update in the extension catalog should install it manually.

### Signs of compromise

Acronis recommends checking for unexpected changes to protection plans and for unknown pre or post commands in backup options. CISA set a December 17 deadline for US federal agencies and urged everyone else to patch too.

This is the second zero-day Acronis has patched in the same plugin in about three months. In September it fixed CVE-2026-87886, an insecure file permissions flaw leading to local privilege escalation.

My take: backup plugins on hosting servers touch databases, mailboxes and site accounts, so a flaw there deserves quick action even with a score of only 7.5. If you run a server with this plugin, check the version today, and look for changes to protection plans before you assume the update is enough.
