---
title: "Kaspersky uncovers HiveMind backdoor plugin in espionage campaign against Russia and Belarus"
date: "2026-12-08"
category: "Vulnerabilities"
sections: ["Cyber Warfare"]
slug: "kaspersky-hivemind-eagerbee-plugin"
summary: "Kaspersky researchers revealed a new, previously unknown plugin named HiveMind and linked three backdoors to an espionage campaign targeting organizations in Russia and Belarus, according to Security Affairs."
cover: "/assets/covers/kaspersky-hivemind-eagerbee-plugin.webp"
tags: ["Tech News", "Vulnerabilities"]
---
The plugin was found while studying the modular backdoor EAGERBEE, used by Chinese-speaking groups such as CoughingDown, Worok and Obstinate Mogwai. It was seen in data from dozens of infected devices. EAGERBEE is installed as a DLL and registered as a service running inside an svchost process.

HiveMind runs only in memory, appears inside the same process, and does not use VMProtect. The initial infection method is still unknown.

My view: software that lives in memory slips past traditional file scanning, so detection needs process behavior monitoring, not files alone.
