---
title: "WhatsApp on iPhone: an account sending messages in your name, a clean Linked Devices list, and no warning"
date: "2026-12-27"
category: "Vulnerabilities"
slug: "whatsapp-zero-click-ios16"
summary: "Over a few days in May 2026, people in Italy began receiving messages from acquaintances asking them: why are you asking me for a bank transfer? The question was fair, because the messages did come from their numbers, from their own WhatsApp accounts, and they had written nothing. What was stranger is that when they opened the Linked Devices section of the app they found no unfamiliar device, no n"
cover: "/assets/covers/whatsapp-zero-click-ios16.webp"
tags: ["WhatsApp", "iPhone", "zero-click", "Apple", "phone security", "financial fraud"]
---

Over a few days in May 2026, people in Italy began receiving messages from acquaintances asking them: why are you asking me for a bank transfer? The question was fair, because the messages did come from their numbers, from their own WhatsApp accounts, and they had written nothing. What was stranger is that when they opened the Linked Devices section of the app they found no unfamiliar device, no new session, no trace of anyone who had got in. An account working from somewhere else, and a screen saying everything is normal.

Those cases reached Forenser, the Italian digital forensics firm, which published its analysis on 22 May 2026, and were later taken up by national response bodies: Spain's national cybersecurity centre published an analysis on 28 August 2026, a Thai agency issued a warning on 26 May 2026, and specialist outlets that track vulnerabilities followed the case.

### What the investigation found

Forenser collected cases similar to a striking degree. All were iPhones, from the 8 to the 14, including the X, XR, XS, 11, SE, 12 and 13, and all were running some release of iOS 16. The attackers wrote only to recent contacts, meaning the people the account holder had spoken to in the preceding period, and did not reach older or archived conversations. They asked for bank transfers. And none of the account holders reported doing anything that would allow access: no code scanned, no verification code shared, no device paired.

That is what separates the case from the known technique called ghost pairing, where an attacker persuades the victim to scan a code or send a verification code. Here there is no action by the victim at all, which is why the analysis concluded it was a zero-click attack, meaning the exploitation happens before the user sees anything he could refuse.

The technical evidence came from the system logs of a forensic copy of one device. Analysts found in the WhatsApp logs a continuous sequence of resync events, as if the app were renegotiating its session with WhatsApp's servers again and again. That is not normal behaviour; it is the trace of two endpoints competing for the same session, the owner's phone and another session trying to stay open. Alongside that, errors related to image processing appeared, a detail that would lead to the first vulnerability.

### The chain behind the hypothesis

The investigation linked the cases to a chain of two known vulnerabilities, both patched in 2025, though devices left on an old release of iOS 16 stayed exposed.

The first is Apple's, known as CVE-2025-43300, an out-of-bounds write inside the ImageIO component responsible for processing images, meaning a carefully built image can corrupt memory on the device. Apple said in its advisory that it was aware of a report that the issue may have been exploited in an extremely sophisticated attack against specific targeted individuals. It was patched in updates released in August and September 2025, including a release made for older devices that cannot move to newer versions of the system.

The second is WhatsApp's, known as CVE-2025-55177, which WhatsApp's advisory describes as incomplete authorization of linked device synchronization messages in the iPhone app before version 2.25.21.73, and before 2.25.21.78 in the business app and the Mac app, and which could have allowed an unrelated user to trigger processing of content from a URL of the attacker's choosing on the target's device. WhatsApp adds that it assesses this vulnerability, in combination with an operating system level vulnerability on Apple platforms, may have been exploited in a sophisticated attack against specific targeted users.

Read the two sentences together: a flaw that pushes the device to process content, and a flaw in image processing that turns into memory corruption. That is what chain means in this class of attack, where one flaw is not enough and two are combined to get past a step that used to protect the user.

### Why no unfamiliar device appeared

This is the point that confuses the victim and makes denying the incident easy. The Linked Devices section is built to show sessions that were paired in a known way, and here the session was not registered as a linked device in the usual sense, it appeared in the logs as a contest over the same session. So the absence of an unfamiliar device is not proof of innocence, it is part of how the attack works, and the practical lesson is that absence of a trace is not safety.

### Who is actually exposed

The first to be exposed is anyone holding an iPhone from the 8 to the 14 running iOS 16 who has updated neither the system nor the app. That is not a small group: devices such as the iPhone 8 and iPhone X cannot move to newer versions of Apple's system and stay on the 16 branch, which is exactly why Apple issued an update for that branch in September 2025. An old device, then, is not merely a slow device, it is one that stops receiving fixes unless its owner decides to install them.

The second group is anyone who thinks this concerns Italy. The cases were recorded in Italy because an Italian investigation firm is the one that collected them, not because the attack is Italian. The vulnerabilities were known worldwide, and the position of old devices in the Arab region is no different from anywhere else.

Those not exposed in the same sense are users of a recent iPhone with the system and app updated, and Android users, because the chain described concerns Apple's platform and the app on it. That does not make Android safe from everything, only that this particular attack does not apply to it.

### What the user does today

First and above all, update the system and the app. Updating WhatsApp alone is not enough if the first flaw is in the system, and updating the system alone is not enough if the second is in the app, which is why the advice to update both repeats.

Second, turn on two-step verification with a PIN inside WhatsApp. It does not stop this kind of exploitation, but it stops the most dangerous consequence later: the number being re-registered on another device.

Third, lock chats. Forenser's team observed that locked chats could not be read by the attacker, nor written to their owners, and that is reason enough to lock the conversations that carry sensitive information or work.

Fourth, expel the unauthorised session. Forenser says what appeared effective in the cases it examined was updating the app or installing it on a new device with a fresh authentication. That is the door through which the measure people circulate enters: signing in to the account from an Android phone and then returning to the iPhone, which in substance is a fresh authentication on another device. The important thing is to say it plainly: WhatsApp has not published this measure as a confirmed fix, and the source describing it is a forensic investigation of a limited number of cases, so it is recommended as a precaution and not as a guarantee, while updating the system and the app remains the confirmed measure.

Fifth, warn contacts. The victim usually does not know who received the messages, and the best thing to do is one clear message: if a message from my number asks you for money, it is not from me.

Sixth, for whoever receives the request: any request for a bank transfer over WhatsApp is verified by a direct phone call, not by replying in the same chat, because the reply may be read by the attacker without reaching the account holder. That point alone prevents a great deal of harm, because the whole chain ends at a bank transfer.

### What remains unknown

There are three things the available sources cannot settle. First, WhatsApp has not issued a statement confirming that the May 2026 cases are the same chain patched in 2025, and the link so far is a technical hypothesis built by a forensic investigation and relied on by a national response centre, not a confirmation by the company. Second, the party behind the attack has not been identified, and there is no official attribution. Third, what happened after entry is not fully documented: whether it was limited to recent chats, whether messages that were never written were read, and whether any trace survived the update.

In 2025, when the flaw was patched, WhatsApp said it had notified fewer than two hundred users it believed may have been affected, and Apple said the exploitation was sophisticated and targeted specific individuals. That places the attack in the category of targeting rather than wide spread, a distinction that matters to the ordinary reader: not every user is a target, but every user can close the door with an update that costs minutes.
