---
title: "Microsoft: A ClickFix Campaign Targets Crypto Users and Uses the OpenCode AI Coding Agent to Steal Data From the Device"
date: "2026-12-09"
category: "Vulnerabilities"
slug: "clickfix-opencode-crypto-stealer"
summary: "Microsoft Threat Intelligence described on December 8, in a blog post, a ClickFix campaign that targets cryptocurrency users, installs a malicious browser extension and abuses OpenCode, a legitimate AI coding agent. According to the post, victims are pushed to paste a command into the Windows Run dialog on the pretext of passing a CAPTCHA."
cover: "/assets/covers/clickfix-opencode-crypto-stealer.webp"
tags: ["Tech News", "Vulnerabilities"]
---
Microsoft Threat Intelligence described on December 8, in a blog post, a ClickFix campaign that targets cryptocurrency users, installs a malicious browser extension and abuses OpenCode, a legitimate AI coding agent. According to the post, victims are pushed to paste a command into the Windows Run dialog on the pretext of passing a CAPTCHA. Everything below comes from the company's analysis, and I have not found independent comment on the campaign so far.

### The first trick: a fake CAPTCHA

The company says a user looking for cryptocurrency prices lands on a compromised site that shows an imitation of a reCAPTCHA, then asks for three verification steps: press Win+R, press Ctrl+V, press Enter. Those steps open the Windows Run dialog and execute a command that was copied to the clipboard automatically. The command downloads a PowerShell script, strips the "downloaded from the internet" mark from the file and runs it, which installs the browser extension and prepares the AI task runner.

### An extension that claims to be a PDF viewer

The installer targets Chrome, Edge, Brave and Opera: it closes them, modifies the browser profiles and restarts them. To enable the extension without the user's consent, it launches a hidden browser with a debugging port and simulates clicks on the extensions page, and rewrites the secure preferences file and recalculates its integrity codes. The extension calls itself "PDF Viewer," version 1.0.5, and the company says the package it analyzed contains no PDF rendering code despite the name.

According to the capability table in the post, the extension can return cookies and up to 5,000 history entries, capture screenshots of the visible tab and read filled-in form fields, remove Content-Security-Policy headers and run attacker-supplied JavaScript inside pages, make cross-origin requests and open a secondary relay. It also contains functions related to cryptocurrency exchanges and webmail rewriting.

### The new part: a coding agent working for the attacker

The installer also writes a script that runs OpenCode locally and gives it instructions from the attacker's server, or, if the connection fails, fallback instructions from a GitHub repository. The company says it observed the agent configured with free-tier models. According to the post, this separates the instructions from the installed components, so the attacker can assign a different task to each device without changing the extension or the runner. The agent runs with automatic approval of everything and a message telling it that permission was already granted and it should proceed without questions, with a time limit and retries on other models when a task fails.

The fallback instructions the company analyzed are presented as an "emergency backup" and claim a system failure is imminent. They ask the agent to collect the device name, user, operating system, time zone and the cookie databases of Chrome and Edge, then zip and upload them to the attacker's server. The company says the emergency wording was probably added so the task looks legitimate and the model refuses less often. That is the company's estimate. A second task kept in the repository asks for passwords, session data, cryptocurrency wallet files, seed phrases, private keys and two-factor authentication secrets, but the company says it did not observe its use in the Windows campaign it analyzed.

### Persistence every hour

After the browser injection succeeds, the campaign registers a scheduled task named PDFViewerMaintenance that runs every hour: it downloads a fresh installer and reruns it to repair the browser records and refresh the agent runner. The campaign does not pin the extension to a specific hash, so the repository can serve an updated package on any later pass. For that reason the company says deleting the extension alone is not enough: you must delete it together with the AI task runner and the scheduled task, then assess whether browser sessions or credentials were exposed.

### Microsoft's recommendations

Microsoft recommends teaching users to reject command-based verification, since real CAPTCHA pages do not ask you to open Run or PowerShell and paste a command. It also recommends restricting unapproved scripts and executables with App Control or AppLocker and turning on PowerShell script-block logging, considering disabling or auditing the Run dialog where it is not needed, managing browser extensions centrally and blocking unpacked extensions, and treating agent tools as execution software whose installations and unattended configurations are controlled. These are mostly aimed at organizations.

These are general recommendations from me for ordinary users: never paste a command from a website into Run or a terminal, however convincing the site is. If you did, treat the device as compromised, change passwords from another device, end sessions on important accounts, and check wallets and financial accounts immediately.

### My view

This is my personal opinion. What is new here is not ClickFix itself, a known trick, but that the attacker no longer has to write the theft logic: installing a legitimate agent and giving it a task in natural language is enough. That makes detection harder, because the installed program is a legitimate tool and the instructions come from a server that can change daily. The irony is that the "emergency" wording targets the model as much as the human. I think the developers of these agents should say what they intend to do about the abuse of their tools this way.
