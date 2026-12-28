---
title: "Two Critical Veeam Service Provider Console Flaws Are Now Exploited, Four Months After the Patch"
date: "2026-12-06"
category: "Vulnerabilities"
slug: "the-canadian-centre-for-cyber-security"
summary: "The Canadian Centre for Cyber Security warned that attackers have started actively exploiting two critical flaws in Veeam Service Provider Console, a platform managed service providers (MSPs) use to run backup and disaster recovery for many customers from one server."
cover: "/assets/covers/the-canadian-centre-for-cyber-security.webp"
tags: ["Tech News", "Vulnerabilities"]
---
The Canadian Centre for Cyber Security warned that attackers have started actively exploiting two critical flaws in Veeam Service Provider Console, a platform managed service providers (MSPs) use to run backup and disaster recovery for many customers from one server. Veeam specialises in backup and data-protection software, and its platforms are a favourite target for ransomware gangs, because control of a single server can mean access to the backups of every customer of a managed provider at once. Veeam fixed both flaws in August, but active exploitation began about four months after the patch.

### The flaws

The first, CVE-2026-58073, scores 9.5 out of 10 on the CVSS v4 severity scale, placing it in the critical range. It lets an unauthenticated remote attacker impersonate a connected agent and obtain its credentials. The second, CVE-2026-58072, scores 9.0 and is a path traversal bug, meaning it lets an attacker write files to locations on the server they should never reach, which can lead to remote code execution. According to Field Effect, chaining the two gives code execution on the server that manages backups for every connected tenant.

### Who is affected and how the attack works

Version 9.2.1.33875 and all earlier version 9 builds are affected. The only fix is upgrading to 9.3.0.35057 or later, released on August 4, 2026. An attacker needs only network access to TCP port 9999 and one connected agent with its identifier, with no user interaction, which makes any exposed server an easy target.

### Why patching alone may not be enough

Field Effect says certificates an attacker obtained before patching may stay trusted after the upgrade, and there is no documented way to rotate them automatically. It advises assuming a server may have been compromised if it stayed vulnerable after August 4, limiting access to port 9999, the web interface (1280) and the gateway (6180), and reviewing server logs for unusual activity back to August.

### A worrying precedent

Veeam's own advisory had not tagged the flaws as exploited when BleepingComputer published, but the Canadian centre reported exploitation on December 2. BleepingComputer recalls that ransomware gangs such as Akira and Fog previously exploited another Veeam flaw in Backup & Replication (CVE-2024-40711), because hitting backups makes it easier to steal data and stops the victim from recovering without paying.

My take: patching alone may not be enough here. If you run this platform, check the version today, then assume client certificates may have been stolen and review server logs back to August. Block port 9999 from any network that does not need it. The difference between a company that rides out an incident like this and one that pays a ransom is usually the quality and isolation of its backups, nothing else.
