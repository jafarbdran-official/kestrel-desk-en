---
title: "Pulmuone reports 570,000 affected two days after Lotte On: a building entrance code is not a record, it is a secret that should never be stored"
date: "2026-12-12"
category: "Tech News"
slug: "pulmuone-reports-570000-affected-two"
summary: "The Korean food company Pulmuone has said the data of about 570,000 people may have been exposed, including 162,000 registered customers, 14,000 people who received gifts through its gifting service, and 393,000 dormant members. The company said an outside intruder reached its system at about 8:32 p.m. on 9 December and viewed customer data without authorisation, according to SBS and the Financial News."
cover: "/assets/covers/pulmuone-reports-570000-affected-two.webp"
tags: ["Tech News"]
---
The list the company published covers nine types of data: user IDs, encrypted passwords, names, phone numbers, email addresses, dates of birth, gender, addresses, and shared apartment entrance passwords. Pulmuone announced the incident in a notice under the name of chief executive Lee Woo-bong on the Shop Pulmuone website and sent individual text messages, and said it listed every field that might have been exposed because it cannot determine exactly what leaked for each customer.

This is the second incident of its kind in three days. Two days earlier Lotte On reported a breach affecting 7.14 million members, and the same field, the shared entrance password, was on that list. The same field appearing at two large companies is not coincidence but a sign of a common practice in Korean e-commerce: the building door code is requested to make delivery easier, so a driver can open the entrance and bring the order to the door instead of leaving it in the street.

The technical question worth stopping at is why passwords are stored "encrypted" while the entrance code is stored in readable form. The answer is that the company knows how to protect a secret it never needs to read, so it stores the password in a form that cannot be reversed. The entrance code is useless if the driver cannot read it, so it must be stored in a form that can be read, which turns every backup and every breach into a direct leak of a physical secret.

That is the core point: some data can only be protected by not collecting it. The entrance code can be encrypted, but encryption means a key exists somewhere, and whoever reaches the system and its key reads the code as the driver does. It can be hashed, but hashing prevents reading and so destroys its function. The field itself is the defect, not the way it is stored.

That makes the management decision clear and harder than it sounds: platforms must redesign the delivery path so it does not need the entrance code at all, through delivery at the gate, a call on arrival, parcel lockers, or a one-time temporary code the customer issues for a specific shipment instead of a permanent code belonging to the whole building. Any compromise that accepts storing the permanent code in the platform's database reproduces the same problem.

Who is actually exposed matters here. The first is the account holder: name, phone, address, perhaps email. The second, and wider, group is everyone living in the same building, because a shared entrance code does not belong to the person who placed the order. A company that collected the code "to make delivery easier" spread risk onto people who never signed up with it and never agreed to anything, and that kind of harm does not appear in the count of affected people to whom the company sends messages.

The scale of the problem shows in a small detail of the announcement: the company said it listed every possible field because it cannot determine what leaked for each customer. That means it holds logs that do not allow it to know what was actually read, a logging weakness no less important than the breach. An organisation that knows what it stores but not who read what cannot tell people what to protect themselves against, so it hands them a full list to deal with.

Practical harm does not stop at direct theft. Anyone holding a home address and the entrance code knows how to reach the apartment door, and knows when a parcel is on its way if order data is also exposed. With the resident's name and phone number, a convincing call at the door or on the phone can be built. That is what makes this data more dangerous than a stolen email address, even though the first looks like "a small number" and the second looks like "sensitive data".

What is required from the Korean regulator, after two identical incidents in three days, is not consumer awareness campaigns or a fine on one company but a clear rule: a shared entrance code is not personal data to be collected with consent, it is a physical secret belonging to a group of residents and should not be stored in e-commerce systems. Such rules already exist in other fields where physical access secrets are involved, and there is no reason to exempt shopping.

For an affected person the first steps are practical: change the building code if possible, tell the building management if it is not, change the shopping account password and any other account using the same one, watch for any shipment or refund request in their name, and be wary of messages that cite their order details and ask them to confirm data. Above all, they should know that the "entrance code" field in their profile is the thing to delete, not merely to update.
