---
title: "Windows 11 build revisions pass 9999 and can trip Intune compliance policies"
date: "2026-12-08"
category: "Vulnerabilities"
slug: "windows-11-build-9999-intune"
summary: "Updated Windows 11 computers may be classified as noncompliant or blocked from company resources if administrators set Intune policies with a four-digit revision number, according to The Register."
cover: "/assets/covers/windows-11-build-9999-intune.webp"
tags: ["Tech News", "Vulnerabilities"]
---
The November security update for version 26H2 reached build 26300.9974, and the optional update reached 26300.10075. The problem appears when compliance policies or enrollment restrictions set a maximum that ends in 9999. Filters, scripts, dynamic groups and reports that assume four digits may also be affected.

Microsoft says Intune accepts values up to 65535, and administrators should review and adjust their limits. The next Patch Tuesday updates arrive on December 8.

My view: a small assumption about the number of digits can lock out healthy devices. Review the version limits in your policies before the December 8 update.
