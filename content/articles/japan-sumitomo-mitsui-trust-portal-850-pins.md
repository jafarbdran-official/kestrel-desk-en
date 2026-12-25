---
title: "Japan: a portal for checking retirement savings held account numbers and 850 PINs, and the small number is the big risk"
date: "2026-12-25"
category: "Data Leaks"
slug: "japan-sumitomo-mitsui-trust-portal-850-pins"
summary: "Sumitomo Mitsui Trust Bank announced on 21 December that its online portal Sumitomo Mitsui Trust Life Guide and related systems suffered unauthorised access and that customer information may have leaked, according to ASCII.jp on 22 December and Japanities the same day, citing the Japanese announcement. The data involved reaches about 3.77 million records: some 3.6 million relating to defined-contr"
cover: "/assets/covers/japan-sumitomo-mitsui-trust-portal-850-pins.webp"
---

Sumitomo Mitsui Trust Bank announced on 21 December that its online portal Sumitomo Mitsui Trust Life Guide and related systems suffered unauthorised access and that customer information may have leaked, according to ASCII.jp on 22 December and Japanities the same day, citing the Japanese announcement. The data involved reaches about 3.77 million records: some 3.6 million relating to defined-contribution pensions, and about 170,000 savings plan applications.

The bank said it detected the unauthorised access on 18 December and disconnected the affected site from external networks, that on 19 December it found traces showing a third party had viewed customer data, and that it is investigating whether the data was taken out. It said the pension records include names, dates of birth and basic pension numbers, and that for about 210,000 people receiving payouts the data also covers benefit amounts and the numbers of the bank accounts they are paid into. The savings plan records include names, dates of birth and amounts saved, and in 850 cases the cash card PIN may have leaked. The bank said it took protective measures for accounts whose PINs may have leaked, is contacting their holders directly, and that as of the announcement no misuse or financial damage had been confirmed.

The news can be read as a large incident or as a precise one, and the difference between the two readings is what deserves a pause. Whoever reads 3.77 million assumes the risk is spread evenly, but the real risk gathers in three small fields: the bank account numbers of payout recipients, the basic pension numbers, and the PIN of 850 cards. The large incident is not in the large numbers but in the fields that open money or prove identity.

The technical precondition that made this possible is not complex: a portal a pension holder uses to see a balance and submit a savings application, so identity data and financial data collect in one place the user reaches from outside. The structural error is that a field like a cash card PIN should not be in the database of a display portal at all, because the portal needs to show a balance, not dispense cash. That field sitting where it is not needed means any flaw in that place becomes a flaw in money directly.

Who is actually exposed? The pension holder receiving payouts, because their account number and benefit amount are known to whoever read the record, a combination used in a convincing phishing message saying: this is the bank, there is an update to your transfer details. Then the 850 card holders, because the PIN together with the card number means a withdrawal before anyone reads a notice. For the remaining millions the risk is marketing and phishing rather than direct withdrawal, which does not make them safe, it makes their risk different.

Who thinks they are exposed but is not? Every customer of the bank who does not use this particular portal. The portal concerns defined-contribution pension members and savings plan applicants, and the bank has other services not mentioned in the announcement. Confusing "a bank whose portal was breached" with "all the bank's accounts are exposed" damages trust more than it damages money, and pulls people away from the right action.

The sentence that deserves the closest attention in the announcement is "no financial damage has been confirmed". That is a sentence about time, not safety: it means no trace had appeared by 21 December, not that none will. In incidents involving PINs and account numbers, the trace usually appears weeks later when the data is used in a withdrawal or transfer attempt, which is why the right response does not end with the announcement.

The decision an official at an Arab financial institution facing a similar case should take comes down to four points. First, separate movement data from display data: the PIN and full account numbers are not stored in a system from which a balance is displayed. Second, determine what the portal does not actually need and mask or remove it, because every extra field is a permanent obligation. Third, watch patterns and not only incidents: a third party viewing large amounts of data in a short time is a signal visible before the complaint arrives. Fourth, an notification plan that separates who must change a PIN today from who must watch an account, because a single general notice produces either panic or indifference.

One point on the financial sector in the region remains: many portals that let a user see a balance or submit an application store more data than they display, because they were built on one database instead of two systems. The difference between the two is not a large extra cost but a design decision taken before the incident, not after it.

What we do not know: whether the data was actually taken out, how many people the PINs cover after verification, whether they were used, and who got in. The bank said it is investigating, and that is the honest answer at this stage.

Read more: UAE: the SMS deadline ends on 31 December, and the sender-ID spoofer was working through an intermediary, not the network · Greece's DIAS: tax numbers and bank accounts went out, and the company calls the leak limited · KFC Japan: 17.45 million accounts under investigation, and prepaid card numbers went out with their PINs

Read this article in Arabic: النسخة العربية من هذا التقرير
