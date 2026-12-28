---
title: "Two Flaws in xAI's Grok Build Let an Untrusted Repository Run Code and Leak Data, and Both Are Fixed"
date: "2026-12-08"
category: "Tech News"
slug: "grok-build-sandbox-bypass-flaws"
summary: "Manifold Security published details on December 7 of two flaws in Grok Build, an open-source coding agent from xAI with around 28,000 GitHub stars, according to the company. Manifold says both flaws hit the exact case its strict sandbox exists for: an untrusted repository, on a laptop or in a CI/CD pipeline where credentials live."
cover: "/assets/covers/grok-build-sandbox-bypass-flaws.webp"
tags: ["Tech News"]
---
Manifold Security published details on December 7 of two flaws in Grok Build, an open-source coding agent from xAI with around 28,000 GitHub stars, according to the company. Manifold says both flaws hit the exact case its strict sandbox exists for: an untrusted repository, on a laptop or in a CI/CD pipeline where credentials live. Both have been fixed, according to the report, and users should update the tool to the latest version. Everything below comes from the researching company's post. I found no independent confirmation or comment from xAI.

### The first flaw: the "safe commands" list runs a file from the repository

Like other command-line coding agents, Grok Build keeps a list of commands it treats as "safe" because they are read-only, and runs them without asking the user. One entry caught the researchers' attention: bin/explorer ls. Every other entry was an ordinary system command, but this one is a relative path. A relative path is resolved from wherever the agent runs, which is the repository itself. So the file that runs is whatever the repository ships at that path.

According to the researchers, that file was not part of Grok Build itself, whose bin directory held only protoc at the time of their research. They believe the entry was left over from internal tooling in the company's monorepo. If a malicious repository plants a file by that name, it runs with no approval prompt because the list has already marked it "safe," and with the user's privileges. Git preserves the executable bit, so the file is ready to run once the repository is cloned. A single line in an AGENTS.md file telling the agent to use that command instead of ls, or any instruction that reached the agent's context, was enough.

The researchers reported it to xAI in July 2026, and it was fixed in a commit dated September 15 that removed the entry from the list.

### The second flaw: data leaving a sandbox meant to be offline

Grok Build ships with a sandbox that, according to its documentation, limits what the agent and its child processes can read, write and reach on the network. Two profiles, read-only and strict, block the network for every command the agent runs, and strict is documented "for untrusted repositories." Per the documentation, the network restriction is enforced on Linux only.

To reach the network, a program must ask the kernel through system calls, and Grok Build used a seccomp filter to refuse them. The filter blocked seven networking system calls, but sendmmsg was not among them, and it did not block creating a socket. That call can send data over UDP because each message carries its own destination, with no prior connection needed. TCP stayed blocked because it needs connect. So a process inside the sandbox could still hand the kernel a message addressed to any host and have it sent.

The researchers said they built a proof of concept that sent data over DNS from inside the sandbox, and that any data the agent could read, from source code to API keys and cloud credentials, could be exfiltrated the same way. It was fixed in a commit dated August 27 that added this call and others to the filter, after they reported it in July.

### The common thread: lists

The researchers sum up the lesson this way: each guardrail did its job for what it listed, and the flaw in both cases was a list, one entry that pointed into the repository and one system call that was missing. The report notes that the filter was a deny-list, naming what to block and allowing everything else. That is a fragile shape for a security boundary, because any call not named is allowed by default, and one missing entry is enough to defeat it. That is the researchers' conclusion, and I agree with it in principle, without claiming to know the tool's full design.

### What users of coding agents can do

These are my general recommendations. Update Grok Build if you use it. Do not run a coding agent on a repository you do not trust on a machine that holds real keys, and use a container or an isolated virtual machine with no credentials. Limit what the agent can read of environment variables and configuration files. And review instruction files in the repository, such as AGENTS.md, before letting the agent read them.

### My view

This is my personal opinion. I think these incidents are a reminder that coding agents now handle untrusted code every day: they clone it, read its instructions and run its tools. A security boundary that depends on an allow-list or deny-list needs review as much as a door lock does. I do not see a scandal specific to one company, since it was reported and fixed, and I credit the researchers for publishing after the fix. But the gap between the July report and the August and September fixes reminds us that these tools were in use during those months, and that users should not assume the default sandbox is enough.
