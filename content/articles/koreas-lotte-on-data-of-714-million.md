---
title: "Korea's Lotte On: data of 7.14 million members leaked, including shared-entrance passwords and customs clearance codes"
date: "2026-12-12"
category: "Tech News"
slug: "koreas-lotte-on-data-of-714-million"
summary: "Lotte On, the e-commerce platform operated by Lotte Shopping in South Korea, has reported that the data of about 7.14 million members was exposed in an incident that began on 5 December, according to Yonhap, Chosun and the Financial News."
cover: "/assets/covers/koreas-lotte-on-data-of-714-million.webp"
tags: ["Tech News"]
---
In a notice on its website on 10 December, the company said it confirmed customer data had leaked at about 10 a.m. on 5 December through unauthorised external access, and that the attack used "abnormal system calls" from outside the company to carry out illegal logins. It said the number of affected members identified so far is about 7.14 million, that 3.36 million of them had only their Connecting Information, used to identify a person, exposed, and that 3.78 million had additional membership information exposed as well.

That is where the difference between breaches shows, because the list of exposed fields is wider than a reader might expect: name, mobile phone number, email address, user ID, date of birth, gender, LOTTE Members customer number, personal customs clearance code, delivery information and shipping address and contact numbers, the shared-entrance password of the building, refund account information, and order details.

Two fields in that list deserve particular attention. The first is the shared-entrance password, the code that opens the door of an apartment building or complex and is normally shared by every resident. Its leak does not concern only its owner but everyone living in the same building, because it hands over knowledge of the code that is supposed to protect a physical entrance. The second is the personal customs clearance code, an identifier used in customs procedures and abused to impersonate someone when importing shipments or acting in their name.

Lotte On said it learned of the incident around 7 December, immediately blocked the attacker's IP address and access path, reported it to bodies including the Korea Internet and Security Agency and the Personal Information Protection Commission, and asked the police to investigate the cause and whether there was further damage. It added that it is notifying customers on its website and sending individual notices, and that it is conducting a full investigation of the application programming interfaces used to connect with external systems.

In a statement reported by Korean newspapers, Choo Dae-sik, chief executive of Lotte E-commerce, said: "I sincerely apologise for not being able to protect our customers' precious personal information", adding that the company would prevent further leakage and the spread of damage and strengthen its security system so the incident does not recur.

The company noted that technical limits prevent it from identifying which fields leaked for each individual customer, so it notified everyone of all the fields that may have been exposed. That choice is understandable in the name of transparency, but it puts the burden on the member: someone handed a list of ten fields does not know which ones apply to them, so they have to treat them all as exposed.

The question that imposes itself here is why an e-commerce platform holds the shared-entrance code of a residential building at all. The usual answer is that the code is requested to make delivery easier, so a driver can open the building door and hand over the order. That is a clear example of a trade made for a small convenience, whose price turns out to be data belonging to people who never agreed to have it stored somewhere they do not control. Platforms that request this field know it is neither payment data nor identity, so they file it under "delivery information", when it is in fact a key to a home.

The timing also deserves attention: the leak happened on the morning of 5 December and the company learned of it around 7 December. Two full days before the access path was blocked. That is not necessarily negligence, since detection depends on what monitoring systems see, but it explains why the volume of exposed data is larger in incidents discovered by chance or by an outside complaint rather than by an internal alert.

In terms of real damage, the most dangerous part of this leak is not the email or the date of birth but the combination of identity data, home address, entrance code and refund account. That combination is enough to build a convincing call, to request a refund to an account the victim does not own, or to appear to a neighbour as someone who knows the door code.

On response, the first thing an affected person should do is change the shared-entrance code if possible, tell the building management if it is not, change the Lotte password and any other account using the same one, watch for any refund or shipment request in their name, and be wary of messages asking them to confirm payment details in the coming weeks.

The question that keeps recurring in Korean incidents and elsewhere remains: how are records of this size read through "abnormal calls"? The usual answer is that an internal interface trusted its source without verifying it enough, and that monitoring was watching the number of requests rather than their shape. The full investigation of the interfaces that the company announced points to that same possibility.
