---
title: "An infected backup is not a backup: what Korea's filing revealed about the LG attack"
date: "2026-12-18"
category: "Tech News"
slug: "an-infected-backup-is-not-backup-what"
summary: "On 17 December a KISA incident report submitted by LG Electronics became public, obtained by lawmaker Kim Jang-kyom of the National Assembly's Science, ICT, Broadcasting and Communications Committee. The report says the ransomware attack reached not only internal servers but also the backups meant to restore them."
cover: "/assets/covers/an-infected-backup-is-not-backup-what.webp"
tags: ["Tech News"]
---
On 17 December a KISA incident report submitted by LG Electronics became public, obtained by lawmaker Kim Jang-kyom of the National Assembly's Science, ICT, Broadcasting and Communications Committee. The report says the ransomware attack reached not only internal servers but also the backups meant to restore them. That single sentence deserves an article, because it overturns the assumption many managers build their strategy on: we have a backup, so we are protected.

This is not the LG Energy Solution incident that halted production at 15 plants two weeks ago. It is a separate case involving LG Electronics, and Korea's Ministry of Science and ICT judged the incidents at LG Electronics, LG CNS and LG Energy Solution to be related, forming a joint public-private investigation team on 11 December.

According to the report, the ransomware spread through cloud PCs belonging to an affiliate into internal servers and into LG Electronics' own work-related cloud PCs, which are virtual desktops streamed from a central data centre. The report states that recovery backups were infected as well.

The timeline is specific. LG Electronics logged the incident at 8:43 PM on 7 December and detected it at 9:54 PM, a gap of one hour and 11 minutes. Earlier that same morning the company had told executives and employees that cloud PC services would be suspended for security inspections. LG CNS, which runs work-related cloud PCs across LG Group affiliates, saw unusual activity on a management server at 11:42 AM on 6 December, roughly 33 hours and one minute before LG Electronics recorded damage. After finding that administrator passwords for management servers and storage devices had been changed, it blocked and isolated the affected systems. On 7 December LG CNS said systems at some affiliates had been restored and were working; that evening LG Electronics suffered the ransomware damage.

Thirty-three hours between an anomaly on a management server and recorded damage at an affiliate. That gap is not an administrative detail; it is where the failure sits. In networks that share one management layer, the risk is not in each company separately but in the layer from which all of them are managed. A management server holding the passwords for management servers and storage devices is the key that opens every door, and whoever reaches it does not need to breach each company, only to change passwords and move.

This is where cloud PCs matter. A virtual desktop looks to the user like a separate machine, but it is a session on a central server. If those sessions are administered at the same level as the servers themselves, moving from one machine to another needs no new phishing, only a permission. That is why the report describes spread through cloud PCs at an affiliate: the path was not a flaw in an application but excessive trust in a shared layer.

The most practical finding is that the backups were within the scope of the infection. This happens when backups sit on the same network, are administered with the same accounts, and are stored on devices reachable from the same console. In that case the backup is not a safety net but a second copy of the problem.

The test that separates the two states is simple: can an attacker who holds administrator rights on the network delete or encrypt the backups? If the answer is yes, the backup is not a backup in any security sense. One that works lives under separate authentication, in an account not used for daily work, ideally immutable for a set period or entirely offline. And the real test is not "do we have a copy?" but "have we restored from it, from scratch, how long did it take, and did we avoid using the administrator account to do it?".

The filing leaves two questions open, according to DFIR Wire's account: whether LG Electronics was among the affiliates whose systems were restored on 7 December, and whether the restoration process itself helped spread the ransomware. The second is entirely legitimate. Bringing an encrypted or compromised system back online can reconnect it to shared infrastructure, and if the copy it was restored from was infected, restoration becomes reinfection.

A recovery plan is therefore not one technical step but a decision about order: which system returns first, to which network it connects, who verifies it is clean before it is connected, and who has the authority to stop the restoration if new signs appear. Companies that plan recovery by business importance alone discover mid-incident that the correct order is by cleanliness, not importance.

### What an organisation running virtual desktops should do

Five steps, all of them possible before an incident. First, separate the virtual desktop management layer from the work network and reach it only from a dedicated management network with strong authentication. Second, do not store storage-server passwords in the same system from which everything is managed, because that turns one breach into a total one. Third, back up under separate authentication, with one copy immutable or offline. Fourth, run a documented restore test with a measured time, because a plan that has not been tested is not a plan. Fifth, monitor for mass encryption, since ransomware is usually detected from a pattern: files changing fast, new extensions, services stopping.

This incident is not Korean and not about one company. The Arab region is moving quickly to virtual desktops and cloud computing in banks, telecoms and government, and many of these projects are run on a budget focused on performance and cost, leaving the management layer as the last item in the contract. The Korean case says the management layer is the first item: whoever controls it does not need to breach everyone, only to administer everyone. And a backup administered from the same place is not a backup but a promise that breaks at the worst possible time.

Read more: LG Energy halted 15 plants in six countries for three and a half days: the shutdown was an information problem, not a firewall problem · LG Energy Solution halts production after suspected cyberattack, resumes at 7 of 15 plants · South Korea Hwasun hospital finds signs of a ransomware attack after a system outage
