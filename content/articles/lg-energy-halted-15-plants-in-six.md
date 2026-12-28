---
title: "LG Energy halted 15 plants in six countries for three and a half days: the shutdown was an information problem, not a firewall problem"
date: "2026-12-12"
category: "Tech News"
slug: "lg-energy-halted-15-plants-in-six"
summary: "On 6 December, LG Energy Solution detected an external cyberattack on its network and shut down its systems and production at all 15 of its battery plants in six countries: South Korea, Poland, Canada, China, Indonesia and the United States."
cover: "/assets/covers/lg-energy-halted-15-plants-in-six.webp"
tags: ["Tech News"]
---
On 6 December, LG Energy Solution detected an external cyberattack on its network and shut down its systems and production at all 15 of its battery plants in six countries: South Korea, Poland, Canada, China, Indonesia and the United States. According to Yonhap, 14 of the plants were back at work by the evening of Tuesday 8 December, and the fifteenth, one of three factories in China, resumed on Wednesday 9 December. The Elec reported the shutdown lasted 87 hours.

The company told TechTarget it shut its systems down preemptively the moment the attack was identified, that it judged preventing greater damage the top priority, and that it then resumed production at all facilities. What matters in this incident is not the decision itself but what it exposed: in the first hour the company did not know how far the attacker had reached or how far the intrusion had spread. That left only the widest option, stopping everything.

Here the difference between two kinds of security capability that many managers conflate becomes visible. The first is prevention: a firewall, a hardened account, a strong password. The second is visibility: knowing within minutes which systems the incident touched, which production network they connect to, and which account moved. When visibility is missing, nobody can say production is safe or unsafe, so a full stop becomes the only way to turn "I don't know" into "I know".

The most important line in the technical analysis came from one expert: a network diagram may establish that systems were designed to operate independently, but it does not establish that they can actually do so under compromised conditions. That is a fundamental distinction, because many organisations treat diagrams of separation between IT and operational technology as a guarantee, while real separation is proven by testing, not by drawing.

At a battery maker that test is especially expensive. A battery line cannot be paused and resumed like a website: there are furnaces, coating lines, chemicals mid-process and half-finished inventory. A sudden stop means potential damage and a gradual, costly restart. The company paid a large operational price for containment, and would have paid less had it known in the first hour that the attack had not reached the plant networks.

This is where artificial intelligence stops being a vague headline and becomes part of the problem. One expert said AI does not need to invent new ways to compromise industrial systems, it only needs to make existing attacks faster, cheaper and more adaptable. That means the window a response team has to understand what happened is narrowing, while the size of the decision (stop or not) does not change. The difference between a correct decision in ten minutes and a wrong one in an hour can be measured in millions.

The timing deserves attention too: the attack was detected on a Sunday, a low-activity day at many plants, and even so operations did not resume for three and a half days. Had detection come on a normal working morning the decision would have been harsher, because stopping a line at full capacity is riskier than stopping one that is warming up. The company benefited from the calendar rather than from any particular readiness, and that is a kind of luck no plan can be built on.

Who was actually exposed here is not the consumer buying an electric car but three parties: the plant workers who stopped working, the carmakers whose lines depend on battery deliveries to a schedule, and suppliers along the materials chain. That is the difference between an attack on a retailer and an attack on a factory: the first shows up in customer records, the second in delivery schedules and penalty clauses.

The decision an operational technology manager should take from this is concrete: write a shutdown playbook in advance that names who owns the decision, which systems are isolated first, and how production resumes safely in stages, then test that playbook in an annual exercise where a system is genuinely isolated and the time is measured. An organisation that has never rehearsed separation does not know whether it works, and when it needs the answer it will not have one.

The last question for management is not "are we protected" but "how long do we need to know what happened". That number sets the cost of the next incident, and it is the number to manage and measure rather than assume.
