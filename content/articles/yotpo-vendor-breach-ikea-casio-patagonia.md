---
title: "One vendor, a thousand stores: the Yotpo breach reaches IKEA, Casio and Patagonia customers"
date: "2026-12-30T11:32:01+03:00"
category: "أمن الشركات"
slug: "yotpo-vendor-breach-ikea-casio-patagonia"
summary: "On 10 December the software company Yotpo told its customers there had been a security incident, and two days later they received a detailed report saying an unauthorised party had accessed data from \"some of our customers' stores\". After that the stores themselves began writing"
cover: "/assets/covers/yotpo-vendor-breach-ikea-casio-patagonia.webp"
tags: ["Yotpo", "supply chain", "IKEA", "Casio", "customer data", "e-commerce", "breach notification"]
---

On 10 December the software company Yotpo told its customers there had been a security incident, and two days later they received a detailed report saying an unauthorised party had accessed data from "some of our customers' stores". After that the stores themselves began writing to shoppers one by one. Casio said on 22 December that up to 1.35 million customer records in Japan, the United States and the United Kingdom may have been exposed. Ingka Group, which owns IKEA, published a statement on 18 December. In Germany customers of Flaconi, Barbour, Patagonia, Caseking, Asgoodasnew and Liverpool FC received similar notices. According to heise, around 935,000 IKEA customers in Belgium and 723,000 in Switzerland may be affected.

Yotpo is not a retailer. It is a software company founded in Israel in 2011 and now headquartered in New York, selling email lists, loyalty programmes and product reviews to merchants, and says more than 35,000 brands in 100 countries use it, with API integrations into systems such as Shopify and Salesforce. That means it holds customer data for thousands of stores in one place. The size of the incident follows from that.

The technical precondition was not a complex flaw but a design decision. When the customer data of different stores lives in the same infrastructure, separation between tenants becomes a policy in code rather than a wall. Once an attacker reaches the data layer, they do not get one store but whatever their queries allow. Critics in Germany noted that access to data from multiple stores does not point to effective data separation, and that a brand like Barbour said in its notice that it no longer uses the vendor, meaning the affected data goes back to past sales, so old data stayed where it was.

What kind of data? Names, shipping addresses, email addresses, phone numbers and information about orders and products. The company and the stores say payment information and passwords were not affected. That is probably true, and it does not end the problem. A name with a home address, an email and a purchase history is enough to build a completely convincing phishing message, because it knows what you bought and when, knows your first name and knows the store you trust.

The question that matters for Arab readers is that many of these stores ship to the Gulf, Egypt and Jordan, and customers who bought from IKEA or a European fashion retailer may be on those lists without a clear notice, because the notice follows the store's policy, not the vendor's.

The company said the unauthorised access has been contained and that it is requiring multi-factor authentication for all customer accounts. That is a correct step taken late. The problem is that enforcing it today does not change what was copied in the first week of the month.

The party that believes it is out of scope is the small merchant on a ready-made platform who says the data sits with a global provider. In fact it is a partner in the liability: it collected the data, its customer will ask it first, and it will face the regulator in its own country. The vendor apologises and the merchant pays the regulatory price.

The decision for merchants has three items. First, ask every vendor that holds your customer data about its tenant separation model, its retention period, and what remains after the contract ends. Second, collect less. An old order history is not an asset, it is a liability. Third, prepare a notification path in the languages you sell in, because a delayed notice looks worse to regulators than the incident itself.

For the user, what helps now: be wary of messages that name an old order, do not click a link in a message claiming to be from a store that knows your purchase details, and open the site yourself. Anyone who bought from one of these stores should change the password and watch the bank account, which is a small cost for the time it saves.

The wider lesson is that the digital supply chain is shorter than we think: a small store in Riyadh may depend on a platform in New York, which depends on an analytics vendor in Tel Aviv, which depends on a cloud service in Dublin. When one link falls, the name the customer knows falls with it.
