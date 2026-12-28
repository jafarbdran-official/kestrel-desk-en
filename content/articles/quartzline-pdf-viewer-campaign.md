---
title: "QuartzLine: a working PDF viewer hides a multi-stage persistence campaign"
date: "2026-12-08"
category: "Vulnerabilities"
slug: "quartzline-pdf-viewer-campaign"
summary: "TrendAI said an app called QuartzLine bundles a PDF viewer that really works as a lure, then quietly installs itself through what looks like a routine update check, in a campaign it spotted in October."
cover: "/assets/covers/quartzline-pdf-viewer-campaign.webp"
tags: ["Tech News", "Vulnerabilities"]
---
The app arrives as an installer with numbered versions through a normal Chrome download from pre-signed cloud storage links. One sample carried a valid digital signature from a real certificate, while the internal file name has nothing to do with the product. The campaign uses scheduled tasks and self-replacing files, and it steals Chrome browsing history.

The company says the hardest hit are healthcare, education and the public sector, especially those with small technical teams, and that the victims' systems were secured as soon as the activity was detected.

My view: a valid digital signature does not mean the software is safe. Do not install a file viewer you did not look for, even if it works well.
