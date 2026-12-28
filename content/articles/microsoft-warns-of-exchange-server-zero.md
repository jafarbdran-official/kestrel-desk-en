---
title: "Microsoft warns of an Exchange Server zero-day exploited through Outlook Web Access"
date: "2026-12-07"
category: "Vulnerabilities"
slug: "microsoft-warns-of-exchange-server-zero"
summary: "On Sunday Microsoft shared mitigations for a critical Exchange Server zero-day that is being exploited in cross-site scripting (XSS) attacks against Outlook Web Access (OWA) users, according to BleepingComputer."
cover: "/assets/covers/microsoft-warns-of-exchange-server-zero.webp"
tags: ["Tech News", "Vulnerabilities"]
---
### About the flaw

The spoofing vulnerability is tracked as CVE-2026-145693 and affects Exchange Server Subscription Edition (SE). Older versions such as Exchange 2016 and 2019 are also vulnerable, but they are out of support and will not get a security patch.

Microsoft says an attacker can exploit it by sending a specially crafted email. If the user opens it in Outlook Web Access and certain interaction conditions are met, arbitrary JavaScript runs in the browser context. The company says exploitation has been detected.

### Available protection

Microsoft has not released a security update yet, but says the Exchange Emergency Mitigation Service (EEMS) will apply the mitigation automatically on Exchange SE servers. The service runs on Mailbox servers and is enabled automatically on servers with that role. Admins who cannot use it, or who run air-gapped environments, can download the latest Exchange On-premises Mitigation Tool (EOMT) and run the script from an elevated Exchange Management Shell.

The company stresses that this is an emergency mitigation, not a permanent update, and that it does not protect OWA sessions opened in Internet Explorer or Edge in Internet Explorer mode, because they do not support the Content Security Policy (CSP) that the protection relies on.

### Side effects of the mitigation

Applying it causes problems. The OWA Print Calendar function might not work, inline images might not display correctly in the reading pane, the OWACalendar.Proxy health set might show as unhealthy and trigger alerts in monitoring tools, and published calendars might fail with error 500. Microsoft advises ignoring those alerts until the fix is released.

### A repeated pattern

The mitigation is the same one used for CVE-2026-42897, another XSS flaw exploited as a zero-day and patched in June. Shadowserver is tracking nearly 5,000 internet-exposed Exchange servers vulnerable to attacks on that flaw, mostly in Europe (2,148) and North America (1,553). Over the last five years CISA has flagged 20 Exchange vulnerabilities as actively exploited, and 14 of them were abused by ransomware gangs.

My view: the permanent fix is not out yet, so the emergency mitigation is the only line of defense. Anyone running Exchange on premises should confirm EEMS is on or apply EOMT today, and move off unsupported versions where possible, since they will stay unpatched.
