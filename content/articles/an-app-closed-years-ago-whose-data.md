---
title: "An app closed years ago whose data still sits with a former vendor: Koufu's lesson that shutting a service is not deleting it"
date: "2026-12-15"
category: "Tech News"
slug: "an-app-closed-years-ago-whose-data"
summary: "On 15 December, Singapore foodcourt operator Koufu confirmed that a breach on 26 May affected its discontinued EAT App, and that an unauthorised party accessed an archived backup hosted by a former external IT vendor, according to The Straits Times."
cover: "/assets/covers/an-app-closed-years-ago-whose-data.webp"
tags: ["Tech News"]
---
On 15 December, Singapore foodcourt operator Koufu confirmed that a breach on 26 May affected its discontinued EAT App, and that an unauthorised party accessed an archived backup hosted by a former external IT vendor, according to The Straits Times. The paper reported that the exposed records included names, email addresses, mobile numbers and encrypted passwords, that no card details were involved, and that the server held no data after April 2022. The company said the incident was "fully contained", that the database was deleted by 30 September, and that it had notified the Personal Data Protection Commission.

The incident is small in number and large in lesson. The app no longer exists, and a user cannot open an account to change a password, check anything, or see whether their name is in the file. When a service closes, the interface that connected the user to the company disappears, but the data stays somewhere else: with the vendor, in a backup, or in an archive nobody is responsible for any more.

The technical condition here is that the end of a vendor relationship does not mean the end of the data at the vendor. The former vendor hosted the backup and kept holding it after the contract ended and after the app closed. Nobody usually follows that file, because the project team was dissolved, the owner moved on, and the app left the priority list. That is how an archived copy becomes more important than the system itself: nobody watches it, nobody updates it, and nobody knows it is still reachable.

The people exposed here are a particular group: those who used an app that no longer exists. They do not normally receive a notice, because the company may not hold their current address, and the address they registered in 2021 may be abandoned. Encrypted passwords from that time may be weak today and may be reused elsewhere, which is the real risk: not card data, but an old key to a new door.

The decision for a company closing any service comes down to four items. The first is a register of discontinued services and their data, not only of live ones. The second is that the contract states deletion at the end of the relationship rather than "on request", with written proof of deletion. The third is to tell users at closure that their data will be deleted and when, because that is the only moment they have a chance to change their passwords. The fourth is a review a year after closure, because backups outlive projects.

The timing of the disclosure deserves a pause, because it is part of the story. The incident happened in May and the public confirmation came in December. The paper says the company confirmed it now, and that the database was deleted in September. I do not know from the reporting when the company first learned of it, and that is a material difference: late discovery is one thing, late notification is another. A reader should separate the two and ask the right question: when was it known, and when was the regulator told.

A note on the vendor is warranted too, because it repeats every time. A vendor breached years after a contract ends has not been breached "now"; a door has been open since then. A company that closes a service and believes the relationship ended with a signature discovers that the data is at the vendor rather than in its own store, and that responsibility for it is still its own in the eyes of the regulator and of the people whose data was taken.

What a user should do is limited but useful. The first is to change the password anywhere else it was reused, because encryption does not protect a weak password forever. The second is to accept that the notice may never arrive and to look for news about services used in the past. The third is to treat any message mentioning the discontinued app as suspicious, because whoever read the file knows the app's name and knows the user may have forgotten it.

What is not known should be said: the company has not disclosed the number of users affected, how the copy was reached, how long it stayed exposed, or whether the passwords have been cracked. What is established is that a discontinued app left its data with a former vendor, that the incident became public seven months later, that the company says it contained it and deleted the database, and that the broader lesson is that deletion must be demanded, documented and verified, because services end and backups do not end on their own. A user has no way today to check anything for themselves.
