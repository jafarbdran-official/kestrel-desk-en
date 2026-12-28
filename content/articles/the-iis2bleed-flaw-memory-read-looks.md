---
title: "The IIS2Bleed flaw: a memory read looks minor until an encryption key appears inside it"
date: "2026-12-18"
category: "Vulnerabilities"
slug: "the-iis2bleed-flaw-memory-read-looks"
summary: "On 16 December, Microsoft updated its advisory for a flaw in the HTTP.sys driver inside the Windows kernel to say it had \"reliable evidence\" of exploitation as of that date. The flaw is tracked as CVE-2026-145705 and known as IIS2Bleed, carries a score of 7.5, and had been patched in December's Patch Tuesday release, according to SecurityWeek."
cover: "/assets/covers/the-iis2bleed-flaw-memory-read-looks.webp"
tags: ["Tech News", "Vulnerabilities"]
---
On 16 December, Microsoft updated its advisory for a flaw in the HTTP.sys driver inside the Windows kernel to say it had "reliable evidence" of exploitation as of that date. The flaw is tracked as CVE-2026-145705 and known as IIS2Bleed, carries a score of 7.5, and had been patched in December's Patch Tuesday release, according to SecurityWeek. The site also reported that the US Cybersecurity and Infrastructure Security Agency added it to its Known Exploited Vulnerabilities catalog and ordered federal agencies to patch before 19 December.

In its technical classification the flaw is an out-of-bounds read: the attacker reads memory that is not theirs, remotely and without authentication, from a process running with higher privileges than theirs. This class of flaw has a misleading reputation. It is read as an "information leak" and therefore placed last on the priority list, when it is in fact the theft of secrets. What the attacker reads is not passing text but the memory contents of a server running a web application.

Researchers from HWG Sababa and Equixly, Pietro Foroni, Daniele Farronato and Alessio Dalla Piazza, said the flaw allows the leaking of machineKeys, the key IIS uses to sign session state, along with database connection strings, cached files, and other users' page content. On 8 December they published technical details and a working demonstration of exploitation, according to SecurityWeek.

The sentence that lifts the flaw from "moderate" to "severe" is this: the leaked key is the one that protects the state object that ASP.NET deserializes on every request. Whoever holds the key can craft correctly signed state, and whoever can do that can drive the server to deserialize data of their choosing, a path that ends in remote code execution. A flaw read as a memory read becomes the first step in a chain ending in full control of the server.

The direct technical cause is more precise than the word "bug". According to the researchers' description, there is a stale range count in HTTP.sys: after discarding an unsatisfiable range, the driver still uses the original count to build the response, so the extra part of the response extends beyond the file buffer into adjacent memory. The error is in the accounting, not in identity verification, which is why no password and no firewall protects against it.

The exposed population is not every IIS server but applications that use HTTP.sys to serve HTTP/2 or HTTP/3 traffic with range processing, meaning requests that ask for part of a file. That is precisely the function media, file and report sites need, and those are often open endpoints with no user account, because their job is to hand a file to any visitor. Anyone who thinks their server is out of danger because it does not expose IIS to the world should ask one question: does it serve ranged files over HTTP/2?

The flaw has a context that makes it more dangerous than it looks. It appeared in the news alongside two others: CVE-2026-142748 in .NET Framework, known as NemesIIS, and CVE-2026-105519 in IIS, exploited as a zero-day. ConnectWise said attackers began scanning for exposed servers on 11 December, and Health-ISAC published a report the same day mentioning "a member report of active exploitation" of the flaw. According to the German site heise, a worm is already spreading through NemesIIS.

That timeline means the exposure window did not open on the day the patch shipped but on the day the working exploit was published, 8 December. Whoever patched on Patch Tuesday was protected from the exploitation that followed; whoever patched after 16 December had left the door open for at least eight days to a published tool, and to scanning that began on the 11th.

The decision a system administrator needs does not end at patching. The first step is immediate patching, and federal agencies are required to do it before the 19th. The second step matters more: treat every secret that passed through that server's memory as exposed, starting with the machineKeys. Rotating the machineKey means every existing session state becomes invalid, an annoying measure because it logs users out, which is why it is usually postponed, and which is exactly what an attacker relies on.

The third step is hunting the logs for the chain: requests carrying odd or overlapping range headers, then later requests carrying correctly signed state the application did not create, then unusual activity from the web service process. The fourth is restricting the server's access to trusted networks where possible, because the flaw is exploited remotely without an account.

For anyone who cannot patch immediately, the alternative SecurityWeek cited is disabling HTTP/2 and HTTP/3 in HTTP.sys, with an explicit warning: applications that depend on those protocols will stop working. That is a real engineering choice rather than a magic fix, because it trades security exposure for an outage, and the decision belongs to whoever knows which service runs over which protocol.

The scoring deserves a pause. A 7.5 is rated "high" rather than "critical", yet CISA listed it and required patching within two days. The reason is that the score measures the flaw's own impact, not its impact inside a chain. A flaw that hands over a key opens other doors, and its effect is not measured by what it does but by what others do because of it. This is a standing weakness in scoring systems that are read as if they were decisions.

What remains unknown should be said: how many servers were actually exploited, whether the stolen key was used to execute code before patching, and who is behind the exploitation. Microsoft has not published detailed indicators, and CISA said nothing about the attackers' identity. What is established is that a read flaw in a web service kernel became a path to code execution, and that patching closed the path without closing the possibility that someone already walked it.

Read more: A stolen identity-signing key: why upgrading VMware is not enough after the vCenter flaw was exploited · Twenty-two flaws in a single day: what it means when the exploited-vulnerability catalogue fills with flaws four years old · Twelve flaws in five days and nine three-day deadlines: what the US agency calendar is actually measuring
