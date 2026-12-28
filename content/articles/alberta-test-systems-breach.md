---
title: "Alberta: 350,000 people in test systems, and numbers that cannot be changed"
date: "2026-12-27"
category: "Data Leaks"
slug: "alberta-test-systems-breach"
summary: "The government of the Canadian province of Alberta says a security incident was reported to it on 12 December, that an investigation confirmed someone got into government systems without permission, stole information and published some of it online, and that what may have been exposed includes names, dates of birth, addresses, Alberta health care numbers and social insurance numbers, with up to about 350,000 people…"
cover: "/assets/covers/alberta-test-systems-breach.webp"
tags: ["Tech News", "Data Leaks"]
---

The detail that makes this incident different from others this month is the kind of system the attackers entered. According to CBC on 22 December, the target was the government's development and testing systems, which hold a mix of real and fictitious data. The government says the hackers reached 500 gigabytes of data.

That sentence deserves a slow read, because it describes a common mistake rather than an accident. A test environment is built to run systems before they go live, and the developer needs realistic data to test on, so takes a copy of production. The copy stays, gets copied onto less guarded servers, and logging, monitoring and patching are lighter there, because it is "not production". Then it turns out the copy holds real health care numbers and real social insurance numbers, that its protection is thinner, and that nobody was watching it.

So who is actually exposed here? Not only the people who appear on the list. Health care and social insurance numbers in Canada are not passwords, and they do not change once stolen. Someone whose number was taken spends years explaining why they need to verify their identity twice, why a clerk will not open a file, why an alert appears every time they try to open an account. The harm does not land on the day of the leak; it lands every time they are asked to prove they are who they are.

There is a second layer of exposure: the people who work on those systems. Teams building test environments are measured on delivery dates, not on how many real fields they left in a database. The manager who signs off production does not sign off the test environment. So the question "who allowed real data in there" has no owner in most organisations, which is precisely why it stays.

The decision a technology or data protection manager at a large organisation needs begins with three questions that can be asked today. First: how many copies of production data exist outside production, where are they, and who can reach them. Second: are we using techniques that keep data usable for testing without keeping it real, such as synthetic generation, masking or encryption, which have become practical rather than theoretical. Third: is the test environment covered by monitoring, alerting and security patching the way production is, or is it a permanent exception.

A fourth decision concerns notification, and it is where the Canadian case shows its true face. The Globe and Mail reported on 23 December that those affected will not be notified until the new year, about three weeks after the incident was discovered. There may be a legitimate procedural reason, such as needing to identify names precisely and avoid notifying people who were not affected. But the time gap in incidents like this is the difference between a citizen who is ready for a suspicious call and one who answers it.

The context that makes this incident less of an outlier than it looks: a CBC-cited analysis by the data intelligence firm S2W found that 5,984 organisations had ransomware infections posted on leak sites in the first half of 2026, up 1,555 on the first half of 2025, with 44 new groups emerging in the same period. The group that claimed responsibility for the Alberta attack, called Azur, had no public profile before this month, claimed other attacks in the same period, and describes itself as a collective driven exclusively by financial interest with no interest in publicity.

That description is worth pausing on, because it changes the expectation. A group that does not want publicity wants payment, and does not need to publish everything it took to prove it is serious. Which means the worst outcome is not what has been published, but what has not been published yet.

And we should say what the official sources do not: no detail on how entry was gained, no word on how long the attackers stayed, and no breakdown of how many had data published as against how many may be affected. The government says the numbers may change, which means the current figure is an estimate, not a count.

One simple question every organisation can ask itself tonight: if someone entered our test systems, what would they find? In most organisations nobody knows the answer, and that is the problem.

The lesson beyond Alberta: the worst place for real data is the place nobody watches because it is "not production". And data that cannot be changed, such as insurance numbers, deserves to be kept out of test environments by decision, not by advice.
