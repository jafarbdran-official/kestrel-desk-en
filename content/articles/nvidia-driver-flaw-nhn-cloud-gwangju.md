---
title: "A Flaw in an Nvidia GPU Driver Opens the Door to NHN Cloud's Gwangju Data Center: Malware on Virtual Servers, No Confirmed Data Leak"
date: "2026-12-08"
category: "Vulnerabilities"
slug: "nvidia-driver-flaw-nhn-cloud-gwangju"
summary: "NHN Cloud, the cloud subsidiary of South Korea's NHN group, said in a notice published on December 6 that it had found a breach in one of its cloud services: an outside party gained unauthorized access and installed malicious code. According to the Korean newspaper Chosun Biz, the first known intrusion attempt took place at about 5:25 a.m."
cover: "/assets/covers/nvidia-driver-flaw-nhn-cloud-gwangju.webp"
tags: ["Tech News", "Vulnerabilities"]
---
NHN Cloud, the cloud subsidiary of South Korea's NHN group, said in a notice published on December 6 that it had found a breach in one of its cloud services: an outside party gained unauthorized access and installed malicious code. According to the Korean newspaper Chosun Biz, the first known intrusion attempt took place at about 5:25 a.m. local time on November 29, at the company's data center in the city of Gwangju.

### How the attacker got in

The company said the attacker exploited a vulnerability in an Nvidia graphics processing unit (GPU) driver to reach a container, an isolated environment for running applications, at the Gwangju data center. NHN Cloud has not published the CVE number or the driver version involved, and it has not publicly named the malware or the group behind the attack.

Published reports point to the GPU driver itself as the entry point, not the separate Nvidia Container Toolkit, which Nvidia's documentation treats as a different component. The distinction matters because the notice did not link the incident to the vulnerabilities previously disclosed in that toolkit.

### From the container to the host

The most serious part of the disclosure is that malicious code was found on some hypervisors, the software that splits a physical server into several virtual servers and manages them. Investigators also found that some customer virtual servers hosted on the affected hypervisor had communicated with an external system.

The difference between a container and a hypervisor is central here. A container holds an application or a group of applications. A hypervisor sits beneath them and manages virtual servers belonging to different customers on the same machine. If that layer was infected, the impact goes beyond the container the attacker first reached. The company has not explained how the attacker moved from the container to the hypervisors, or how many systems were affected.

The site Cyber Security News reported that the breach hit South Korea's "National AI Data Center" in Gwangju. That name appears only in that outlet among the sources I reviewed. It is absent from the Chosun Biz report, so I attribute it to Cyber Security News and do not adopt it.

### What the company says about the damage

NHN Cloud said it has not confirmed any leak of personal information so far. It said it blocked the intrusion route, isolated the node used in the attack, deleted the compromised access privileges, and is investigating whether there was further damage. Cyber Security News, citing Korean press reports, added that the company applied security patches, replaced authentication credentials, reported the breach to the Korea Internet & Security Agency (KISA), began notifying affected customers individually, and opened a channel for compensation claims. Those details are attributed to that outlet citing Korean newspapers. I did not find them in the Chosun Biz text.

The company also published two external IP addresses linked to the incident, 84.32.70.155 and 66.165.226.43, and said it would help any customer who finds traffic to them in their logs with further checks and analysis.

### Why "no confirmed leak" is not enough

The statement that no leak has been confirmed is accurate, but it does not mean no data left the network. The investigation is still working out the full intrusion path and the scale of the damage. The open question is which virtual servers talked to the two external addresses and what, if anything, those connections carried. A match between customer logs and those addresses helps identify the systems that need closer review, but on its own it does not show what was sent or that personal data was taken.

### What customers can do now

These are my general recommendations, not the company's. Anyone hosting services with NHN Cloud should search firewall and network logs for any connection to the two published addresses and contact the company if one is found. They should review account permissions and API keys stored on the affected servers and rotate them if there is doubt. Anyone running their own cloud infrastructure should track Nvidia driver updates and apply them quickly on servers that run GPU cards, because these servers have become attractive targets as AI workloads grow.

### My view

This is my personal opinion and not something the company confirmed. I think the incident points to a layer that protection plans often neglect: device drivers on cloud servers. We focus on firewalls and passwords, while a driver runs with high privileges close to the operating system core, and a flaw in it can become a ladder to everything above. The detail not yet disclosed, how the attacker moved from the container to the hypervisor, is the most important one in this story, and it will decide how large the lesson is. Until investigation results are published, I prefer caution in both directions: no alarm over a leak that has not been shown, and no reassurance built on the absence of confirmation.
