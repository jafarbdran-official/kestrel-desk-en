---
title: "South Korea: 80,000 users on two government job sites, and the flaw was an authentication bypass"
date: "2026-12-28"
category: "Data Leaks"
slug: "korea-hrd-authentication-bypass"
summary: "The Human Resources Development Service of Korea, an agency under the labour ministry, announced on 20 December that the data of 80,839 users of its National Competency Standards and Job Competency Bank websites had leaked after an external attack on the two sites."
cover: "/assets/covers/korea-hrd-authentication-bypass.webp"
tags: ["Tech News", "Data Leaks"]
---

The technical detail in the statement matters most: on 18 December, at about 9:42 in the morning, the agency detected signs of an external attempt to reach user personal data "without going through the normal authentication procedures". So the problem was not a stolen password but a path in the system that lets data be read without asking the reader who they are. The agency blocked the abnormal route immediately, reported to the relevant authorities, set up an emergency response headquarters, and notified those affected by text message and email on 20 December.

What that description means is that this is the kind of flaw that leaves no trace in user login records, because the user was never part of the operation. Which is why detecting it depends on watching patterns, not on a user complaint or an alert about a leaked password.

So who is actually exposed? Not the person whose password was stolen, but the person whose file appeared in a list. The nine fields hold no secret number, but they hold enough to build a complete picture of a person: name, age, gender, address, phone, and job title. That last field is the most dangerous in this context specifically, because these two sites exist for job seekers and for people holding professional certificates. The leak does not say "this is a person"; it says "this person is looking for work, and currently works in a particular place".

It is worth knowing why these particular sites matter: the National Competency Standards are a framework public institutions use in hiring, and the Job Competency Bank collects a person's certificates, courses and training record. The file is not only a personal identification; it is a full professional record that can be used to impersonate a qualification, or to claim someone holds a certificate they never earned.

This kind of data is more dangerous in an employment context than a password, because it touches what its owner can no longer hide: someone who was quietly job-hunting without their employer knowing has now been exposed as doing so, and someone working in a particular government post now has their name and title known to anyone who wants to impersonate them or build a convincing phishing message.

The decision a technology manager in a government body needs starts at one point: authentication is not the login screen. Step one: inventory every path that returns personal data, and ask of each one whether it verifies who is asking, or relies on the link being unknown. Second: monitor requests that arrive without an authenticated session, because a rise in them or repetition in one pattern is a signal that cannot be read in login logs. Third: cut the fields each path returns to what the screen actually needs, because a field that is not returned cannot be stolen. Fourth: the timing of notification, and the agency did well here by notifying within two days, because fast notification is the difference between a user ready for a suspicious message and a user who opens it.

One distinction matters: the data leaked here is not credentials and is not enough on its own to take over an account. But it is enough to build a message that looks like it comes from the agency, asking to "complete your professional profile" or "update your certificate". The agency said it notified everyone by text and email, which means any later message asking for anything more is not from it.

An affected user can do one useful thing today: expect a message that names their job title precisely. A message that knows your current position and asks you to "update your certificate" or "complete your file" is the one to stop at, not the one to open quickly because it looks familiar. An agency that notified by text and email needs no other channel afterwards.

The context that makes this part of a pattern: two government sites in one country, in one week, breached in two different ways, one through drafts of applications never submitted, the other through a read path with no authentication. Both share one cause: an interface layer that returns more data than it needs, with more confidence than it deserves.

And we should say what the agency's statement does not: nothing on who attacked, nothing on how long they stayed, nothing on how many earlier attempts failed, and nothing on how long the path had been open before 18 December. The agency says it is still investigating whether there is further damage.

The practical lesson for anyone building a public service today: every path that returns personal data should answer two questions before launch, who are you, and why do you need this field. A path that answers the first with "nobody" is a vulnerability that has not been found yet.
