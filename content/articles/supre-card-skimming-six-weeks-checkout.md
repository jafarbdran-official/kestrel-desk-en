---
title: "Supré: a fake payment window over the real one, and card data left through a video-call channel"
date: "2026-12-24"
category: "Data Leaks"
slug: "supre-card-skimming-six-weeks-checkout"
summary: "The Australian fashion retailer Supré said more than 32,000 customers may have had their card details stolen in a skimming attack on its site, as ABC reported on 24 December and The Hacker News on 26 December. The company said the malicious code was present on the checkout page from 10 November to 24 December, that it had removed it, and that it had notified everyone it believes may be affected. S"
cover: "/assets/covers/supre-card-skimming-six-weeks-checkout.webp"
---

The Australian fashion retailer Supré said more than 32,000 customers may have had their card details stolen in a skimming attack on its site, as ABC reported on 24 December and The Hacker News on 26 December. The company said the malicious code was present on the checkout page from 10 November to 24 December, that it had removed it, and that it had notified everyone it believes may be affected. SBS reported the stated figure as 32,462 customers, and that the company said an external website analytics service was the cause and was disabled when the issue was detected.

The method the researchers described is more serious than the number: the code does not steal the real card fields, it hides them and puts look-alike fake fields on top. A shopper enters the card number into a window that looks like the payment window, the data goes to the attackers, then the fake window closes and the real one appears, so the purchase completes normally and no error shows. Jamieson O'Reilly, head of the security firm Dvuln, which verified the attack for ABC, said the code was built specifically to steal card details from people shopping on Supré's site, and that it hides smoothly without raising alarm.

Examining the code on the attackers' server, the firm found it collected the full card number, expiry date and security code along with name, email, phone and postal address, and that the attack targeted 30 per cent of the site's traffic. Nothing indicated that shoppers paying by digital wallet such as Apple Pay, Google Pay or PayPal were affected, because those payments do not pass through the fields that were stolen.

The technical layer that made the attack hard to detect is how the data left. Researchers attributed it to an actor tracked as KghRtc, also known as QuickFetch, and said it uses WebRTC, the same technology that carries voice and video in video calls, to open an encrypted channel over HTTPS, pull the stealing script across it, and send card data back encrypted the same way. That means the data never passed through the site's ordinary logs, and anyone searching the logs for the theft would find nothing, because the theft happened in the browser, not the server.

The wider technical precondition is that the attack did not breach Supré's site in the usual sense but entered through third-party code. Researchers said these campaigns do not compromise the sites themselves but hit open-source content delivery networks, accessibility widgets, ad and analytics scripts and rogue Google Tag Manager containers, and that the actor altered scripts hosted at several providers including accessibility, analytics and booking tools. That means a store can be hardened and clean in its own code and still be exposed by a single line a supplier adds.

Who is actually exposed? The card holder who paid during that period, whose risk is directly financial because the number and the security code together mean the card can be used. Who thinks they are exposed but is not? Those who paid by digital wallet or bank transfer, since nothing indicated they were affected. The distinction matters because half the panic comes from confusing what was stolen with what was never in those fields at all.

The decision an official at an Arab online store should take comes down to four points. First, inventory every piece of third-party code on the checkout page, not the whole site, with one specific question: who can change this file without our knowledge? Second, block loading scripts from unknown domains and pin the fingerprints of the files you allow, because code that changes from outside is a door a firewall does not close. Third, monitor the page from outside as a browser sees it, not from inside the server, because this kind of theft does not appear in server logs. Fourth, a notification plan that tells the customer what to do now, watch the statement and request a new card, rather than settling for an apology.

For the customer there is one simple decision: if you paid at a store during a suspect period, watch your statement for at least two weeks, and request a new card if any charge you do not recognise appears, because a stolen card is usually used weeks later, not the same day.

What we do not know: whether the cards were actually used, exactly how many people had data stolen, whether the company will disclose details of the supplier through which the code entered, and whether the providers where the scripts were hosted will change their practices. What we know is that six weeks passed before detection, and that detection came from outside researchers, not from the store.

Cover description (style 2, no source text, logo only): a phone screen showing a lit checkout page in a car at night, light reflecting on the glass, no faces and no logos. Category: Data breaches. Tags: Supré, card skimming, e-commerce, WebRTC, third-party code, Australia.
