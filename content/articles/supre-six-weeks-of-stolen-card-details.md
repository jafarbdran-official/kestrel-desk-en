---
title: "Supré: six weeks of stolen card details, and the only thing shoppers noticed was an error message"
date: "2026-12-24"
category: "Tech News"
slug: "supre-six-weeks-of-stolen-card-details"
summary: "Attackers took card details from shoppers on Australian fashion retailer Supré's website for more than six weeks, from 10 November to 24 December 2026, ABC News has revealed. The campaign was not found until two independent researchers documented it on 23 December, the day before it was stopped."
cover: "/assets/covers/supre-six-weeks-of-stolen-card-details.webp"
tags: ["Tech News"]
---
The method was not a breach of the store's server but a fake payment window drawn on top of the real one. When a shopper reached the card step, the genuine fields were hidden and look-alike boxes appeared in their place, collecting the number, expiry and security code and sending them to the attackers before closing, at which point the real payment window reappeared and the purchase completed normally.

The only thing victims noticed, according to Jamieson O'Reilly of the security firm Dvuln, which verified the attack for the ABC, was being asked to enter their details a second time. "Sometimes you type a character in wrong and it makes you do it all over again, and really that's all they would notice. They're just going to think that the website's buggy," he said, while the attacker already held the card and some personal information.

What was taken was not only the card: full numbers, expiry dates and security codes, along with names, email addresses, phone numbers and postal addresses. Analysis of the malicious code on the attackers' server showed it targeted about 30 per cent of the site's traffic, which explains why not every visitor saw the fake window.

The way in was not Supré's own site but a third-party website monitoring tool called SkyGlue. That is the part that repeats in nearly every case of this kind: the retailer's own code can be sound, while a vendor's analytics script runs inside the same checkout page and can reach what the customer types.

Supré said it had switched the tool off and thwarted the attack, and that its internal and independent security specialists had verified the site is now operating securely. It said it had notified affected customers without saying how many; public traffic data points to more than a million monthly visitors to the store, and 7NEWS reported that more than 30,000 customers were caught up in it.

The campaign was first documented by the UK researcher Scott Helme and separately by Sansec, a Dutch firm that tracks digital skimming. Sansec said Supré was one of dozens of retailers around the world hit the same way since October by a group researchers call QuickFetch.

Nothing indicates that shoppers who paid with a digital wallet such as Apple Pay, Google Pay or PayPal lost their details in the same way, because those wallets do not hand the full card number to the site. That is a practical distinction worth keeping: the protection here was not the shopper's awareness but how the wallet works.

The direct financial loss usually falls on the banks that issued the cards, which reimburse customers for unauthorised transactions, experts told the ABC. What is not reimbursed the same way is the bundle of personal data, a name, address, phone and email, which feeds later convincing phishing and impersonation attempts and survives the cancellation of the card.

The incident lands inside an unprecedented wave of financially motivated attacks in Australia this month, although mass skimming of checkout pages has so far been uncommon domestically. The practical advice for anyone who shopped there in the period: read the statement closely, ask the bank for a new card if the company notified you directly, and treat any message asking for card details again with suspicion, however official it looks.

What the statement does not change is the tally: six and a half weeks of work inside a single checkout page, a vendor tool nobody read, and a fake window that looked like an ordinary bug. The unanswered question is how many cards went out, and who pays for the data that cancelling a card does not take back.

Read more: 7.4 million records at Goldwin: the weak point was the bridge, not the storefront · The Cabal and ten postal databases: how a breach story is built before it is confirmed · Lebanon: a data classification policy before the Cabinet, and a national data centre launched ahead of it
