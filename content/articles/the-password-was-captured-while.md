---
title: "The password was captured while browsing: what Cdiscount's notice actually says"
date: "2026-12-18"
category: "Tech News"
slug: "the-password-was-captured-while"
summary: "On 15 December the French e-commerce company Cdiscount sent customers a letter telling them its site had been hit by a cyberattack that led to the theft of personal data. The letter, seen by Radio France's franceinfo, says Cdiscount's cybersecurity services detected that the site \"was targeted by an external malicious act\", and that \"the data you entered while browsing our site may have been captured by a third…"
cover: "/assets/covers/the-password-was-captured-while.webp"
tags: ["Tech News"]
---
On 15 December the French e-commerce company Cdiscount sent customers a letter telling them its site had been hit by a cyberattack that led to the theft of personal data. The letter, seen by Radio France's franceinfo, says Cdiscount's cybersecurity services detected that the site "was targeted by an external malicious act", and that "the data you entered while browsing our site may have been captured by a third party".

The data involved, according to the letter: names, first names, dates of birth, postal addresses, email addresses and passwords. The company says "your banking data is not affected by this incident" but does not state how many customers are involved. It adds that "all necessary securing actions were deployed immediately: the incident is resolved and the site is secured. We have already reset your password". It says the data "could be used for fraud and phishing attempts", and that the incident "will be notified" to the CNIL, France's data protection authority.

The most important line in the letter is not the list of data but how the event is described: data entered while browsing the site may have been captured by a third party. That describes capture at the moment of entry, not extraction from a database. The difference matters analytically, even if it looks the same to a customer.

In a database breach, an attacker reaches a table of names and stored passwords, and the questions are about storage and hashing. In capture at entry, malicious code running inside the site's pages records what a user types before it is sent to the server. This is known as web skimming or payment skimming, it is common on e-commerce sites, and it usually arrives through an external script, a compromised plugin, or a flaw in the checkout page.

If that reading is right, the questions the company must ask itself are wider than "who got in?". How many days was the code running? Which pages exactly: login only, account creation, or checkout? And was data captured as it was typed or when it was submitted, because that decides whether card details passed through the page at all. Cdiscount says banking data is unaffected, which is entirely possible if payment happens on an outside provider's page, but it needs confirmation rather than inference.

### Why a password matters more than a name and address

Your name, address and date of birth have value in phishing, but a password has value everywhere else. People reuse passwords, and many use one password for email, for a shop and for a bank. When a shop's password leaves with an email address, the attacker's first move is not fraud against the shop but trying the same password against email and financial services, an automated and fast process.

Resetting the password is therefore right but not sufficient. The complete response includes invalidating open sessions, because someone who entered the account before the reset may still be inside, and telling the user what to do about the other accounts where the same password is used. The letter does not say whether sessions were invalidated.

### The reset email is itself an opportunity for phishing

There is a practical detail most press coverage skips: when a company announces a breach and asks customers to change passwords, criminals send emails imitating the company's own message and asking them to "confirm the account" or "change the password from this link". Because the user is expecting a message from the company, they click.

The rule here is one line: never change a password from a link in a message, only from the site typed into the browser or from the official app. And a second: if a message asks for card details or a code on the pretext of "securing your account after the breach", it is not from the company, because no legitimate company asks for card details by email.

It gives no number of customers, no duration for the code, no account of how it was found, and no statement on whether the regulator was notified within the legal deadline. Notification to the CNIL is phrased in the future ("will be notified"), which means the letter to customers came before the formal notification. That is permitted under European law where delay is justified, but it is worth following.

The missing number is not a formality. It determines the scale of risk, whether the incident deserves a statement on the company's site rather than an email alone, and whether regulators open an investigation. A company that gives no number leaves the customer to judge without information.

Five steps in order. First, change the Cdiscount password from the site itself, not from a link. Second, change the same password everywhere else it is used, especially on email. Third, turn on two-step verification on email and on the bank account. Fourth, expect phishing that carries your name and possibly an order number, and click nothing in it. Fifth, review card statements in the coming weeks and report any transaction you do not recognise.

The incident is a reminder that the checkout page is not an ordinary page. Any external script loaded there is a door, any old plugin in the store is a door, and any access to the content management system can put code on the page. Retailers that want to protect customers need three practices: inventory the scripts running on the checkout page and review them regularly, monitor pages for unexpected changes, and set a content security policy that blocks scripts from unknown sources. None of this prevents an incident, but it shortens it from weeks to hours, and the difference between a week and an hour is the difference between a few hundred and a few hundred thousand passwords.

Read more: 7.4 million records at Goldwin: the weak point was the bridge, not the storefront · Four million records from one payment interface: what Japan's Pizza Hut breach means when the data is the last four digits and an expiry date · Device-code phishing: 468 rogue devices across 305 organisations in Microsoft 365, and a password reset does not evict the attacker
