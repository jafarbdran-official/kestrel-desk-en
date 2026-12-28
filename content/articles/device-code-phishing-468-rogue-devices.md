---
title: "Device-code phishing: 468 rogue devices across 305 organisations in Microsoft 365, and a password reset does not evict the attacker"
date: "2026-12-12"
category: "Tech News"
slug: "device-code-phishing-468-rogue-devices"
summary: "Attackers registered 468 rogue devices inside Microsoft 365 environments at 305 organisations during a November phishing campaign that touched 326 user identities, according to researchers at Huntress, whose findings IANS reported on 10 December. The important thing about the campaign is not its size but that changing the password was not enough to remove the attackers."
cover: "/assets/covers/device-code-phishing-468-rogue-devices.webp"
tags: ["Tech News"]
---
Those small details are what make detection possible: a strangely named device appears in the device list, IT never registered it, it is not used from a known office, and it starts reaching files its owner never opened. But detection requires that someone is looking and that there is a reference list of permitted devices.

Wolfgang Goerlich of IANS explains why the technique is spreading: as organisations adopt phishing-resistant factors such as FIDO2, attackers shift to alternative legitimate sign-in paths, and the device-code flow is one of the most prominent. Jeff Brown, also of IANS, adds that the employee really does sign in on Microsoft's genuine page and unwittingly approves a session someone else started, and that a password reset returns the employee to work while the attacker's device stays registered, so the employee thinks the incident is over while the security team holds no evidence of it.

IANS recommends three measures: restrict device-code authentication where it is not needed, audit suspicious device registrations, and include rogue-device removal in incident response procedures. The third is the most neglected in practice, because most teams treat the account and not the device.

What makes this class of attack troubling is that it needs no vulnerability. There is no Microsoft flaw to patch and no server misconfiguration to fix; the flow works as designed and the user did what they were asked. The only defence is policy: who may use this flow and who may not. An organisation that does not know today whether it permits it at all is exposed without knowing. And a campaign that hit 305 organisations in a single month is an automated mechanism, not a manual operation aimed at one company.

In practice, any organisation using Microsoft 365 should do one thing this week: open the registered device list in Entra ID and compare it with what it knows. Every device whose registrant and purpose you cannot explain deserves scrutiny. Then review the conditional access policy to restrict the device-code flow to the applications that genuinely need it, and block the rest.

For an ordinary user the rule is simple: do not enter a code someone else sent you into a sign-in page, and do not approve a session you did not start. The Microsoft page may be entirely genuine, and that is exactly why the campaign works. Safety here comes not only from caution about links but from one question: who started this process?

The deeper lesson is that two-step verification is no longer a sufficient guarantee by itself. The attacker now benefits from the second factor, because they do not steal the password; they ask the victim to use it on their behalf. That is why serious security thinking is moving beyond the password: binding the session to a known device, shortening token lifetimes, and watching what happens after sign-in rather than only before it.
