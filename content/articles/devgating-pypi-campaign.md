---
title: "DevGating PyPI campaign uses the victim's own Python dependencies as a decryption key"
date: "2026-12-07"
category: "Vulnerabilities"
slug: "devgating-pypi-campaign"
summary: "Island researchers Idan Revivo and Ofek Ronen documented an active campaign on the Python repository PyPI called DevGating. It has been running since September 25, 2026, in four waves and eight packages."
cover: "/assets/covers/devgating-pypi-campaign.webp"
tags: ["Tech News", "Vulnerabilities"]
---
The malware derives its decryption key from the name of a module loaded alongside the requests library in the victim's environment, and it splits its payload across two packages from two different accounts, so scanning either one alone reveals nothing. The front package, mailreader, ships a mail parser that really works.

After decryption, a pth file ensures persistence, and Python code runs from memory on Linux, fetched from the npoint site. An earlier wave had delivered a remote access tool.

My view: scanning one package is not enough when the payload is split across two. Install dependencies from trusted sources, pin their versions and watch for new ones.
