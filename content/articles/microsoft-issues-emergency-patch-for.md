---
title: "Microsoft issues an emergency patch for a new IIS flaw exploited in the wild, two days after its monthly patch"
date: "2026-12-12"
category: "Vulnerabilities"
slug: "microsoft-issues-emergency-patch-for"
summary: "Microsoft has released emergency security updates outside its monthly patch cycle to fix a new critical flaw in Internet Information Services (IIS), the web server software Windows and Windows Server use to host websites, applications and services. The flaw is tracked as CVE-2026-105519; the company said it is \"aware of active exploitation\" and rates it critical."
cover: "/assets/covers/microsoft-issues-emergency-patch-for.webp"
tags: ["Tech News", "Vulnerabilities"]
---
Depending on configuration, an attacker could bypass access restrictions, reach sensitive information and protected functionality, cause denial-of-service conditions, or execute code remotely. That list is the difference between a flaw that discloses information and one that opens a whole server. The Microsoft Security Response Center said in a post on X that the company "rates this vulnerability Critical, and we are aware of active exploitation", and strongly recommended installing the update promptly, starting with internet-facing IIS servers and systems hosting sensitive or business-critical applications.

The most important part of this incident is where it came from. A Microsoft spokesperson said the flaw was identified "during our investigation of CVE-2026-142748", the vulnerability known as NemesIIS that was patched on 8 December in the monthly update. The spokesperson added: "We identified a separate vulnerability affecting Internet Information Services (IIS). We accelerated the development and release of an out-of-band security update to address this issue and help protect customers." The two flaws are not the same, but they sit in the same place: the ASP.NET layer above IIS that handles user authentication and access restrictions.

Microsoft has not disclosed when it first detected exploitation, who is behind it, or where the flaw was previously publicly disclosed. The initial guidance for the emergency update also listed Microsoft Defender antivirus detections tied to NemesIIS, which raised questions about how far the two flaws are related, questions not yet settled publicly.

There is institutional context that helps system administrators. The US Cybersecurity and Infrastructure Security Agency added the earlier flaw, CVE-2026-142748, to its Known Exploited Vulnerabilities catalog on 9 December, and issued urgent guidance to apply the .NET Framework updates released on 8 December and restart affected systems, prioritising internet-facing IIS servers. For those unable to patch immediately, it recommended restricting access to those servers with web application firewall rules, with an explicit warning that such rules are a temporary compensating control and do not replace patching. The most important part of that guidance comes after installation: rotate ASP.NET machine keys and then restart IIS or the host, because the flaw affects the underlying ASP.NET compilation pipeline, meaning it touches any dependent third-party application or framework.

In practice the priority is clear: anyone running an IIS server with an application that uses Forms authentication and configuration-based access rules should install the emergency update before the week ends, and should assume the server was exploited if it was internet-facing and unpatched. That assumption is not pessimism but a cheap precaution: rotate keys, review recently created accounts, and check files changed in the application paths.

What deserves attention is the sequence itself: a monthly patch on 8 December, then a second flaw found during the investigation of the first, then an emergency update on 10 December. That sequence explains why periodic patching alone is not enough, and why any technical team needs a fast-response plan rather than only a patch calendar. An adversary does not wait for the second Tuesday of the month.

For anyone without a technical team, the shortest route is to ask the hosting provider three questions: is my server running IIS, was the 10 December update installed, and does the application use Forms authentication and configuration-based access rules?

In a wider sense, the greatest harm in these cases comes from delayed patching at small and mid-sized organisations, which assume their servers are worth less. A flaw does not distinguish between a large company's website and a clinic's, and the real difference is that the first has a team reading the warnings while the second finds out when its site stops working.
