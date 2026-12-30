---
title: "Indonesia: ransomware on the national population registry and \"no evidence of a leak\" on day six"
date: "2026-12-30T15:34:58+03:00"
category: "هجمات الفدية"
slug: "indonesia-dukcapil-ransomware-registry"
summary: "The Directorate General of Population and Civil Registration at Indonesia's Ministry of Home Affairs said a ransomware attack was detected on 24 December against outdated servers at several district and city civil registration offices and against supporting servers in the data ce"
cover: "/assets/covers/indonesia-dukcapil-ransomware-registry.webp"
tags: ["Indonesia", "population registry", "ransomware", "early detection", "backups", "public services", "disclosure"]
---

The Directorate General of Population and Civil Registration at Indonesia's Ministry of Home Affairs said a ransomware attack was detected on 24 December against outdated servers at several district and city civil registration offices and against supporting servers in the data centre. Director General Teguh Setyabudi told Tempo on 28 December that blocking was applied the same day across 514 regional offices nationwide, that all provincial offices had resumed service, and that 446 of the 514 district and city offices were gradually serving the public again.

The number 514 is the real story, not the name of the malware. Indonesia's population registry is not an administrative database: it is the source on which the electronic identity card, birth certificates, family cards, marriage and divorce records are built, and what the social protection portal, SIM card registration and electronic signatures depend on. When it fails in 514 offices in one day, a citizen does not lose a digital service, they lose the ability to prove who they are to anyone.

The government said initial analysis of logs shows no indication of population data being leaked, that forensic examination continues, and that it has not identified the actor, the ransomware family or the motive. That wording is precise and should be read as written: "no evidence yet" is not "nothing leaked". The difference decides whether citizens face an outage or an undiscovered mass identity theft.

Here the expert warning Kompas published on 30 December matters. Ardi Sutedja, chair of the Indonesia Cyber Security Forum, said early detection was not running, that it was never discussed, and that the government moved after services collapsed rather than before. He added that ransomware crews do not attack on day one: they infiltrate, map the network, steal credentials and plant persistent access over several days before pressing the encrypt button.

That sentence is the key to the whole incident. If the attacker was inside for days before 24 December, the right question is not whether data leaked on the day of discovery, but whether it was copied before encryption. In most modern ransomware operations copying comes first, because the group needs leverage after negotiations fail. "No evidence in the logs" therefore means the logs we are reading did not show copying, not that copying did not happen.

Who is actually exposed? Every Indonesian citizen holding an electronic identity card, which is hundreds of millions of people, because the national registry is the reference everyone accepts. The second exposed party is every institution that relies on it: a bank opening an account, a telecom registering a SIM, a subsidy programme checking eligibility. And the party that believes it is out of scope is the small local office that says it holds no data, when it is in fact a window onto the centre, and the path through which the infection reached 514 offices.

The decision for a government institution here has five items, all known to technical teams and usually done only after the event. First, network separation, so an office in a remote district reaches the heart of the national registry through one defined interface and nothing more. Second, real early detection, meaning monitoring of internal traffic and alerts on strange behaviour before encryption, not monitoring availability after the collapse. Third, backups that are offline and whose restore has been tested, because a connected backup is encrypted with the original. Fourth, credential rotation after any incident, because whoever planted persistent access returns with an old password. Fifth, staged disclosure with dates and numbers, not one statement at the start followed by silence.

For a citizen, what helps in practice: keep paper or photographed copies of core documents, do not depend on a single app to prove identity, and watch in the coming weeks for any contact asking for identity data on the pretext of "compensating for the outage". Large incidents always produce a wave of fraud that borrows the institution's name.

The lesson beyond Indonesia: a state that turns its citizens' identity register into a single gateway for every service creates real efficiency, and at the same time creates a single target that only has to fall once. The question is not whether it falls, but whether it falls after its restore from a clean copy has been tested.
