---
title: "A flaw scored 10 in Cisco firewalls: the appliance guarding the door is the door"
date: "2026-12-18"
category: "Vulnerabilities"
slug: "a-flaw-scored-10-in-cisco-firewalls"
summary: "On 16 December, Cisco issued a security advisory saying attackers had exploited a critical flaw in its Secure Firewall appliances, both the ASA and FTD lines, tracked as CVE-2026-131524 and scored 10 out of 10, according to SecurityWeek. The company said the cause is improper handling of an internal buffer, and that a crafted HTTP request can crash the appliance or execute code with root privileges."
cover: "/assets/covers/a-flaw-scored-10-in-cisco-firewalls.webp"
tags: ["Tech News", "Vulnerabilities"]
---
What makes this flaw different from hundreds of similar ones is not its score but its position. The affected appliance is the same appliance that terminates VPN connections, the gateway employees cross to reach the internal network. When the flaw sits in the VPN service on that appliance, the attacker does not need to find a path inside; they stand on the threshold everyone built so they could get in.

The company defined the exposure narrowly, and that deserves attention: only appliances on a vulnerable release with certain configurations enabled, namely IKEv2 remote access VPN with client services, or the SSL VPN feature. It said there is no workaround that avoids patching. That means the first task is not patching but inventory: does our appliance offer this service at all? Many organisations buy a firewall with features they never use, and do not know which are enabled until someone asks.

Cisco said in its advisory that its Product Security Incident Response Team "became aware of active exploitation of this vulnerability" in November 2026. The gap between the date it knew and the date it announced is a full month, and that gap deserves to be read rather than passed over. The company did not say who is behind the attack, how many organisations were hit, or when the intrusions began. A reader should understand that silence on those details in a technical advisory is not an oversight; it is part of a technical advisory.

CISA added the flaw to its Known Exploited Vulnerabilities catalog the same day, and ordered federal agencies to patch before 19 December, with "forensic triage", meaning a check of whether an attacker actually got in before the patch. The difference between patch and check is the difference between closing the door and knowing who walked through it, and the new US directive now requires both.

The flaw was fixed in September, in ASA releases 9.16.4.103, 9.18.4.94, 9.20.4.49, 9.22.3.26, 9.23.1.47 and 9.24.1.26, and in FTD releases from 7.0.10 to 10.1.0. Cisco said the Firewall Management Center appliance is not affected. Here the most common practical mistake appears: an organisation patched in September, felt it was done, and then exploitation arrived in November. The patch two months earlier was not the mistake; the feeling that it settled the matter was.

The most dangerous part of the advisory is the part few read: the September hardening releases do not protect against four other flaws found by researchers at Armadin and WatchTowr, affecting appliances with SSL VPN enabled and a tunnel group configured with interactive authentication. The first allows obtaining an SSL VPN connection and connecting without authenticating, CVE-2026-131525. The second allows hijacking another user's in-progress login attempt and connecting without a password, CVE-2026-131527. The third allows cancelling another user's login, CVE-2026-131526. The fourth allows hijacking another user's pending VPN session, CVE-2026-131529.

Those four mean an appliance with a code execution flaw also has authentication bypass flaws at the same door. The second is the worst in practical use, because it needs neither a password nor a secret, only waiting for an employee to begin signing in and then taking the attempt. The result is that patching to the September release leaves an organisation telling itself it is protected when it is not.

The company issued fixes for those four in ASA 9.20.4.54, 9.22.3.50 and 9.24.10.3, and hotfixes for FTD numbered 7.4.12-HZ-3, 7.6.10-ES-1, 10.1.1-F-2 and 10.1.1-E-1, and said it also patched the cloud-based Secure Access service and is not aware of any of them being exploited. Heise noted that attacks targeted an SSL VPN flaw in Cisco firewalls around October, which ties this chain of flaws together in time.

The decision a network manager needs can be put in five points. First, do not patch to the first fixed release but to the newest, because the first was issued before the other four were found. Second, inventory who actually uses remote access VPN, because an unused configuration may be enabled by default. Third, examine the appliance rather than the flaw, looking for odd VPN sessions, new user accounts and gaps in authentication logs. Fourth, reset every password and service account that passed through that appliance, because an appliance with that much authority knows a lot. Fifth, set a standing date to review releases, because edge flaws do not arrive only once.

The group that thinks it is safe is probably the most exposed: the organisation that depends on a single VPN for all its remote staff and has no alternative path. Such an organisation has no option to switch the service off until it patches, because switching it off means switching off the work. Companies with an alternative, such as a modern access gateway or a temporary route, can decide quickly; those without one decide late.

The scoring deserves a pause. A 10 means the maximum possible, but it does not mean every appliance is exposed, because the company said specific configurations are a condition. This apparent contradiction runs through every flaw of this kind: the number speaks of the worst case, the text speaks of a narrower one. A good reader reads both and asks whether their configuration falls inside the range, and does not answer from memory.

What remains unknown should be said: who exploited the flaw, how many organisations were hit, and whether the other four were used in the wild. What is established is that a firewall with a 10 in its VPN service was exploited a month before the announcement, that the September patch was not enough, and that the appliance guarding the door was the door.

Read more: A SAML flaw inside a Palo Alto firewall: when the device guarding the network becomes the way into it · From intrusion to full control in thirteen hours: how agentic frameworks changed what patching means · Twenty-two flaws in a single day: what it means when the exploited-vulnerability catalogue fills with flaws four years old
