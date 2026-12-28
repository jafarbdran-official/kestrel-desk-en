---
title: "Two flaws in self-hosted Jira let attackers read files without signing in, exploitation attempts are under way and 332 servers are exposed"
date: "2026-12-12"
category: "Vulnerabilities"
slug: "two-flaws-in-self-hosted-jira-let"
summary: "Two flaws in the version of Jira that organisations install on their own servers are seeing active exploitation attempts, and allow an unauthenticated attacker to read protected files inside the project management application. The flaws are tracked as CVE-2026-21606 and CVE-2026-21607, each rated 8.7 out of 10 under CVSS version 4, according to SecurityOnline and CyberPlux, citing official advisories."
cover: "/assets/covers/two-flaws-in-self-hosted-jira-let.webp"
tags: ["Tech News", "Vulnerabilities"]
---
Organisations run Jira on their own servers because they want control of their data, and often because the application is tied to internal systems. The files readable through this kind of flaw are not images or passing documents but configuration files inside the WEB-INF directory, which often hold administrative secrets such as credentials for a single sign-on system. Horizon3 raised that point in its analysis, and it is what turns a file-read flaw into a whole-network flaw: the file you read hands you a key to somewhere else.

Atlassian issued fixes on 17 November, and the patched versions are 10.3.27 and 11.3.13 or later. Patching alone is not enough, because many technical teams postpone updating project management tools: the application works, nobody complains, and an update looks like an operational risk at a busy moment.

The cost of delay showed quickly. Canada's Centre for Cyber Security updated advisory AV26-1166 on 7 December to note that open-source reporting indicates exploitation attempts against both flaws. On 6 December, Shadowserver found 332 unpatched Jira server IP addresses still exposed to the internet, led by the United States, Iran and Germany, and also saw live exploitation attempts on its honeypots.

A question deserves pausing here: why are project management tools exposed to the internet at all? In most organisations, an employee does not need to reach Jira from anywhere in the world, but from an office or over a private network. Opening it to everyone was a decision taken once for operational reasons and never revisited. The current flaw makes the cost of that decision visible.

The practical steps are clear: upgrade to 10.3.27 or 11.3.13 or later, restrict access to the server to the internal network or a private network, and assume that secrets in configuration files may have been read if the server was exposed and unpatched, which means changing credentials tied to single sign-on, rotating secret keys, and reviewing access logs for requests with unusual paths.

The deeper lesson is that internal work tools have become targets in their own right. Jira is not a critical system like a bank, but it knows what teams are working on, who works with whom, and sometimes holds notes and attachments that were never meant to be published. Anyone who reads that picture can plan the next attack precisely, and choose the message that the engineer responsible for the server will open.
