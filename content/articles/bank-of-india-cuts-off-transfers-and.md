---
title: "Bank of India cuts off transfers and new beneficiaries after an intrusion in the transaction path"
date: "2026-12-24"
category: "Tech News"
slug: "bank-of-india-cuts-off-transfers-and"
summary: "Bank of India stopped money transfers and the addition of new beneficiaries across its retail and corporate digital channels on the evening of Thursday 24 December 2026, after detecting an attempted intrusion inside the path its transactions pass through. The state-owned lender said the login credentials of a small number of customers are suspected to have been exposed."
cover: "/assets/covers/bank-of-india-cuts-off-transfers-and.webp"
tags: ["Tech News"]
---
The disclosure filed with the exchanges described the event in a single line: an attempted cyber incident detected in the transaction flow of its Universal Application, with the credentials of a few customers suspected of compromise.

What actually stopped is wider than transfers. Retail internet banking, retail mobile banking and corporate internet banking were suspended, along with new beneficiary additions and QR code payments. The Omni Neo mobile app still shows balances and statement activity but will not move money.

The bank gave no restoration date. It said technical teams are working to bring services back and that a detailed assessment is under way, adding that on the information available so far there is no material impact on domestic operations, financial performance or business continuity.

The cut-off is the story. The bank did not describe a network broken into from outside; it described valid customer logins possibly used by someone else. When a customer's own credentials are the entry point, the only control still worth anything is stopping the money, and that is what it did.

Beneficiary addition is the step a fraudster cannot skip. Money does not leave a victim's account for the attacker's account directly; it goes to an intermediary account that has to be added to the profile first. Blocking additions breaks the chain at its first link even while the rest of the platform is still running.

Suspending QR payments says something more. The exposure did not stay inside large transfers; it reached the small daily payments a very large retail market depends on. Those payments usually run on a linked device or a token rather than a password typed at a login screen, which makes suspending them a broader decision than switching off a transfer button.

The incident does not stand alone in the sector. Days earlier Bank of India reported an unauthorised access attempt against the mobile banking application of its Uganda subsidiary, suspended that application's network zone and began reviewing system logs. In the same week Bank of Maharashtra disclosed a fraud of about 92.54 crore rupees routed through 1,113 transactions into accounts at 57 banks between 14 and 17 December; Pune police said those behind it worked through administrative access to the bank's online banking system.

Indian Bank restored its internet banking after a three-day disruption, and on 24 December SBI Life disclosed a suspected security event in one of its internet-facing applications after an unusual volume of requests from a handful of IP addresses. It blocked those addresses and traffic returned to normal.

Four disclosed incidents in one banking sector within days is not a run of operational accidents. It reads as a campaign aimed at accounts rather than servers: stolen credentials, administrative access, or an internet-facing application used as the way in, followed by moving money through a wide account network that is hard to trace.

The cost lands first on people who had no part in it. A customer who cannot move a salary or pay a bill at the end of the month is not a party to the incident, but carries its outage. The practical question is therefore not whether their data was taken but what they do when service returns: change the password, read the statement for movements they do not recognise, and question any beneficiary they did not add.

Two numbers the filing did not give decide how large this is: how many customers' credentials were exposed, and where the attacker entered the transaction path. Until both are answered, the cut-off is a correct measure in the right place, but it is not an explanation.

Read more: Sham Cash between a hack rumour and a licensing fact: who holds your salary data? · Syria's central bank grants Lirtek the first preliminary e-payment licence and requires Sham Cash to regularise its status · Wockhardt announces a ransomware attack and says nothing: how a market is told about an incident without details
