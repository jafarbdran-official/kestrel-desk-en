---
title: "A US bank says attackers stole customers' Social Security numbers after impersonating employees, then demanded money"
date: "2026-12-12"
category: "Tech News"
slug: "a-us-bank-says-attackers-stole"
summary: "International Bancshares Corporation, the parent of International Bank of Commerce, said hackers stole Social Security numbers and account details of a large number of its customers, and that the incident was discovered on 26 November after a threat actor contacted the company claiming to hold that data and demanding money in exchange for not publishing it."
cover: "/assets/covers/a-us-bank-says-attackers-stole.webp"
tags: ["Tech News"]
---
International Bancshares Corporation, the parent of International Bank of Commerce, said hackers stole Social Security numbers and account details of a large number of its customers, and that the incident was discovered on 26 November after a threat actor contacted the company claiming to hold that data and demanding money in exchange for not publishing it. The company filed a notice with the Securities and Exchange Commission, reported by The Record and BreachNews.

According to the notice, the incident "resulted from the threat actor's sophisticated social engineering tactics involving the impersonation of Company personnel in communications with a Company employee in an attempt to gain unauthorized access to Bank and customer information". That sentence is the most important part of the story, because it means the attack did not begin with a server flaw or a stolen password, but with a call or message that appeared to come from a colleague.

The investigation found the attacker could not reach customer funds, but found a way into an offsite cloud account holding bank records, and exfiltrated data on 25 and 26 November. The stolen data includes names, account numbers, addresses, Social Security numbers and government IDs.

The company said it believes the threat actor no longer has access to the offsite cloud account, or the ability to reach bank information by the means used in the incident. It said it contacted federal law enforcement, and decided to notify the SEC after concluding the incident would have legal, financial and reputational consequences. No hacking group has claimed responsibility.

One detail deserves attention: the statement refers to an "offsite cloud account", meaning the records were not inside the bank's core network but in a separate cloud environment. That architecture is common because it makes work easier and cheaper, but it creates an additional surface that is not always guarded as strictly as the core system. An attacker who fails against the core may succeed against the copy that was placed somewhere else.

It also helps to understand why banks hold these fields at all. A Social Security number is legally required in the United States to open an account and file tax reports, and an account number is needed for every transfer. The bank cannot operate without this data, and the error is not in holding it but in an outside party reaching it through a cloud account that carried a copy. That point recurs in financial incidents: backups, analytics copies and cloud copies are often treated as less sensitive than the original, while they hold the same data.

The stolen list is precisely what financial identity fraud uses: a name, an address, an account number, a Social Security number and an identity document. A US Social Security number is changed only in rare cases and stays with its owner for life, which makes its leak more dangerous than a card that can be cancelled. With the account number and address, a fraudster can build a convincing call with the bank or with another body that asks for verification.

The timing deserves a pause too. The incident was discovered on 26 November and the regulatory notice came on 8 December, about two weeks later. The company says it notified after concluding the incident had material consequences, which is the usual disclosure standard. But the gap between the day of discovery and the day of announcement is the gap in which customers are exposed without knowing, unable to change a password, watch an account or freeze their credit.

The pattern the attacker chose also deserves attention: theft, then a demand for money in exchange for silence, then a regulatory notice. That is extortion without encryption, and it is cheaper than ransomware because it requires no system to be disrupted and leaves no operational trace that pushes a company into fast response. An institution that refuses to pay faces two options: disclose and absorb the cost, or wait. This company chose to disclose.

It helps to know that "social engineering" is not a vague phrase that absolves the technology. It describes a precise attack that starts with a call appearing to come from inside, and relies on knowing employees' names and company procedures. Defending against it is not a firewall but verification procedures that are not left to an employee's judgment: a request that cannot be executed over a single channel, confirmation from a number known in advance, and fewer permissions for the people who can be impersonated.

For customers, the first step is to watch statements and credit reports, freeze credit where available in their state, and be wary of any call asking them to confirm details or a verification code. It is also practical to turn on instant alerts for every account movement and to review the contact details on file with the bank, because a fraudster holding a number and an address often tries to change the contact channel before asking for anything. Above all, do not treat the caller's name as proof: the number on the screen is now as forgeable as the name.
