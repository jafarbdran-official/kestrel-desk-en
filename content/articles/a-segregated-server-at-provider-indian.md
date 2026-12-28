---
title: "A \"segregated server\" at a provider: Indian companies discover the boundary is not where they drew it"
date: "2026-12-22"
category: "Tech News"
slug: "a-segregated-server-at-provider-indian"
summary: "On 21 December, India's Shree Renuka Sugars told the Bombay and National stock exchanges, under Regulation 30 of the disclosure rules, that it had experienced a cybersecurity incident \"involving a ransomware attack\" the same day, that it was assessing the situation and taking appropriate measures."
cover: "/assets/covers/a-segregated-server-at-provider-indian.webp"
tags: ["Tech News"]
---
On 21 December, India's Shree Renuka Sugars told the Bombay and National stock exchanges, under Regulation 30 of the disclosure rules, that it had experienced a cybersecurity incident "involving a ransomware attack" the same day, that it was assessing the situation and taking appropriate measures. The same day, Welspun Living said it had detected a cybersecurity incident involving a "segregated" file server operated by one of its service providers, that the impact appeared limited and that its operations were unaffected, NDTV Profit reported on 21 December.

The idea worth pausing on is the word "segregated". It is used in these filings as reassurance, but it describes a network design, not a level of security. A server separated from the core network is still a server holding the company's files, still under another party's control with that party's permissions, engineers and patch cycles. When it is breached, the question is not whether it was segregated but what data sat on it, and who holds a copy.

The technical condition that makes this kind of incident recur is that companies moved work to outside providers without moving responsibility. A provider gets an administrator account, a backup path and remote access for technical support, all of them doors that never appear on the network diagram shown to the board. When the company says the server was "segregated", it says damage should not reach production systems, which is sometimes true, but says nothing about the data.

The group that thinks it is safe is the company keeping its files with a provider "too small to attract attention". The small provider is least able to detect a breach, least able to absorb the cost of a forensic investigation, and most likely to be an early victim of criminals looking for a way into its customers. When a provider serving ten companies is breached, each of them becomes a separate incident in disclosure and one incident in reality.

The second group is the investor or customer reading the filing as a statement of fact. Welspun's filing did not name the provider, did not say whether data was copied or lost, and gave no estimate of any financial liability, according to NDTV Profit. The market therefore does not know the size of the incident; it knows the company had controls including vulnerability assessment, penetration testing, staff awareness, phishing simulation, managed security monitoring and controls inside Microsoft 365, according to the same report. The company was doing what is asked of it, and that did not prevent the incident. That is the lesson, not the exception.

The first decision a procurement manager or IT director needs is to write three obligations into the provider contract: notification of any incident touching the company's data within hours rather than days, a right to audit, and a defined remedy for negligence. A contract without those clauses is a contract for a service, not for security.

The second is to classify data before signing: which files may leave your network at all. Many incidents are serious not because the attacker was skilled but because a file should never have been there. The third is to test the provider rather than trust it: asking for a recent penetration test result, and for their last incident and how they found it, reveals more than a compliance certificate.

A question specific to sugar does not appear in the filing: a sugar mill runs on cane weighbridges, a farmer supply system and payments tied to weight, all of them digital systems in modern plants. If they are hit, it is not email that stops but weighing and payment for the cane, and a two-line disclosure does not say that.

The context that makes the two incidents matter more than their size is that Indian companies saw other events in the same days: NDTV Profit reported that Bank of India halted an app in Kenya after unauthorised access to cloud infrastructure, and that Bank of Maharashtra disclosed a breach in the preceding days. Banking and food together mean the question is no longer where a company sits, but which chain of services it depends on.

One note on the disclosure itself: Shree Renuka Sugars said the incident "involving a ransomware attack" and named no affected systems, no operational disruption, no financial impact and no group, according to NDTV Profit. That is the minimum the regulation allows, but it leaves the investor unable to size anything, and the farmer or distributor dealing with the company unable to know whether shipments will slip.

The difference between the two disclosures is itself useful: the first named the kind of attack, the second named the shape of the relationship. Neither said what was lost. Reading them together shows companies announce what the law requires them to announce, not what people need to know.

What remains unknown should be said: what data sat on the provider's server, who the provider is, whether data was copied, and which group carried out the ransomware attack on the sugar company. What is established is that two Indian companies disclosed incidents on 21 December, that one involved ransomware, that the other tied its incident to a third-party server, and that the two filings together do not say enough.

Read more: خمسة أسابيع بلا شبكة: مستشفى ريفي في نيوهامبشير يعود إلى الإسعاف بعد انقطاع دام أطول مما تتحمله الخطة · «وان باسوورد»: ثلاث حواجز سقطت واحدة بعد الأخرى، والتشفير وحده هو ما أنقذ الخزائن · «كيكلوك»: حين يعرف نظام الدخول أن أحداً دخل ولا يعرف من دخل
