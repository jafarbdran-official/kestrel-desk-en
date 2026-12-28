---
title: "A call from \"IT support\": how an intruder got into Nova Scotia's government"
date: "2026-12-18"
category: "Tech News"
slug: "a-call-from-it-support-how-intruder-got"
summary: "On 17 December the government of the Canadian province of Nova Scotia published a statement saying an unauthorised actor posed as information technology support staff and misled a public-sector employee into clicking a link, gaining access to an internal government system."
cover: "/assets/covers/a-call-from-it-support-how-intruder-got.webp"
tags: ["Tech News"]
---
On 17 December the government of the Canadian province of Nova Scotia published a statement saying an unauthorised actor posed as information technology support staff and misled a public-sector employee into clicking a link, gaining access to an internal government system. The statement said this was human error, that government cybersecurity teams responded, investigated and contained the intrusion, and that the method used to gain access has since been closed.

The statement says that based on the investigation to date, no personal information, including health information, was taken, and that the documents accessed were government operational data. But it adds that Nova Scotia Health and IWK Health are working with the government and cybersecurity specialists to determine whether health information was accessed or copied, and that if the investigation finds personal health information was compromised, affected people will be notified as quickly as possible.

The most important line concerns the attacker: "Individuals claiming to represent a hacker ransomware group have contacted the government. The Province is taking their claims seriously, and it is part of the investigation. The government does not negotiate with ransomware actors." The statement notes the department worked with the Canadian Centre for Cyber Security and that the incident was reported to Halifax Regional Police.

This was not a zero-day exploit and not a flaw in a program. Someone contacted a government employee, said they were from IT support, and persuaded them to click a link. The technique is helpdesk impersonation, and it is among the most effective in the world because it does not target a device but a habit: the employee who has learned to cooperate with IT, to open what it sends, and to follow instructions.

Because the government calls it human error, the first instinct is to blame the employee. Blame is not analysis. The right question is how an outsider was able to convince an employee he was from IT support. The answer usually lies in three procedural gaps: no standard way to verify a caller's identity before a request, permission for an external link to open an internal login page, and insufficient authentication on the account that was reached.

First, verify identity before support. Any organisation that receives a call from "IT support" needs a known procedure: an internal number to call back, a ticket reference, an authenticator prompt. The procedure must be written and taught, not improvised by the employee.

Second, links that open login pages. When an employee clicks a link that opens a login page resembling the organisation's own, the password leaves. The answer is not only "do not click links" but phishing-resistant sign-in: physical security keys or FIDO standards, which do not send a secret that can be captured by a fake site.

Third, network separation. The government says the data reached was operational, and that it is now checking whether health information was touched. That implies access from an administrative system to health systems is either not fully cut or not yet understood. In any government, there should be a boundary between the administrative network and health systems that is crossed only with specific, logged permissions.

### Transparency: what the statement got right and what came late

The statement is good on one point: it separates what is known from what is not, does not say "no risk" but says "no personal information taken based on the investigation to date", and explains what will happen if the conclusion changes. That is the right way to handle an incident that is not over.

But it came on 17 December, and the access happened on 30 November. Seventeen days between intrusion and public statement. Some of that time is necessary for containment and investigation, but part of it can be cut with a short initial statement: an incident occurred, we are working on it, we will publish what we know. A citizen reading about an incident seventeen days later is entitled to ask what was happening in between.

### "No negotiation": a correct decision that needs explaining

The government saying it does not negotiate with ransomware actors is standard policy for many public bodies, and it is logical: paying does not guarantee deletion and encourages attacks elsewhere. But announcing it needs a companion explanation of what happens instead: is there a recovery plan from backups, how long will restoring services take, and were potentially affected people told in advance so they could watch their accounts?

One question the statement does not answer: did the group that contacted the government offer any evidence that it is inside the systems? A ransomware group's claim is not proof, and contact does not mean stolen data exists. The government treats the claim as part of the investigation, which is correct, but the public should understand that "a ransomware group says" is not "data was stolen".

### What government bodies in the region should do

The region is going through a broad digital transformation of public services, and what happened in Nova Scotia repeats word for word in Arabic: a caller says he is from the ministry's technical support and asks an employee to open a link to update their details. Four steps cut the risk: one standard procedure for verifying a caller's identity, phishing-resistant sign-in keys for all staff, clear permission boundaries between administrative and sensitive service systems, and a ready first statement published within 24 hours. A state that waits two weeks to say something happened loses trust it could have kept with two sentences.

Read more: The invoices stop before production does: how a ransomware attack on Switzerland's Abacus halted document exchange for thousands of companies · A government mailbox delivers a human trap: how StormBamboo borrowed a Nepalese government's trust to hunt Tibetan organisations · Ransomware victims rise 60 percent while payments fall from half to under a fifth
