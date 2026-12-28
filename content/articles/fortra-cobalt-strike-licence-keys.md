---
title: "Fortra confirms the Cobalt Strike outage was a cyberattack with an AI-assisted component, and begins reissuing licence keys"
date: "2026-12-09"
category: "Tech News"
slug: "fortra-cobalt-strike-licence-keys"
summary: "Fortra has confirmed that the incident which led it to revoke every Cobalt Strike licence and take its download server offline was a cyberattack, and said the attack had an \"AI-assisted component\". The company's spokesperson told Dark Reading on 9 December, more than a week after the licences were revoked on 30 November, when the company described what happened as \"an AI-driven cybersecurity event\" without using the…"
cover: "/assets/covers/fortra-cobalt-strike-licence-keys.webp"
tags: ["Tech News"]
---
Fortra has confirmed that the incident which led it to revoke every Cobalt Strike licence and take its download server offline was a cyberattack, and said the attack had an "AI-assisted component". The company's spokesperson told Dark Reading on 9 December, more than a week after the licences were revoked on 30 November, when the company described what happened as "an AI-driven cybersecurity event" without using the word attack.

The company said there is currently no evidence that customer information was compromised, and that Cobalt Strike download packages were not affected. The download server is back online and the company has released version 4.13.1 to replace 4.13, rejecting 4.13 licences in favour of the new 4.13.1 licences, with additional security controls added in the new build. It said it expects new keys to be distributed to all customers before the end of the week.

### What actually changes

Cobalt Strike is a commercial penetration-testing framework, used by corporate red teams to test their own defences. But stolen or leaked copies of it have been used for years in ransomware campaigns and state-backed attacks, which is what makes it sensitive: revoking licences does not stop the people running cracked copies, but it does mean the company no longer knows who is using its infrastructure.

Adrian Culley, head of engineering for EMEA at the offensive security firm SafeBreach, says revocation "barely" affects the criminals abusing the tool, because the new release ignores all the old licences and so only bites builds that adopt it, while cracked and leaked older builds keep running and affiliates have relied on them for years. He adds that the move "adds friction" for anyone using stolen or resold licences, but "it isn't a takedown" of the tool.

Here the difference between controlling a tool and controlling the people who use it becomes clear. A licence is how the company governs its legitimate customers, while anyone running a cracked copy never passes through the licence pipeline at all and is unaffected by the revocation. But the incident reveals something else: the licence pipeline itself is a valuable asset, because it reaches every legitimate customer, and whoever compromises it has a chance to place code or a file in a path used by a security team at a large organisation.

### Why the keys took a week

Culley says he would be more worried if it had taken a day, because the hard part is not generating keys but trusting the pipeline that issues them. Fortra had to restore clean download infrastructure, ship a build that rejects the old keys, and begin reissuing licence files to every customer. Rushing that against an unexplained intrusion, he says, risks reissuing the keys into the attacker's own hands.

In a published update the company said the download infrastructure "has not been available for a number of days", apologised for the inconvenience and urged customers to migrate to 4.13.1 as soon as possible. It added that engagements running 4.13 will keep working until the customer's current 4.13 licence expires.

### What "AI-assisted" means

Fortra has not said where the AI-assisted element came into play. The description comes at a time when government bodies are warning about AI-powered offensive frameworks such as Artex and CyberStrikeAI, as Dark Reading notes. The report adds that the phrase could also refer to models or agents escaping testing sandboxes and hacking third parties, incidents that have recurred this year.

That is a fundamental difference in interpretation: an attacker using an AI tool to break into a security company, or an AI agent breaking out of its test environment and reaching a software vendor. The first means attack tooling has become faster and cheaper. The second means isolation failures in test systems have themselves become an attack surface. Nothing Fortra has published favours either explanation.

These are general recommendations from me for teams that use the tool: verify the hash and signature of the files you download before installing them, retire any licence you cannot account for, and review outbound network logs from testing machines over the period from 30 November to today, because reissuing keys does not by itself mean the old environment was clean.

### My view

This is my personal opinion. The incident deserves attention for a reason unrelated to Cobalt Strike as a tool: the victim sells legitimate offensive tooling and runs a licence pipeline. Whoever compromises a pipeline like that does not only get customer data, they get a chance to place themselves in an update path used by a red team at a bank or an energy company.

The practical lesson for users of the tool is to verify the source of an update before installing it, and to download it from a documented channel rather than a link in an email. As for the assurance that there is "no evidence of customer information being compromised", it is a conditional reassurance, because the investigation is not over and the company itself has now called this an attack rather than an operational incident.
