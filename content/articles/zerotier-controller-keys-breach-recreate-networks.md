---
title: "ZeroTier: a zero-day in an old platform may have put customers' network keys in an attacker's hands"
date: "2026-12-31T23:05:10+03:00"
category: "ثغرات وبرمجيات"
slug: "zerotier-controller-keys-breach-recreate-networks"
summary: "ZeroTier, a virtual networking provider, said it detected unauthorised access to its systems on 21 December, that preliminary findings showed the access took place between 18 and 22 December, and that it covered its internal network, databases and limited billing data, and potent"
cover: "/assets/covers/zerotier-controller-keys-breach-recreate-networks.webp"
tags: ["ZeroTier", "virtual networks", "controller keys", "zero-day", "unauthorised access", "infrastructure", "two-factor authentication"]
---

ZeroTier, a virtual networking provider, said it detected unauthorised access to its systems on 21 December, that preliminary findings showed the access took place between 18 and 22 December, and that it covered its internal network, databases and limited billing data, and potentially code repositories. In its update on 26 December it said initial root cause analysis points to a previously unknown zero-day vulnerability in the Legacy Central codebase, and that it has patched it.

The company added that it rotated all credentials and security keys, deployed new servers, increased security monitoring, and is working with external forensic specialists and law enforcement. The Hacker News reported the details on 31 December, and SC Media and CyberInsider carried reports on 28 and 25 December.

The most important sentence in the disclosure is the one about keys. The company said it determined during the investigation that the threat actor "could have accessed" ZeroTier-hosted controller keys, that it cannot confirm whether they were accessed, that it has no evidence of this, and that it is monitoring for indicators. That wording should be read slowly: it is neither a denial nor a confirmation, but an admission that the key was within reach.

Why does that key matter so much? In a ZeroTier network, the controller is the authority that decides which device is admitted. Holding the controller key means being able to modify a customer's network configuration and add an unauthorised device to it. The attacker therefore does not need to break the customer's firewall, only to enrol a device in a network that everyone inside already trusts.

That is why the company asked customers to recreate their networks and migrate all devices, reset their two-factor setup and enrol again, and monitor accounts for unrecognised devices, administrators or settings. The technical reason is that a network's ID cannot be changed: there is no way to re-key an existing network, so the only route is to create a new one with the same settings and move the devices across. The company raised network limits so customers can run old and new side by side during the migration.

The distinctions the company drew matter too, because they map the boundary of the damage. Its hosted root servers were unaffected because they are managed separately. Self-hosted controllers were unaffected because their keys were never held by ZeroTier. Traffic passing through networks is end-to-end encrypted and cannot be read by the company. The ZeroTier One software and protocol were unaffected, so this was not a supply chain attack on the code. What may have leaked is not the content of communications but network membership.

That is the difference the reader should hold on to: in many incidents the danger is data being read, while here the danger is a new device being admitted into an internal network. An admitted device does not necessarily read what crosses the network, but it can reach the services that trust the network: admin panels, file servers, camera systems, industrial controllers, because those systems do not ask who you are but which network you came from.

The technical precondition deserves a pause: the flaw was not in the protocol or the encryption, but in the "legacy" codebase of a web platform. The layer that took the attacker to the keys was an old page that was neither updated nor removed, while attention was all on the modern product. The pattern repeats: systems nobody uses any more stay connected, drop off the inventory, and remain the way in.

So who is actually exposed? Not everyone who used the network once, but every organisation that relies on hosted controllers as its permanent connectivity fabric: small offices linking branches, service providers managing networks for many clients, and possibly links between operational technology or monitoring systems. The party that thinks it is safe is anyone who says their traffic is encrypted, which is true, but forgets that encryption protects content, not membership.

The defender's decision starts with classifying what you hold. If the network links admin panels or operational devices, the controller is not an administrative service but the key to everything on the network, and should be treated that way. The practical steps: inventory networks and devices, create new networks and move devices rather than just changing a password, re-enrol two-factor, and then examine membership logs for devices that appeared between 18 and 22 December and are no longer there today.

There is a deeper question to settle before the next incident: should the key to your network sit with someone else? The company says self-hosted controllers were unaffected because the keys were never with it. That makes hosting a security decision rather than a convenience decision, and anyone connecting sensitive systems over a hosted network accepts that the root of trust lies outside their walls. That is fine when the choice is conscious; the risk is in making it without knowing.

The lesson that recurs in every incident of this kind: when a vendor says it "cannot confirm" that your keys were stolen, the right answer is not to wait for confirmation but to act on the possibility. A key that may be in someone else's hands is not your key any more.
