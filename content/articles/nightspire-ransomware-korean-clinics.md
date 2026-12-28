---
title: "NightSpire: A New Ransomware Strain Hits 136 Small Clinics and Hospitals in South Korea and Demands 10 Percent of Sales"
date: "2026-12-08"
category: "Tech News"
slug: "nightspire-ransomware-korean-clinics"
summary: "South Korea's National Police Agency said on December 8 that it has opened an investigation after confirming infection attacks with a new ransomware strain called NightSpire against small and mid-sized hospitals and clinics in the country. According to the agency Newspim, the attack hit 136 hospitals and clinics, and the damage went as far as closing some of them."
cover: "/assets/covers/nightspire-ransomware-korean-clinics.webp"
tags: ["Tech News"]
---
South Korea's National Police Agency said on December 8 that it has opened an investigation after confirming infection attacks with a new ransomware strain called NightSpire against small and mid-sized hospitals and clinics in the country. According to the agency Newspim, the attack hit 136 hospitals and clinics, and the damage went as far as closing some of them. Police are tracking the attackers in cooperation with foreign agencies including the US Federal Bureau of Investigation (FBI).

### How the attackers reached the clinics

According to the police analysis as relayed by Newspim and The Herald Business, the attackers first break into the systems of companies that build and maintain medical information systems, then install remote-control software to get into hospitals and clinics, then deploy the ransomware. This pattern, entering through a trusted technology provider, multiplies the impact because breaching one provider opens the doors of all its customers. The two sources do not name the companies that were breached first.

### Double extortion

The program does not stop at encrypting files. It steals internal data beforehand, then demands 10 percent of the victim's sales and threatens to publish the material if the sum is not paid within a set deadline. This is known as double extortion. Police say the damage in Korea falls mainly on small and mid-sized hospitals and clinics, but it has been recorded in a variety of sectors around the world.

### The effect on patients

According to The Herald Business, some clinics whose files were locked could not reach patient medical records or use their hospital information systems, and had to suspend operations. The sources do not give the number of patients affected or say whether stolen data has actually been published.

### What the authorities did

Police said they secured evidence as soon as they learned of the damage and began recovery work with the Korea Internet & Security Agency. Using a program they developed themselves, they restored more than 6.27 million encrypted files from five small and mid-sized hospitals and clinics. Together with the agency and the Health Insurance Review and Assessment Service (The Herald Business calls it the Korea Social Security Information Service), they issued a bulletin for medical institutions covering attack methods, indicators of compromise, and prevention and response measures.

### The bulletin's recommendations

According to Newspim, the bulletin included separating medical information system networks from external networks, controlling external access such as VPNs and remote connections, strengthening account management with multi-factor authentication, and turning on secure backups. It asked institutions to report promptly when they suspect an infection. Police said they would share any further threat information with the agencies and companies concerned.

### What this means for small clinics and patients

These are my general recommendations. A small clinic has no security team and relies on a single system provider. It should therefore ask the provider in writing how it protects the remote access tools it uses to reach the clinic's network, ask for a separate account for each user with two-step verification, and keep a backup that is not connected to the network and actually test restoring it. A patient whose clinic went down should ask what happened to their records and should not respond to messages or calls claiming to come from the clinic and asking for data or payment.

### Why small clinics look like targets

This is my analysis, not from the sources. A large hospital usually has a security team and access controls, while a small clinic relies on an outside provider that handles the system, maintenance and remote access, and often does not know how those channels are run. An attacker who breaches one provider gets a ready entrance to dozens of clinics at once. Demanding a share of sales instead of a fixed sum means the attacker sizes up each victim, which points to advance calculation, but the sources do not say how the sizing was done. A clinic that cannot open its patient records for even one day loses income and patients' trust, which is what makes the deadline pressure effective.

### My view

This is my personal opinion. I think the most important thing in the news is not the name of the malware but the entry link, the IT maintenance companies. A small organization can behave well and still be breached through a party it trusts. I think restoring millions of files from five institutions with a program the police built is reassuring news, but it does not mean all 136 cases were recovered, since the sources do not say so. I am waiting to learn whether patient data was actually leaked, because that will decide the real scale of the harm.
