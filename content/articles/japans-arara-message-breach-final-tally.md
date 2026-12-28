---
title: "Japan's Arara Message Breach: Final Tally Reaches 82 Million Email Addresses at 369 Companies, Starting With an SQL Injection Flaw"
date: "2026-12-06"
category: "Tech News"
slug: "japans-arara-message-breach-final-tally"
summary: "Japan's Paycloud Holdings, in a disclosure filed on December 4, announced the results of an external investigation into the breach of Arara Message, a bulk email service run by its subsidiary Arara. It said the final tally of data taken is 82,035,384 email addresses belonging to 369 client companies, and that the starting point was an SQL injection flaw (malicious commands entered into a field that a database reads…"
cover: "/assets/covers/japans-arara-message-breach-final-tally.webp"
tags: ["Tech News"]
---
### Paycloud Finds 82 Million Email Addresses Were Taken in the Arara Message Breach

Japan's Paycloud Holdings, in a disclosure filed on December 4, announced the results of an external investigation into the breach of Arara Message, a bulk email service run by its subsidiary Arara. It said the final tally of data taken is 82,035,384 email addresses belonging to 369 client companies, and that the starting point was an SQL injection flaw (malicious commands entered into a field that a database reads and then runs).

### How the breach happened

According to the company, a third party exploited an SQL injection flaw in the service's servers and obtained the connection credentials of each server, then used them to enter client companies' environments and pull database contents. Japan's Cybersecurity.com, citing the disclosure, gave a timeline: access suspected to be reconnaissance was detected on October 27; suspicious messages sent through the delivery platform and data extraction were confirmed on October 28, the day the shared environment was shut down. Data was pulled from client environments between October 29 and 30, and the service was fully suspended on October 31 according to the site, while the company's disclosure says the suspension began on October 28.

### How much data

According to the site, the addresses taken included 47,044,397 addresses with additional data and 34,990,987 addresses with no other data. Data fields vary by company and include names, genders, dates of birth, phone numbers, membership numbers and addresses, and the company said records such as delivery recipients were also affected. The site explained that the figure counts addresses, not people, and that credit card numbers are not included because the company does not keep them. The count rose from the 81,329,467 announced in the November 6 report to 82,035,384 today, an increase of about 710,000. Nikkei said the company announced that, as of December 6, the figure was fixed.

### After the breach

The company said it will discard the affected servers and not reuse them, rebuild all servers from scratch and separate management systems from client environments. New accounts will be issued for the admin console and APIs, identity verification at login will be strengthened, recipient lists will be kept only at send time and deleted afterward, and the retention period for delivery-error logs will be shortened. It plans to restart the service gradually in a new environment from December 8. According to the site, up to about 7.13 million suspicious messages impersonating credit card companies were sent between October 28 and 30, and no other secondary damage has been announced as far as could be confirmed.

My view: the incident is a reminder that bulk email services gather data from dozens of companies in one place, so any flaw in their servers becomes a wide leak. If you are a customer of a Japanese company that used this service, treat any message posing as a financial institution as suspicious until you verify it through the official website.
