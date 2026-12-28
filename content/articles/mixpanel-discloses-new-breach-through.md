---
title: "Mixpanel discloses a new breach through a flaw in third-party open-source software"
date: "2026-12-06"
category: "Tech News"
slug: "mixpanel-discloses-new-breach-through"
summary: "Analytics platform Mixpanel has disclosed a new security incident in which attackers exploited a vulnerability in third-party open-source software to gain unauthorized access to its systems, according to BleepingComputer. In a security update on Friday, the company said the incident began earlier this week and affected a subset of customers."
cover: "/assets/covers/mixpanel-discloses-new-breach-through.webp"
tags: ["Tech News"]
---
### What the company did

Mixpanel patched the flaw, blocked the attackers, signed out all users and rotated internal credentials as a precaution. It also disabled project API secret authentication for its export and query APIs, which now accept only service accounts, revoked access for third-party apps connected through OAuth and purged cached content.

### What is not known

The company has not named the vulnerability, the number of affected customers or the data exposed, and declined to answer BleepingComputer questions. It says it notified affected customers directly and warned them about phishing emails asking for credentials or payment.

The incident comes just over a year after an earlier breach in November 2025 that followed an SMS phishing attack and affected companies including OpenAI and CoinTracker.

My view: customers of the platform should rotate their API keys and integration secrets and review OAuth-connected apps, even without a direct notice.
