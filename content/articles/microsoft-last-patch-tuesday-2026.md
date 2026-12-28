---
title: "Microsoft Fixes More Than 1,300 Flaws in the Last Patch Tuesday of 2026, With Two Exploited Bugs and Exchange Still Without a Permanent Fix"
date: "2026-12-09"
category: "Vulnerabilities"
slug: "microsoft-last-patch-tuesday-2026"
summary: "Microsoft on Tuesday, December 8 released updates fixing more than 1,300 security flaws in Windows and related software, in the last Patch Tuesday of 2026. The figures differ slightly between sources: Krebs on Security reports at least 1,326 vulnerabilities including 105 rated \"critical,\" while CyberScoop and CSO Online report 1,329. Krebs calls it the second-largest Patch Tuesday in the company's history."
cover: "/assets/covers/microsoft-last-patch-tuesday-2026.webp"
tags: ["Tech News", "Vulnerabilities"]
---
### Two bugs exploited in the wild

According to CyberScoop, Microsoft says two vulnerabilities show signs of active exploitation: one in Azure API Management (CVE-2026-139934, elevation of privilege) and one in Exchange Server (CVE-2026-145693, spoofing). The release notes do not say who exploited them, against whom or how, only that exploitation was detected.

Krebs describes the Azure flaw as a 9.8 on the CVSS scale and says attackers used it to steal API credentials, which means affected organizations must rotate those credentials even after patching. CyberScoop says the fix has been issued.

The Exchange flaw is a cross-site scripting bug in Outlook Web Access. Krebs quotes Adam Barnett of Rapid7 saying an attacker could send an email with a malicious script to the server, and once a user views it in Outlook on the web, the attacker can read or send mail as the victim. CSO Online says it is the most serious flaw this month at 9.3, and that Microsoft disclosed it on Sunday. According to Krebs it has no permanent fix yet: Microsoft re-enabled a temporary mitigation it used for an earlier flaw in July, and gave no date for a permanent fix.

Krebs quotes Chris Goettl of Ivanti saying the mitigation has known side effects: printing calendars from Outlook Web Access stops working, inline images may not display, published calendars may return an HTTP 500 error, and the OWACalendar.Proxy health check may show as unhealthy. He said administrators were told to remove the mitigation after the July update, a mitigation that was removed will not come back on its own, and the first job is to check each server's mitigation status. He added that Exchange Server 2016 and 2019 will not get a fix at all, and that Microsoft's advice is to consider them permanently vulnerable. That is Goettl's account, as relayed by Krebs.

### Two publicly known flaws before the fix

The release also fixes two vulnerabilities that were publicly known before the update and have no known exploitation, according to CSO Online. The first is in Entra Connect (CVE-2026-20961) and lets someone who can edit on-premises Active Directory accounts hijack a privileged cloud account and take over the cloud tenant. Jack Bicer of Action1 explains the flaw is in "hard matching" between the on-premises and cloud accounts. The second is in the Windows Narrator screen reader (CVE-2026-135312) and lets someone with physical access bypass the lock screen. Both are rated "important," not "critical."

### An IIS flaw and a single HTTP request

The release also fixes CVE-2026-142748, a remote code execution flaw in the .NET Framework with a 9.8 rating. Adam Kues of Searchlight Cyber's research team found it, according to CyberScoop. It affects IIS together with ASP.NET Framework and lets an unauthenticated attacker execute code with a single HTTP request. Searchlight says it is a logic flaw rather than a memory corruption bug, that it confirmed it on a fresh install with default settings, and that it affects Windows Server from 2012 through 2025. Searchlight and OpenAI, whose models assisted the research, said they are withholding the technical details for now and shared mitigation options with Cloudflare and Akamai.

### Why so many?

CSO Online says Microsoft patched nearly 6,500 vulnerabilities this year, up 474% from 1,130 last year and beating the previous record of 1,261 in 2020. CyberScoop gives a total of 6,861, up more than 439%. The difference between the two figures comes from how each counts, and I found nothing in the sources that explains it.

Both outlets quote Satnam Narang of Tenable saying AI has changed vulnerability research by letting researchers find bugs faster through frontier and open-weight models, and that what used to be an annual record has become a monthly one. If the recent rate of about 1,269 a month continues, 2027 could see 12,000 to 15,000 fixed, though he said the number that actually affects most organizations is much smaller. Andrew Grotto, a Stanford researcher, said the record count is a warning about dependence on a small number of companies.

### My view

This is my personal opinion. The big number misleads if read alone, and Narang says so himself. Someone running a network does not need to read 1,329 items, but three or four: the Exchange flaw with no permanent fix, the rotation of Azure credentials, and the IIS flaw whose details the researchers are withholding for now. What stands out to me is that the good and bad news come from the same tools: the AI models that find flaws faster can be used by defenders and attackers alike. Since Exchange 2016 and 2019 will not be fixed, I think anyone running them should plan a move to a supported version.
