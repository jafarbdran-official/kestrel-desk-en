---
title: "Nvidia says most of what the Gentlemen leaked is technical information from a third-party supplier's environment, as a second group claims 650 gigabytes"
date: "2026-12-10"
category: "Tech News"
slug: "nvidia-gentlemen-leak-inc-ransom"
summary: "Nvidia said most of the information published in recent weeks by an extortion group known as The Gentlemen is technical information \"originating from a third-party supplier's environment\", and that it has no indication the attackers possess customer or employee data."
cover: "/assets/covers/nvidia-gentlemen-leak-inc-ransom.webp"
tags: ["Tech News"]
---
Nvidia said most of the information published in recent weeks by an extortion group known as The Gentlemen is technical information "originating from a third-party supplier's environment", and that it has no indication the attackers possess customer or employee data. Reuters and The Register quoted a company spokesperson saying "the majority of the Nvidia information presented by the threat actor is technical information originating from a third-party supplier's environment", while declining to identify that supplier.

According to a timeline recorded by the cybercrime research platform eCrime and reported by Reuters, the group said in a post on 18 November that it had stolen 321,050 files, about 1.17 terabytes of Nvidia data, and it published the data on 28 November. Nvidia had said on 19 November that it was investigating the breach claims after the group added its name to a leak site with a countdown ending on 28 November, according to BleepingComputer.

### What the group says

The Gentlemen said the files contain confidential engineering documents and other intellectual property, along with tens of thousands of emails. It publicly criticised Nvidia for not mentioning the incident in its third-quarter fiscal 2027 results, held on 17 November. In a post on X it said it had "closely monitored the figures in your annual report and listened carefully" to the earnings call, and that "not a single word was mentioned about our incident".

eCrime and Ransomware.live say The Gentlemen, a ransomware-as-a-service operation, has targeted more than 1,200 organisations since it emerged in September 2025.

### A second group two weeks later

Two weeks after The Gentlemen's claim, another ransomware operation, Inc Ransomware, claimed it stole about 650 gigabytes of confidential information from the AI chipmaker. Nvidia has not confirmed a breach, nor that it is investigating Inc's claims, according to The Register.

The story is now more complicated than a single incident: two different groups claiming the same company within weeks, and a company saying most of what was published came from a supplier it will not name. That leaves three open questions: what, if anything, was taken from Nvidia's own environment, who the supplier is, and whether the supplier knows that its data is what was published.

These are general recommendations from me: organisations working with engineering or manufacturing partners should assume their technical files sit on a partner's systems, should ask what that partner can read, should require immediate notification of any incident, and should review their agreements so they include a duty to report, not just confidentiality. If the supplier does not know that its data is what was published, the problem is larger, because it means the notification never reached it.

### What a "supplier environment" means in practice

In the chip industry, engineering documents, specifications and design files pass between a company and its foundries, assembly partners and testing partners. If those files sit on a partner's systems, the breach becomes a supply chain breach rather than a single company's, and the question about harm widens: were only Nvidia's specifications published, or also files belonging to customers who buy chips and put them in their own products? Nothing in the sources answers that, and the company has not named the party.

Verification in these cases does not rest on the volume published but on matching samples against real records, work that takes weeks and happens away from the press. The absence of a detailed official denial in the first week therefore does not mean the claim is accepted.

### My view

This is my personal opinion. The most important thing here is not the claim but the wording of the denial. Saying the information is "from a third-party supplier's environment" moves the problem to another party without naming it, which is understandable legally but unhelpful to anyone who needs to know whether their partner was the source. The supplier, if it knows, is the first party that should act, because it may also be the source of other companies' data.

The second question concerns disclosure to investors. The group said the incident was not mentioned on the earnings call, which is not proof of any failing, since the disclosure standard turns on materiality rather than the existence of a breach, but it is a fair question for a company of this size. I have nothing that shows material data was stolen, or that the company concealed anything; what I know is that neither claim has been resolved. A group that says it has targeted more than 1,200 organisations since it emerged about a year ago is likely to use the same claim as leverage with every target, which is another reason not to take the numbers at face value. The practical conclusion I draw is that companies that depend on engineering suppliers should treat their data as if it sits with someone else, and should decide in advance who notifies whom, within what period, and at what level of detail.
