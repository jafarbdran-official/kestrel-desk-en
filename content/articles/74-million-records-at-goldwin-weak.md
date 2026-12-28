---
title: "7.4 million records at Goldwin: the weak point was the bridge, not the storefront"
date: "2026-12-17"
category: "Tech News"
slug: "74-million-records-at-goldwin-weak"
summary: "Late on December 4, Goldwin, the Japanese company behind The North Face, Helly Hansen and Canterbury in Japan, detected unauthorised access to its e-commerce system. Before dawn on December 5 it cut external access and shut the services down. On December 11 external investigators concluded that customer data had been extracted from the database and that part of it had probably left the network."
cover: "/assets/covers/74-million-records-at-goldwin-weak.webp"
tags: ["Tech News"]
---
Late on December 4, Goldwin, the Japanese company behind The North Face, Helly Hansen and Canterbury in Japan, detected unauthorised access to its e-commerce system. Before dawn on December 5 it cut external access and shut the services down. On December 11 external investigators concluded that customer data had been extracted from the database and that part of it had probably left the network. On December 16 the company published its third report: up to 7,443,198 records, with the entry point identified as the system used to exchange data between the online store and external systems.

### The bridge, not the storefront

That is the important technical finding, and it repeats across incidents. The surface a customer sees is usually hardened, with a firewall, monitoring and updates. The integration layer that connects the store to the warehouse, the membership system, payments and shipping runs behind it with broad permissions, no one watching, and thin logs. An attacker does not have to break the storefront if there is a back door wired into it.

Goldwin named that layer as the cause: the system handling data exchange between its e-commerce platform and outside systems. It did not name a specific vulnerability, which leaves the entry question open. Stolen credentials, an unprotected service account, or an API without adequate authentication all fit the description.

### The number is not the count of people

The data that may have leaked: names including their Japanese kana reading, addresses, phone numbers, email addresses, dates of birth, gender, member IDs, login IDs, hashed passwords, order dates and amounts, and the last four digits of some customers' payment cards. The company says full card numbers, expiry dates and security codes were not involved.

The scope is wider than current shoppers. It covers anyone who ever bought from the store, including people who closed their accounts, and it covers delivery-address data, meaning some people who never registered are affected too. The 7.44 million figure counts records, not people, and the company says so explicitly. The difference is not cosmetic: the number of people decides who receives a letter and who has to watch an account.

### What stays dangerous without a full card

The absence of full card numbers lowers the risk of direct payment fraud, but it does not remove it. A name in Japanese script with an exact address, a date of birth and a phone number is enough for convincing impersonation in Japan, where those fields are used to verify customers at banks and retailers. Add the login ID and the hashed password and the incident also becomes a password-reuse problem, if the hashing is old or unsalted. The company has not said which.

The hashing question is not a detail. A password hashed with a fast legacy algorithm such as MD5 or SHA-1 falls in hours on modern hardware, especially if it is short. bcrypt or Argon2 makes cracking expensive. The company has not named the algorithm, and that is exactly what decides whether customers need to change the password everywhere they reused it.

### Thirteen days offline

The timeline tells half the story. Detection on December 4, containment on December 5, the investigators' assessment on December 11, the third report on December 16, and the store back at 10:00 on December 17. Thirteen days without online sales in the biggest shopping month of the year, with other services suspended too: store reservations, custom print orders, in-store display screens, and parts of the four brand apps.

That exposes the cost of a common design: one customer identity serving four brands. It is efficient to build and it concentrates risk. A single failure in the shared layer stopped logins across The North Face, Helly Hansen, Neutralworks and Canterbury at once.

The response itself was fast at the start and slow at the end. Detection at ten in the evening and containment before dawn means a few hours, which is good. Confirming the extraction took six days, and getting back to selling took thirteen. That is normal for digital forensics, which has to rebuild what happened before containment, but it also means every extra day is charged to the retailer rather than to the attacker.

### What the company did well, and what is still missing

Goldwin published three reports in ten days, with dates and causes, said what was not taken as well as what was, and stated that it will not ask for account details, card data or a PIN by phone or email. That is a better standard of disclosure than many firms manage.

Three questions remain. First, how many people rather than how many records. Second, whether the hashed passwords are salted strongly enough to resist cracking. Third, whether the other integration systems were reviewed, or only the door the attacker used was closed.

Add the notification question. In practice, large Japanese companies prefer early voluntary disclosure, because delay turns into a bigger story. Goldwin did that, but it has not yet said how letters will reach someone who bought once years ago and is no longer an active customer, or the people behind delivery addresses whose email addresses it may not even hold.

### The lesson for retailers

The incident does not say the storefront was neglected. It says the middle layer between systems needs the review: least privilege for integration accounts, rotation of secrets, logging for every large database query, and monitoring of data leaving the network, not only traffic coming in.

For customers, the immediate step is simple: change the password if the account still exists, do not reuse it anywhere else, and treat any Japanese-language message that carries their exact name and address as suspicious until proven otherwise.

Read more: One parent company, three brands, one email: what the CDS Superstores breach means for The Range, Wilko and Homebase · One reviews platform and dozens of shops: how the Yotpo breach reaches Barnes & Noble and Rip Curl customers at once · Hargreaves Lansdown confirms theft of client data including National Insurance numbers and portfolio balances
