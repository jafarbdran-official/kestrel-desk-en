---
title: "NemesIIS: Windows servers compromised with a single request hours after the patch"
date: "2026-12-10"
category: "Vulnerabilities"
slug: "nemesiis-aspnet-iis-critical-flaw"
summary: "Update 22 December 2026: Two weeks after this report was published, the flaw turned into a wide exploitation wave that reached the US Department of Justice and the State Department, and researchers linked it to ransomware. A new section at the end of the report, \"What happened after the patch\", sets out what happened."
cover: "/assets/covers/nemesiis-aspnet-iis-critical-flaw.webp"
tags: ["Tech News", "Vulnerabilities"]
---
The US Cybersecurity and Infrastructure Security Agency issued an urgent alert on December 10 telling organisations to patch a critical vulnerability in Windows servers running older ASP.NET websites, after exploitation was observed in attacks that began within hours of Microsoft's security update on December 8. The flaw is tracked as CVE-2026-142748 and called NemesIIS, with a severity score of 9.8 out of 10.

The short technical description is that an attacker needs no password, no account and no user interaction: one carefully crafted HTTP request is enough to run code on the server with the web application's permissions. That means any Windows Server machine with classic ASP.NET enabled can be exposed, even if it only hosts a default page.

### Why it is this serious

The danger comes not from one application but from a shared layer: the flaw sits in the dynamic compilation pipeline inside ASP.NET itself, the component that turns web pages into executable code. Any application relying on that layer is in scope, including widely deployed products such as Exchange with Outlook on the web, SharePoint, the RD Web Access portal for remote desktop, Windows Server Update Services and Citrix gateways.

Palo Alto Networks estimated in an analysis published by its Unit 42 team that a scan run in the week before the patch, between December 2 and 8, found more than 1.2 million internet-exposed ASP.NET instances across about 869,000 IP addresses, with more than 90 percent of them running Microsoft IIS. Those figures do not mean every one of those servers is compromised, but they do mean the potential attack surface is enormous.

### How it works

The vulnerability is a chain of three logic flaws across IIS and ASP.NET, according to the analyses security companies published. It starts with a URL path longer than 259 characters containing multi-dot segments, which pushes the framework's legacy path check into a fallback routine that fails to block traversal outside the web root towards system files inside Windows. A cookieless session token combined with a double-dot sequence then creates a pointer mismatch inside an IIS filter module, so IIS and ASP.NET disagree about where the path ends and the query begins. Finally, Unicode-encoded quotation marks and line separators are smuggled into the ASP.NET compiler, which builds VB.NET code that runs inside the IIS worker process with the permissions of the application pool account.

The practical irony is that success does not necessarily show in server logs: a server may return a 500 or 404 error while the code has already run. That is why the analysis firms warned against treating an error code as proof that a server is protected.

### What happened after the patch

Microsoft shipped the update on December 8, saying in its advisory that it had seen no exploitation at publication but judged it likely. Hours later the GreyNoise service recorded real exploitation attempts, and on December 9 CISA added the flaw to its Known Exploited Vulnerabilities catalogue with a December 12 deadline for federal civilian agencies.

Huntress recorded rapid escalation: 532 affected servers by 16:37 on December 9, then 1,579 servers across about 1,437 organisations by 21:00, then 2,261 hosts by 02:30 on December 10. The company says most compromised servers were only probed, with attackers running simple discovery commands such as the user name, host name and network settings, while a minority saw follow-on activity: web shells, credential theft attempts, cryptominers and other malware.

The most serious finding is the theft of the ASP.NET machineKey in some cases, where a small file is loaded into IIS memory without touching disk and the key protecting ViewState is extracted. That means patching a server alone may not be enough, because whoever holds the key may be able to return to the environment through requests that look legitimate.

The figures that describe the scale came from SOCRadar, which examined an attacker staging server left with its working directory open on three ports. The operator's own logs record 150 webshells on 92 hosts at 78 organisations, SYSTEM-level execution on 38 hosts, and code execution at 96 organisations, including 25 hosts where no shell could be written. Most of the victims are municipal and county governments across more than 30 US states. These numbers come from the attacker's logs rather than independent verification and should be read that way.

On 22 December Seqrite published an analysis tying the wave to ransomware: a Sorry ransomware intrusion on an internet-facing Windows Server, in four waves between 12 and 13 December. The tool that ran the encryption was MSBuild, Microsoft's own build utility, launched by a hidden scheduled task disguised as a Windows Device Health job and running with SYSTEM privileges, with encrypted files carrying a .sorry extension and databases, documents and archives among the targets. A Trend Micro server was also breached through the same vulnerability, the company said.

### What to do now

The first step is installing the .NET Framework updates released on December 8 and restarting the server. The emphasis on restarting is deliberate: affected components stay in memory until the system restarts, and a patch management tool reporting the update as installed while a reboot is pending is not enough. Internet-facing servers on ports 443 and 80 come first, then internal servers to block lateral movement.

After patching, ASP.NET machine keys should be rotated and IIS or the host restarted to apply the change, which CISA and the analysis firms describe as the best remediation for environments that may have been affected. If patching is impossible immediately, web application firewall rules serve as a temporary control only, not a substitute for the update.

Log hunting should follow: long paths containing multi-dot segments, cookieless session tokens, encoded Unicode delimiters, and unexpected invocations of the vbc.exe compiler from inside the w3wp.exe worker process. That last sign is what investigators look for on the server itself.

One detail matters to anyone running old systems: Kudelski Security reported that Microsoft listed no update for Windows Server 2012 or 2012 R2, meaning those should be treated as affected with no available fix, and moved to newer hardware or isolated.

### The wider context

The flaw arrives in a week crowded with security warnings: the US National Security Agency called on December 2 for a faster move to post-quantum cryptography after Anthropic and OpenAI disclosed findings about weaknesses in some encryption used today. The two subjects are technically different, but the message is the same: the infrastructure the internet depends on is being patched more slowly than it is being exploited.

### My view

The real story here is not the 9.8 score but the time gap: an update on the 8th, exploitation recorded the same day, a federal deadline four days later. That gap has become the new normal, and organisations no longer have the time to test updates in stages the way they did years ago.

More importantly, the flaw lives in a component many organisations do not know they run. An old application built a decade ago, or a mail portal nobody remembers installing, is enough to be an entry point. What worries me most in our region is that many of these systems are managed without a clear record of what runs on them, so they go unpatched not through negligence but because nobody knows they exist.

I would advise administrators to do two simple things before the week ends: inventory everything running on IIS in their network, and upgrade what faces the internet first. That inventory helps with this flaw and every one after it, and it costs less than any security product they will buy later.

### Read this article in Arabic: النسخة العربية من هذا التقرير
