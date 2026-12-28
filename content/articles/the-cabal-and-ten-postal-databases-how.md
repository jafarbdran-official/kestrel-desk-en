---
title: "The Cabal and ten postal databases: how a breach story is built before it is confirmed"
date: "2026-12-22"
category: "Tech News"
slug: "the-cabal-and-ten-postal-databases-how"
summary: "Updated 22 December 2026: After this report was published the US Postal Service confirmed that a cyber incident took place and said it had been contained, without confirming that any data was stolen. What it said has been added at the end of this report."
cover: "/assets/covers/the-cabal-and-ten-postal-databases-how.webp"
tags: ["Tech News"]
---
Update, 23 December 2026: the US Postal Service told BleepingComputer that it identified suspicious activity, immediately began its incident response procedures, and that the incident was contained with remediation measures implemented, adding that there is "no indication of a widespread attack against the Postal Service enterprise". The statement has not confirmed the theft of customer or employee data, and what the group published remains unverified.

A group calling itself "The Cabal" posted on 19 December what it said was a 7.7MB sample of ten databases stolen from the United States Postal Service, and offered to release the rest for payment, according to tracking by Ransomtracker reported by IT Pro on 22 December. The group was not known before the start of this month, which makes it about three weeks old.

What the group claims the full set contains: identity numbers, an employee directory, corporate locations, postage transactions, payments made by cheque, and 5,700 passwords stored in plain text, according to Reuters. What it has not provided: how it got in, or any independent evidence that the data came out of postal systems at all.

The Postal Service's position is measured. A spokesperson told Reuters the service was aware of the claims, was investigating and protecting against intrusions, but would not confirm whether data had been stolen or accessed. The spokesperson said there was "no indication of a widespread attack against the Postal Service enterprise" and that its systems remained available and operational for the public through the holiday season.

Ransomtracker stressed that the claims are unverified, and added a possibility that deserves to be read seriously: that the data, if it was stolen at all, may have arrived through a third-party supplier rather than from postal systems directly, because the group referred in its statement to a specific business service called PostalOne. That changes which organisation is responsible, and with it the meaning of the whole incident.

The point worth pausing on is that the sample is the instrument, not the evidence. A 7.7MB file is not a leak but a commercial offer: enough is published for a journalist to believe it and build a story, and enough is held back for someone to pay. In that order, news coverage becomes part of the pressure rather than a result of it.

Why does it matter even if it is never confirmed? Because the value of postal data is not in its secrets but in its ordinariness: addresses, employee names, mailing transactions, cheques. That is precisely the material that makes a phishing message look real and a "your parcel is on hold" text read with more confidence. The holiday season is the season in which those messages work at full volume.

The context that places the incident is that as many as 80 US government organisations have been hit in recent weeks, many through the NemesIIS flaw in IIS servers, including the Department of Justice, NASA and the Patent Office, according to IT Pro. It has not been confirmed that the same flaw was used at the Postal Service, or that the postal incident was a breach at all.

The practical rule for a reader does not change whether the leak is confirmed or not: do not follow a link in a message telling you a parcel is on hold. Go to the carrier's own site or app and open the tracking number there. A fraudster does not need all of your data, only your name and a convincing tracking number.

What remains unknown: how much actually left, where it came from, whether any payment was made, and whether the route to postal data was an outside supplier as Ransomtracker suggests. What is established is that a three-week-old group published a sample on 19 December of what it said were ten databases, and that the Postal Service is investigating and has confirmed nothing yet.

Read more: Your parcel is held, pay a small fee: why tiny charges work better than large ones · A leak at the shipping company, not the wallet: what addresses of parcel owners mean · They ended the contract in October and the data arrived in November: the gap nobody checks

The Postal Service told BleepingComputer on 22 December that it was "aware of this incident", that on identifying the suspicious activity it immediately began its cybersecurity incident response procedures and took the steps needed to investigate, contain and remediate, that the incident "has been contained" and remediation measures implemented, and that "based on our investigation to date, we have no indication of a widespread attack against the Postal Service enterprise". It did not confirm whether any data was stolen, and the group remains the only source for every figure about how much was taken.

What that changes is the status of the story: it moves from a group's claims to a confirmed incident with clear limits. The Postal Service says something happened and that it was stopped; it does not say what left. That is the right order in an incident like this: confirm the event first, then establish the scope, and never let the scope be set by the party asking for money.
