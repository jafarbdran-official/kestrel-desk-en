---
title: "Orlando Health: the AI tool did not break a wall, it tried to talk an employee into opening one"
date: "2026-12-27"
category: "Ransomware"
slug: "orlando-health-ai-helpdesk-attack"
summary: "Florida health system Orlando Health said it was defending against a cyberattack it described as coming from a tool called Artex, described as an AI-enabled hacking tool, and that it made a purposeful decision to take selected IT systems offline on the evening of 20 December to protect patients and staff, according to updates the system published on its website and coverage by BleepingComputer and"
cover: "/assets/covers/orlando-health-ai-helpdesk-attack.webp"
tags: ["Orlando Health", "United States", "artificial intelligence", "help desk", "healthcare", "incident response"]
---

Florida health system Orlando Health said it was defending against a cyberattack it described as coming from a tool called Artex, described as an AI-enabled hacking tool, and that it made a purposeful decision to take selected IT systems offline on the evening of 20 December to protect patients and staff, according to updates the system published on its website and coverage by BleepingComputer and Orlando stations.

In a 26 December update the system said that based on its investigation to date it believes the incident is contained, that it is working with consultants to obtain an attestation of a clean bill of health before beginning restoration planning with third-party application vendors including Epic, that its Florida emergency rooms are open, and that it continues to provide care. ClickOrlando reported that the system first acknowledged something was wrong on Monday, and that the MyChart patient portal was unavailable and later came back partly.

BleepingComputer reported that the system moved to pen and paper for some work, that it received approval from government agencies to use specially watermarked paper prescription forms temporarily, that Epic provided 400 Chromebooks during the outage, and that the system is requiring employees to reset passwords. WESH reported that three proposed class action lawsuits have been filed against the system, and that lawyers for current and former patients say in their complaints that intruders accessed sensitive information last November, which the system has not confirmed.

Danny Jenkins, head of Orlando-based security firm ThreatLocker, told WESH that Artex had recently targeted 750 of his company's users, that attackers tried to persuade employees to disable protections and did not succeed, and that his help desk was flooded with AI agents entering chat pretending to be people and trying to convince the team to reset passwords.

That account is the most important thing in the incident, because it fixes where the fight actually happened. The AI tool did not arrive at the network with a single flaw; it arrived where people work: the support chat, where an employee is asked to trust someone he cannot see and to do something with a large security effect, which is resetting a password. An attacker fluent in chat does not need to break a wall if he can convince an employee that he is the account holder.

The technical precondition that made this possible is not in the tool alone but in the design of the support process itself: identity checks through two or three questions anyone holding leaked data can answer, password resets as a fast routine step, and time pressure on an employee measured by chats closed. Add a tool that can try thousands of conversations quickly and in convincing language, and the weak point moves from technical to human and managerial.

Who is actually exposed? A patient or an employee of the system, in the sense that the first harm in an attack like this is not stolen data but interrupted care: postponed operations, imaging nobody can read, prescriptions written on paper. That harm did happen here for days and is confirmed, while the data question is not. Who thinks they are exposed and is not? Anyone who read the news and assumed his medical records were published, when the system said it has not disclosed whether patient information was accessed, has not disclosed a ransom demand, and has not named the first system targeted.

What an official at an Arab health or service institution should stop at is that the tool described as AI was built first as an open-source penetration testing framework released last July, meaning what we see is a legitimate tool reused by someone who is not. Immunity therefore does not come from knowing the tool's name but from procedures that do not change when the tool does.

The decision comes down to four points. First, a hard rule at the help desk that a password reset is never carried out over a channel where the requester speaks alone, but through a separate second check, such as a call to a number registered in advance or a code to a trusted device. Second, define what a support agent may never do, rather than asking him to "be careful", because care is not a procedure. Third, a paper operating plan ready and tested, because a hospital discovering on the day of the incident how to write a prescription on paper loses days. Fourth, an agreement in advance with system vendors on response times, since this system waited for an attestation before it could even plan restoration.

What we do not know yet: whether the attackers reached patient data, whether there was a ransom demand, which system was hit first, and whether the lawsuits' account of a November breach is right. The system points all updates to its website.
