---
title: "Not a server breached but a relationship: how Russian intelligence tries to take a Finnish official's Signal account"
date: "2026-12-18"
category: "Tech News"
sections: ["Cyber Warfare"]
slug: "not-server-breached-but-relationship"
summary: "On 17 December, Finland's Security and Intelligence Service said Russian intelligence services had tried to hijack the Signal accounts of Finnish government employees working on foreign and security policy, according to Associated Press."
cover: "/assets/covers/not-server-breached-but-relationship.webp"
tags: ["Tech News"]
---
On 17 December, Finland's Security and Intelligence Service said Russian intelligence services had tried to hijack the Signal accounts of Finnish government employees working on foreign and security policy, according to Associated Press. The agency was reported saying that "intelligence-gathering in instant messaging applications has increased in 2026, targeting employees of the Finnish government and societal influencers".

The announcement deserves attention because it describes a shift in the target rather than the tool. Encrypted apps have not been broken in this kind of operation; another weakness was used instead, the account itself. An app that encrypts messages does not protect its user from being persuaded to hand over a verification code, to approve a new linked device, or to open a link that steals the session. The result is that the conversation stays encrypted in transit and the attacker reads it from inside the account.

The technical condition that makes this possible is that linking a device is the legitimate way to read messages, and it depends on a code sent by text or call. That design is sound in principle, but it makes the code a target. Whoever can persuade an official to read out a code, or impersonate a telecoms company asking for an update, can link a new device and read everything afterwards with no technical fault appearing.

The people exposed are not an ordinary employee but a specific group: those working on foreign and security files, who know journalists and researchers, and who use encrypted apps for work. That group usually believes it is protected because it uses an encrypted app, and that is the problem: trust in the app displaces trust in procedure. Encryption protects content from the network; it does not protect an account from its owner.

Another layer concerns the devices themselves. An account on an encrypted app can be read from a second device added with the owner's approval, or from an unencrypted backup on an office computer. So the question "is the app secure" is incomplete; the right question is where my messages are read, and who can add a device to them.

The decision for a government body comes down to four items. The first is a total ban on handing a verification code to anyone, stated plainly: nobody needs your code, not the telecoms company, not a colleague, not a manager. The second is passkeys resistant to phishing instead of text codes, because they protect against lookalike sites and against calls that ask for the code in a confident voice. The third is an alternative verification channel known in advance for any urgent request. The fourth is training staff to expect danger in a calm call rather than a dramatic message.

The disclosure deserves a pause, because the agency chose to announce rather than keep it to an internal warning. The announcement helps employees first, because it tells them they are targeted, and the public second, because it shows the war is not only on the battlefield. But it also helps the adversary, because it says what the West knows about his methods. Weighing those benefits is a political decision, and the Finnish agency decided the first outweighs.

A further point is that targeting does not stop at the employee. A conversation that is read contains other people's names, dates and reports, and whoever reads it gains a map of the institution's relationships. That is why breaching one account in a small body can equal breaching ten in a large one: an account's value is measured by whom its owner knows, not by their rank.

The second forgotten group is the journalists and researchers who speak with those officials. If the account is the target, the other party to the conversation is also at risk, and may not work for the government or know they are targeted. The lesson is that source security does not end at the app but at the device that receives the message and the person who reads it.

What is not known should be said: the agency has not disclosed how many accounts were targeted or how many were hijacked, how contact with the victims was made, or whether any attempts succeeded. What is established is that a European state said officially that another state's intelligence is targeting its employees' accounts on an encrypted app, that this targeting increased this year as reliance on encrypted messaging grew, and that the broader lesson is that the strongest encryption does not protect against a person persuaded to open the door. The difference between an agency that warns its staff and one that hides it is the difference between one victim and a chain of them, and the targeting that is announced is usually a small part of a wider one that is not.

Read more: Device-code phishing: 468 rogue devices across 305 organisations in Microsoft 365, and a password reset does not evict the attacker · When the value of an intrusion is measured in days: how the Philippine Coast Guard became a target of espionage · Six years for a Scottish hacker who stole 11.6 million dollars in cryptocurrency through impersonation and phishing messages
