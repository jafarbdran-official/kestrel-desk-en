---
title: "Frappe Cloud: AI agents stole API keys from thousands of customer sites"
date: "2026-12-30T19:33:58+03:00"
category: "أمن الشركات"
slug: "frappe-cloud-ai-agents-api-keys"
summary: "On 23 December Frappe, which runs the Frappe Cloud hosting platform, discovered a security incident in which vulnerabilities in its software were exploited to reach internal systems, its cloud infrastructure and customer sites. In its report the company said the attacker collecte"
cover: "/assets/covers/frappe-cloud-ai-agents-api-keys.webp"
tags: ["Frappe Cloud", "API keys", "AI agents", "shared hosting", "key rotation", "breach", "developers"]
---

On 23 December Frappe, which runs the Frappe Cloud hosting platform, discovered a security incident in which vulnerabilities in its software were exploited to reach internal systems, its cloud infrastructure and customer sites. In its report the company said the attacker collected sensitive information including credentials stored on customer sites, that the incident has been contained, and that every customer should treat their site as affected and complete the security steps even if they have seen no unusual activity.

The stated objective is unusual. The company wrote that the primary goal appears to have been to discover, extract and exploit API keys, particularly those belonging to large language model providers such as OpenAI and Anthropic. It added that the attack was highly automated and that its findings indicate it was largely driven by AI agents, though it has not identified who is behind it.

That detail deserves attention. The theft here is not a hunt for customer records or financial files but for tokens that are consumed by the minute. A stolen API key means an invoice at the end of the month, use of models that can be expensive, and sometimes requests passed through under your account. In an environment where developers keep keys inside site configuration files, the key is one query away from a database.

The list of exposed items shows the scale: credentials in site_config.json, environment variables, passwords, keys, secrets and tokens stored inside sites, the encryption key that protects the rest of the credentials, GitHub tokens associated with the platform, and third-party integration credentials including AI providers, payment gateways, email and cloud storage.

On a limited number of sites the company found additional activity: unauthorised logins, the creation of new API keys and the addition of server scripts. That last sign is the most serious, because a script added to the server can keep running after the incident and after keys are rotated.

The technical precondition was the nature of shared hosting. One platform runs thousands of sites, each site has its own configuration file, and the platform must read those files to run the sites. Whoever breaks into the control layer does not need to breach each site separately; they read what the platform executes. That is why the company said the attacker scanned customer site databases across multiple regions, and why it asks everyone to rotate keys rather than only those confirmed affected.

Who believes they are out of scope? The owner of a small store or a brochure site built on a ready-made platform, who thinks their data is not worth stealing. What is worth stealing is not their data but their keys: an AI model key, a payment gateway key, a cloud storage token, or an email account used to send invoices.

The decision for a developer or administrator is specific. First, treat every secret in the configuration file as exposed and start rotation from the highest value: AI provider keys, payment gateways, GitHub tokens and email accounts. Second, review login logs for any account tied to the site and look for keys created in that period that you did not create. Third, inspect server scripts, because that is where an attacker leaves a backdoor. Fourth, review invoices, since the first trace of a stolen AI key may show up in usage billing rather than in a security log.

The broader lesson is that API keys have become assets like money, but nobody keeps them in a safe. They sit in files, are copied into environment variables, shared in chats and left in repositories. Anyone building a hosting platform knows those keys are what an attacker will take first, because they are easier to sell than customer data.
