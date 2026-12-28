---
title: "Two Data Leaks in Asia: South Korea's SOOP Reports 668 Members Exposed via SQL Injection, and Singapore's Atlas Kitchen Warns Customers of Scams Using Their Real Order Details"
date: "2026-12-09"
category: "Tech News"
slug: "soop-atlas-kitchen-asia-breaches"
summary: "Two platforms in Asia disclosed user data leaks this week: South Korea's live-streaming platform SOOP and Singapore's restaurant operating platform Atlas Kitchen. Both are smaller than the incidents of recent weeks, but they share a lesson: order and account data, even with no cards and no passwords, is enough to build a convincing scam message."
cover: "/assets/covers/soop-atlas-kitchen-asia-breaches.webp"
tags: ["Tech News"]
---
Two platforms in Asia disclosed user data leaks this week: South Korea's live-streaming platform SOOP and Singapore's restaurant operating platform Atlas Kitchen. Both are smaller than the incidents of recent weeks, but they share a lesson: order and account data, even with no cards and no passwords, is enough to build a convincing scam message. Everything below is attributed to the sources listed at the end, and each incident is as stated by the company itself.

### SOOP: a flaw in the partner function

SOOP, formerly known as AfreecaTV, said on Wednesday, December 9 that an outside attacker broke into its database through an SQL injection flaw in the partner management function of Soop Store, its merchandise service. According to Chosunbiz, 668 members were affected. Aju Press says the attacker got in at about 8 a.m. on Sunday, December 6, and Chosunbiz gives the same date. The company says it discovered the leak at about 3 p.m. the same day, fixed the flaw, blocked the IP addresses used in the attack and revoked the stolen tokens. It reported the breach to the Korea Internet & Security Agency a few minutes after midnight on December 7, according to Chosunbiz, and emailed affected users individually.

SQL injection is an old, well-known attack in which the attacker enters database commands through an input field that does not check its input, and the database runs them as if they were legitimate.

The stolen data included, according to both papers, user IDs, some point accumulation and usage records, store order histories and payment amounts, and authentication tokens that link the account to outside services. The company says it did not include resident registration numbers, payment data such as card and bank account numbers, delivery addresses, contact details or passwords. Chosunbiz adds that email addresses were not affected either, while Aju Press mentions contact details without naming email explicitly.

The item most worth attention is the linking tokens. Depending on their type and permissions, such tokens can allow entry to another service without a password. I found nothing in the two sources on what type of tokens these were or which services they connect to, and the company says it revoked them. Nothing in them suggests anyone used the tokens before they were revoked.

### Atlas Kitchen: names, emails and order details

According to CNA, Atlas Kitchen, a platform that says on its website that hundreds of food and beverage brands use it, told customers of at least four Singapore businesses (Khao, Jett Barbecue, Epikebabs and Dame Museum Cafe) on December 9 that an unauthorised party accessed and/or copied their data during an attack on its systems between November 27 and 28. It says it learned shortly before midnight on December 2 that diner information may have been taken, closed the access route and made security upgrades. The full extent of the attack, including how many businesses and customers were affected, remains unclear, and CNA has contacted the company.

The data included customers' names, email addresses, whether they ordered as guests, and order details such as dates, times, contents, amounts, notes and discounts, as well as tips, refunds and payment method labels such as card brand. The company said order notes, such as dietary requirements, may also have been taken. Its message to Khao customers says sensitive data such as addresses, card numbers, bank account details and passwords was not affected, and that upcoming orders were not affected. Jett Barbecue said in a WhatsApp message that names, phone numbers, emails and order details were accessed, and that it filed a police report and notified the Personal Data Protection Commission. The two messages differ on phone numbers: Atlas's message as relayed by CNA does not mention them, while Jett's does.

### Scams with genuine details

Jett Barbecue says it received reports of fraudulent WhatsApp messages asking customers to pay a 200 euro deposit and threatening to cancel their orders if they did not, sent from a phone number originating in India. It said the messages used data obtained on November 27, warned that more messages could follow, and said some customers also got sign-up emails and extra WhatsApp messages. Atlas Kitchen says it received reports of scammers impersonating businesses using genuine order details. It advised customers to verify any payment request directly with the business using contact details from its official website or the original order confirmation, and not to click links, make payments or use phone numbers supplied in a suspicious message. Anyone who already paid or shared card details should contact their bank immediately and file a police report.

CNA notes the incident comes amid a series of breaches in Singapore in recent weeks, including what the Monetary Authority of Singapore said on December 3 about unauthorised access to customer information through UOB Kay Hian and Azalea Investment Management, and about 140,000 work pass holder records compromised at Fullerton Health in November.

### My view

This is my personal opinion. In both incidents, what was not stolen matters more than what was: no cards, no passwords, and yet the scam has already started in Singapore. Someone who knows your name, what you ordered and how much you paid can contact you as the restaurant. For SOOP, what interests me is the tokens, and I am waiting for something to show they were not used. My general advice to anyone who receives a message about an order: do not pay through a link in a message, ask the restaurant on a number you know, and do not assume that no card in the leak means you are safe from fraud.
