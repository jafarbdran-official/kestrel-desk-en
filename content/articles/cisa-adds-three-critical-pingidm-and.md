---
title: "CISA adds three critical PingIDM and Azure API Management flaws to its exploited list"
date: "2026-12-06"
category: "Vulnerabilities"
slug: "cisa-adds-three-critical-pingidm-and"
summary: "The US Cybersecurity and Infrastructure Security Agency (CISA) on Friday added three flaws affecting Ping Identity PingIDM (formerly ForgeRock Identity Management) and Microsoft Azure API Management to its Known Exploited Vulnerabilities (KEV) catalog, giving federal agencies until December 7, 2026 to patch, according to The Hacker News."
cover: "/assets/covers/cisa-adds-three-critical-pingidm-and.webp"
tags: ["Tech News", "Vulnerabilities"]
---
### The three flaws

CVE-2026-80325, scored 9.3, is in PingIDM and lets an authenticated user run arbitrary scripts on the server through policy object validation and take control of the application. CVE-2026-80326, also 9.3, lets a lower privileged user bypass field-level access controls through managed object copying and gain elevated privileges.

CVE-2026-139934, scored 9.8, is in Azure API Management. It lets an unauthenticated remote attacker send crafted requests to perform administrative operations, including secrets management. It affects only the APIM Classic tier; v2 and Consumption tiers are not affected.

### What is known about exploitation

Neither CISA nor Ping Identity has released indicators of compromise, victim details or attribution. Security researcher Bruno Mendes of Ethiack is credited with finding and reporting the flaws. The Azure flaw was added about a week after Norway's National Security Authority (NSM) said it was being used against Norwegian energy companies. Microsoft says it fixed the issue on the platform side on November 19, 2026, and there is no downloadable update.

My take: if you run PingIDM, check your version and patch today. If you use APIM Classic, confirm the fix status with Microsoft and review administrative operation logs. These are identity systems and API gateways, and control over them means keys to the network.
