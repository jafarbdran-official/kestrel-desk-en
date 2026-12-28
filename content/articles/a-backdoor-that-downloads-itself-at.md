---
title: "A backdoor that downloads itself at every boot: how the router became the worst device on the network"
date: "2026-12-19"
category: "Tech News"
slug: "a-backdoor-that-downloads-itself-at"
summary: "On 18 December, FortiGuard Labs at Fortinet published an analysis of a campaign targeting DCN DCME-720 gateways and Tenda AC18 routers, saying it observed the campaign in October against targets in Vietnam, Brazil, India, South Africa and Indonesia, and that the attackers installed a backdoor called VShell written in Go, according to the analysis and to Defender Daily's report on it."
cover: "/assets/covers/a-backdoor-that-downloads-itself-at.webp"
tags: ["Tech News"]
---
The technical idea that makes this campaign different is not the backdoor but the way it survives. According to the analysis, a script called canary.sh downloads the build suited to the device's processor, saves it as a hidden file and runs it, then adds a command to the system's rc.local file, which executes its commands at every boot. The new command downloads the same script over TFTP each time the device starts.

That means rebooting is not a remedy but part of the infection cycle. An administrator who sees a suspicious device and restarts it to return to a clean state gives the attacker a fresh download. The file holding the command is small, and the command itself does not look strange on a network device, because old network devices genuinely rely on TFTP for updates and configuration. That is the difference between an ordinary backdoor and one that uses the device's own legitimate tools against its owner.

The flaws used are known, and that is the second lesson. The campaign began by exploiting CVE-2025-9387 in DCN gateways, then moved to CVE-2023-30135 in Tenda routers. The latter deserves a pause because, according to Fortinet, it is the same flaw recorded under seven other identifiers across many Tenda models. An organisation asking "did we patch this number?" may answer yes while never having patched the flaw, because it carries eight names.

The functions the backdoor provides describe what the attacker actually wants: a remote shell, access to files, and relaying of HTTP, TCP and UDP traffic to services on the internal network. The router is not robbed; it is used as a bridge. And it is an ideal position for a bridge: it knows every internal network, nobody watches its traffic, and nobody asks it where it is going.

The analysis said the tool is obfuscated with Garble, which hides the internals of Go programs, that its configuration is encrypted with AES, and that it carries 27 commands including command execution, screenshots, persistence, in-memory plugins, timestomping, self-deletion and uploading data to cloud storage. That list is not a list of capabilities but a list of priorities: whoever writes 27 commands is investing time, and whoever invests time is planning to stay.

The targeted sectors, according to the analysis, include technology, manufacturing, construction, government, managed security service providers, healthcare, transport and logistics, and agriculture. That spread says the campaign was not aimed at one sector but at finding exposed devices. Exposed devices exist in every sector, because every sector buys cheap routers and leaves their administrative panels open to the internet.

The group that thinks it is safe is the organisation that treats the router as "a box from the service provider". Many small companies lease a line and receive a device configured by the provider, and know neither the admin password nor who is responsible for updating it, nor who owns it. When the device is compromised, nobody at the company knows it was ever theirs.

The decision a network administrator needs comes down to five steps. First, inventory the devices at the edge that are not on a known update cycle, and establish who owns updating them. Second, take administrative panels off the internet, a measure that blocks most of these campaigns more effectively than any patch. Third, inspect rc.local for any command that downloads a file over TFTP, because that is the campaign's clearest signature. Fourth, do not treat a reboot as a remedy; replace the device or reinstall its system from a clean image. Fifth, treat devices with no available update as devices to replace rather than devices to postpone.

There is a lesson about measurement. An organisation counting its flaws by number will think it has three, when it in fact faces one flaw with eight names. The right measure is not the number of identifiers but the number of products that no longer receive updates, because that is the list that grows on its own.

What remains unknown should be said: how many devices are compromised, who is behind the campaign, whether it is still running, and whether DCN or Tenda has released an update. The analysis says none of that, and only lists the firmware versions it saw attacked. What is established is that old routers and gateways became bridges into internal networks, that the backdoor downloads itself at every boot, and that whoever owns a device without updates owns a flaw without an end.

Read more: A SAML flaw inside a Palo Alto firewall: when the device guarding the network becomes the way into it · Barracuda closes a flaw in its mail gateway: the patch stops entry, not the intruder · From intrusion to full control in thirteen hours: how agentic frameworks changed what patching means
