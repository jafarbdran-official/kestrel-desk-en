---
title: "GL.iNet admits using reverse shells on customer routers during breach response"
date: "2026-12-06"
category: "Vulnerabilities"
slug: "glinet-admits-using-reverse-shells-on"
summary: "GL.iNet has confirmed it opened reverse-shell connections to customer routers while responding to a November security breach, using an IP address that researchers had earlier flagged as suspicious, according to BleepingComputer."
cover: "/assets/covers/glinet-admits-using-reverse-shells-on.webp"
tags: ["Tech News", "Vulnerabilities"]
---
### Background

In November, hackers exploited a flaw in the GoodCloud remote management platform to infect customer routers and KVM devices with custom malware. Customers and researchers found infections and root-level reverse shells to 170.39.226.219, which was believed to belong to the attackers.

Researchers at RemoteToHome Consulting reported suspicious activity on 152 of 183 routers they examined, including 24 with root-level reverse shells, 47 with an older persistent backdoor and 81 with evidence of remote command execution.

### The company admission

In a December 4 update, GL.iNet said connections to the same address between November 20 at 19:13 UTC and November 21 at 12:57 UTC, including reverse shells, were part of its own investigation and remediation, and that port 5088 was used for device repair. It acknowledged the connections may have triggered security alerts.

The disclosure raises questions about how the company reached customer-owned devices remotely, whether users authorized it and whether it exposed the devices to extra risk.

My view: even if the aim was repair, root-level access without clear consent weakens trust. Owners of these devices should check their logs and update their firmware.
