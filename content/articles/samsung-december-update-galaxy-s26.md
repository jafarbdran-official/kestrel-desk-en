---
title: "Samsung begins the December update for Galaxy S26 and S25: six critical Android vulnerabilities and fixes for the bootloader"
date: "2026-12-10"
category: "Vulnerabilities"
slug: "samsung-december-update-galaxy-s26"
summary: "Samsung has begun rolling out the December 2026 security update to the Galaxy S26 and Galaxy S25 series, after publishing its official security bulletin on 8 December. According to Android Headlines, SammyGuru and SamMobile, the update is reaching the S26 in Korea, Europe, India and other markets, and the S25 in Korea, India and Europe in the first stage, a staged rollout as usual that does not reach every device on…"
cover: "/assets/covers/samsung-december-update-galaxy-s26.webp"
tags: ["Tech News", "Vulnerabilities"]
---
Samsung has begun rolling out the December 2026 security update to the Galaxy S26 and Galaxy S25 series, after publishing its official security bulletin on 8 December. According to Android Headlines, SammyGuru and SamMobile, the update is reaching the S26 in Korea, Europe, India and other markets, and the S25 in Korea, India and Europe in the first stage, a staged rollout as usual that does not reach every device on the same day.

According to the official security bulletin Samsung published on 8 December and SamMobile reported, the Android side of the December update addresses six vulnerabilities rated critical, 42 rated high and one moderate, 49 fixes in all. Samsung's own vulnerabilities and exposures (SVEs) include ten rated high and 15 rated moderate, and the company notes that some items cannot be disclosed at this time. Samsung does not publish a single total, and two specialist outlets estimated it differently: Android Headlines reported 64 fixes and SammyGuru reported 97, the difference lying in how Samsung's own fixes are counted. I therefore keep to the bulletin breakdown and publish no total.

### What the vulnerabilities affect

According to Samsung's bulletin as reported by SamMobile, the December Android patch addresses six critical, 42 high and one moderate vulnerability, while Samsung's own vulnerabilities and exposures (SVEs) include ten rated high and 15 moderate. Among the items listed: improper privilege management in SetupWizard, improper validation of a specified quantity in input in the bootloader, a stack-based buffer overflow in SCameraService, a time-of-check to time-of-use race condition in the Fingerprint trustlet, and improper export of application components in SecXRControllerService, allowing a local attacker to connect or disconnect the Galaxy XR controller.

Samsung notes, as it often does, that some SVE items cannot be disclosed at this time, vulnerabilities that are patched but whose details are not published immediately for security reasons. That means 64 is not necessarily the final number of what was actually addressed on the device.

### What to know before installing

According to SammyGuru, the update is about 600MB on the S26 with firmware BZL3 and about 630MB on the S25 Ultra with DZK4, and carries no new features, only security fixes. The more important point is that the update also updates the bootloader, the low-level software that starts the phone, which means you will not be able to roll back to older firmware afterwards.

Anyone whose device is on the One UI 9.5 beta already has these patches from Beta 2, according to the same source. For those who have not received it: you can check manually through Settings, then Software update, knowing that a manual check may speed things up or may change nothing, because the rollout follows stages.

### Why this update matters more than most

The SCameraService flaw deserves attention because it concerns the camera service, one of the most exposed to input from other apps, and a buffer overflow in such a service can open a path to code execution. A bootloader flaw is more serious still if successfully exploited, because the bootloader runs before the system and before any app-level protection.

SetupWizard is the initial setup app, and improper privilege management there means the setup stage can be an attack surface on a brand-new device with no apps installed yet. These are general recommendations from me: install the update when it arrives, do not postpone it more than a couple of weeks, and make sure you have a backup before installing, because the update changes the bootloader and there is no going back.

### The month in context

The number of fixes varies from month to month depending on what is found and disclosed, and a drop in the reported total does not by itself mean the security picture improved or worsened; it reflects the disclosure cycle at Google and Samsung that month. Anyone comparing months should look at the type of vulnerability rather than the count, since one remotely exploitable critical flaw is more dangerous than twenty local flaws that need physical access.

### My view

This is my personal opinion. The update is routine, but the bootloader detail deserves a pause: anyone who relies on rolling back to an earlier build when a problem appears after updating will not be able to this time, which raises the cost of any error in the update itself. On the other hand, fixing a bootloader flaw is not a luxury, because exploitation there bypasses every protection built above it.

The observation I find most important is that Samsung does not disclose everything immediately, which is its security right, but it means the user does not always know what was fixed on their device. Trust here rests on the company's monthly update record more than on full transparency, and Samsung's record on that front is among the better ones in the Android market. In the sources I read I found no timeline for the remaining devices, which leaves users caught between "soon" and "I don't know", and following the company's official channel is better than relying on expectations.

### Read this article in Arabic: النسخة العربية من هذا التقرير
