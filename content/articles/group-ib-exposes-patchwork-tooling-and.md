---
title: "Group-IB exposes Patchwork tooling and BADNEWS malware used against government and telecom targets in Pakistan"
date: "2026-12-06"
category: "Vulnerabilities"
sections: ["Cyber Warfare"]
slug: "group-ib-exposes-patchwork-tooling-and"
summary: "Group-IB researchers found two open directories run by Patchwork, an India-nexus threat actor. The files show how the group runs attacks on government, telecom and internet service provider networks in Pakistan and neighboring countries. Group-IB attributes the activity to Patchwork with high confidence and says it used only publicly available data and bypassed no access controls."
cover: "/assets/covers/group-ib-exposes-patchwork-tooling-and.webp"
tags: ["Tech News", "Vulnerabilities"]
---
### What the directories held

The first held hundreds of reconnaissance, credential-attack and exploitation scripts, plus logs, packet captures and Android packages. The second held two password lists aimed at a single Pakistani organization. More than four in five of the passwords were variations of the organization name, which points to predictable guessing and not leaked credentials.

The operators built a rogue IMAP service to capture Roundcube credentials and a script to forge Roundcube session cookies. They also targeted Zimbra, Control Web Panel, GeoServer, WordPress plugins and Cisco Smart Install. Group-IB found no evidence the forgery attempts produced an authenticated session, but confirmed the operators obtained configuration data from a network device and application data from exposed services.

### Infection chain

Phishing emails come from compromised mailboxes and carry a password-protected RAR archive with a malicious LNK file. The file runs an obfuscated PowerShell command that shows a decoy PDF, often a genuine document stolen from a compromised mailbox, downloads a legitimate signed executable and a malicious DLL, and creates a scheduled task that runs every minute under names imitating Google and Microsoft updates.

The DLL decrypts BADNEWS and runs it only in memory. BADNEWS collects the computer name, machine GUID, firmware details, public IP and country, then beacons over HTTPS POST. It can run commands, list directories, upload and download files, take screenshots and log keystrokes. C2 servers returned empty replies during analysis, which suggests the operators pick victims of interest on the server side.

### Recommendations

Group-IB advises blocking the published domains and IP addresses, watching for scheduled tasks that run every minute from C:\Users\Public or C:\Windows\Tasks, inspecting password-protected archives that contain LNK files, patching exposed mail servers and network devices, and enforcing multi-factor authentication against password spraying. A reference in the files shows interest in an organization and does not prove compromise.

My view: the dangerous part is that the lure rides on compromised mailboxes and real stolen documents, so the message looks legitimate. Multi-factor authentication and patched mail servers close much of that door.
