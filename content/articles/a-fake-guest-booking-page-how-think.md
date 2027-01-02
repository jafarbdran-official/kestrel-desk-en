---
title: "A fake guest-booking page: how think tanks are targeted in the language of press invitations"
date: "2026-12-18"
category: "Tech News"
sections: ["Cyber Warfare"]
slug: "a-fake-guest-booking-page-how-think"
summary: "On 17 December the cybersecurity firm Iru published a report on an espionage campaign it attributed with moderate confidence to a group linked to the Iranian government, targeting researchers and former officials through sites resembling CBS News and the Atlantic Council, including fake guest-booking and meeting-registration forms."
cover: "/assets/covers/a-fake-guest-booking-page-how-think.webp"
tags: ["Tech News"]
---
On 17 December the cybersecurity firm Iru published a report on an espionage campaign it attributed with moderate confidence to a group linked to the Iranian government, targeting researchers and former officials through sites resembling CBS News and the Atlantic Council, including fake guest-booking and meeting-registration forms. The report, covered by CyberScoop and DFIR Wire, describes a campaign the firm calls RandApp and says it delivered a backdoor known as DotNetAgent, with delivery dates going back to July.

What deserves attention is not the malware but the lure. A researcher at a think tank, or a former official who appears on television, is invited regularly to comment in the media. In wartime, news desks and policy centres look for Iran experts, so genuine invitations arrive often. Among them comes one from a site that looks like CBS News and asks the recipient to fill in a guest-booking form. Nothing about its shape differs from the invitations they receive every week.

According to the report, the campaign built pages resembling CBS News and the Atlantic Council, and later used the first to host a fake guest-invitation form. Iru researcher Cristian Molina wrote that the firm assesses "with high confidence that the campaign was built to reach think-tank fellows, former officials, and outside experts whom news outlets ask for comment", and that both lures centred on invitations to guests. CBS News, the Atlantic Council and the RAND Corporation confirmed they have no affiliation with the campaign, according to the firm.

The name RandApp comes from a file the fake sites serve to Macs. That is not a random choice: researchers and policy fellows use Macs heavily, and surveillance software on macOS is less common than on Windows, so a target's expectation of risk is lower.

### The timeline: infrastructure follows the war calendar

The most important part of the report is its dates. Registration of the campaign's domains began on 17 February, shortly before the US-Israel strikes on Iran began, and continued through late July. Further activity came on 20 May, while a US naval blockade of Iranian ports and a ceasefire were both in force. VirusTotal first saw a RandApp build on 5 July, three days before the ceasefire collapsed. Molina wrote that "the campaign's infrastructure tracks the war calendar".

That sentence is the analysis. An ordinary criminal campaign picks targets by money; an espionage campaign tied to an intelligence service picks them by that service's need at a particular political moment. Registering domains before the strikes implies preparation, and building in July implies someone wanted access to experts at the moment their opinion became valuable. The pattern does not prove who is behind it, but it explains why this deserves more seriousness than an ordinary phishing incident.

Why "paste this command" is worse than "click this link"

The technique used here is known as ClickFix, or "paste to fix". The guest-booking page does not ask for a password. It asks for something that looks technical and necessary: open Terminal, or the Windows Run box, and paste the following command to confirm the booking or enable the meeting. What happens next is that the command downloads the backdoor and runs it with the user's own privileges.

This method bypasses much of the protection built around links: no file is downloaded with a click, no browser warning appears, no attachment is scanned. The command looks to the user like a legitimate technical step, which is why it works. Iru's advice is explicit: security teams at think tanks, policy organisations and media outlets working on Iran policy should treat any meeting or guest-booking page that asks visitors to paste a command into Terminal or the Run box as malicious.

The campaign as described targets an English-speaking environment, but the model copies directly into Arabic. Research centres in Beirut, Amman, Doha and Cairo, journalists covering Iran and the region, and former officials who appear on television all receive interview invitations and registration forms. What separates them from the American target is language, not logic.

There is an extra layer in this region: many of these institutions work with small budgets, no dedicated security team, shared devices, and researchers who use personal accounts for work. That makes the lure itself more effective, because the person receiving the invitation is also the person deciding whether the link is safe.

Four measures work for a small research centre as well as a large institution. First, a written rule that any guest or meeting invitation is verified through a channel known in advance, not through the link itself: the coordinator's phone number, the organisation's official site, a known email address. Second, a ban on pasting commands as policy, and training for researchers that any page asking for a command in the terminal is an attack. Third, separating sensitive work devices from everyday browsing, and running protection on Macs as well as Windows. Fourth, watching for suspicious domains using the names of media organisations and think tanks, because registering them weeks in advance is what makes the lure possible.

No server was breached here and no mass password theft took place; the victim's profession was used as the weapon. Someone accustomed to being invited to comment will not find another invitation strange. Defence in this kind of attack does not come from a firewall but from one habit: verifying through a known channel before any click or paste. Anyone who thinks the danger starts when they see an odd file should know that today it starts when they see an invitation that looks ordinary.

Read more: A government mailbox delivers a human trap: how StormBamboo borrowed a Nepalese government's trust to hunt Tibetan organisations · Device-code phishing: 468 rogue devices across 305 organisations in Microsoft 365, and a password reset does not evict the attacker · Six years for a Scottish hacker who stole 11.6 million dollars in cryptocurrency using impersonation texts and hijacked phone numbers
