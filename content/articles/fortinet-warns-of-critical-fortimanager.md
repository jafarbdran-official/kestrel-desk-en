---
title: "Fortinet warns of a critical FortiManager flaw exploited in the wild, and CISA sets a 13 December deadline"
date: "2026-12-12"
category: "Vulnerabilities"
slug: "fortinet-warns-of-critical-fortimanager"
summary: "Fortinet has warned customers that attackers are exploiting a critical authentication bypass vulnerability in FortiManager and FortiAnalyzer that lets an unauthenticated attacker execute code or commands through specially crafted HTTP or HTTPS requests. The flaw is tracked as CVE-2026-147577 and carries a severity score of 9.6 out of 10, according to BleepingComputer on 10 December."
cover: "/assets/covers/fortinet-warns-of-critical-fortimanager.webp"
tags: ["Tech News", "Vulnerabilities"]
---
The US Cybersecurity and Infrastructure Security Agency had added the flaw to its Known Exploited Vulnerabilities catalog and gave federal agencies until 13 December to address it. The flaw affects FortiManager and FortiAnalyzer versions 7.6.8, 8.0.1 and 8.0.2, and fixes are available in 8.0.3 or later and 7.6.9 or later. Fortinet said no virtual patch is available at this time, meaning an outer firewall cannot close the flaw on the device's behalf.

That detail is the most important in this incident. FortiManager is not an ordinary device on the network; it is the tool through which an organisation centrally manages dozens of Fortinet firewalls: policies, updates, accounts and traffic logs. Anyone who gets past its administrative interface login does not breach one device but reaches the key that opens the whole network, and can change policies, create accounts or disable protections without touching any firewall directly.

Fortinet's immediate fix is upgrading to the listed versions. For those who cannot upgrade now, it recommends restricting administrative access to a list of trusted IP addresses using local-in policies, configuring trusted hosts for all administrator accounts, or disabling HTTP and HTTPS administrative access. Together those measures mean one thing: keep the administrative interface invisible from the internet, because if it is visible it is an open target.

It helps to know the flaw was discovered internally by Fortinet Product Security team member Theo Leleu, according to the company. Large vendors find many of their own flaws, but they cannot always beat attackers to exploiting them. The difference between a quiet internal find and one that follows exploitation is the difference between a routine update and a crisis.

The most dangerous thing about this class of incident is that it cannot be seen. Users notice nothing, services run, policies look normal, because an attacker in control of the management tool can hide their traces in the logs themselves. That is why checking the integrity of administrative devices matters more than any other measure, and is harder at the same time.

The deeper lesson is that network security is now the security of the tools that manage the network. An organisation can buy the best firewall on the market and leave the management console that controls it exposed behind a single password. That is less a technical error than an error of priorities: protection is measured by what protects the tools, not by what the tools protect.
