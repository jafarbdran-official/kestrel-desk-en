---
title: "Turnitin breach hits more than 16,000 users at Hong Kong universities as the privacy watchdog opens checks, and a separate breach affects 107,000 CUHK library card applicants"
date: "2026-12-09"
category: "Tech News"
slug: "hku-trniten-16k-users-breach"
summary: "Hong Kong's Office of the Privacy Commissioner for Personal Data said a breach at the plagiarism-detection platform Turnitin affected more than 16,000 users at at least five tertiary institutions in the city, and that it has begun compliance checks on the affected institutions."
cover: "/assets/covers/hku-trniten-16k-users-breach.webp"
tags: ["Tech News"]
---
Hong Kong's Office of the Privacy Commissioner for Personal Data said a breach at the plagiarism-detection platform Turnitin affected more than 16,000 users at at least five tertiary institutions in the city, and that it has begun compliance checks on the affected institutions. The disclosure came a week after the US-headquartered company, which serves about 71 million students at more than 16,000 institutions in over 180 countries, revealed that attackers had reached customer-facing systems supporting its products.

According to the South China Morning Post, Dimsum Daily and am730, the commissioner's office has received breach notifications since Monday 30 November from the Technological and Higher Education Institute (THEi), the Hong Kong University of Science and Technology, City University of Hong Kong, Hong Kong Baptist University and the Education University of Hong Kong, while the College of Professional and Continuing Education at PolyU confirmed it received a breach notice from Turnitin on the same date.

### The figures known so far

City University said 12,602 people were affected, including 11,640 Turnitin users and 962 active users of its sister research-integrity platform iThenticate. THEi said 3,267 people were affected. The counts for HKUST, Baptist University, the Education University and PolyU CPCE are still being assessed. That explains why headlines differ between "more than 15,000" and "more than 16,000": the known total is about 15,869, and the final figure will rise as assessments finish.

According to the commissioner's office and the universities, the affected data mainly covers names and email addresses, along with some account and submission metadata for iThenticate. City University and THEi said there is currently no indication that submitted assignments, academic papers or research manuscripts were accessed or leaked.

### What the institutions did

City University said it reset its Turnitin integration keys inside the Canvas learning management system as a precaution. THEi and Baptist University warned staff and students about phishing messages impersonating Turnitin or carrying suspicious links about essay submissions, similarity scores or AI reports. The commissioner's office said it reminded the institutions to notify affected data subjects as soon as possible.

Turnitin said in its disclosure that attackers gained unauthorised access to customer-facing systems between 1 October and 23 November, and that the impact was limited to "a subset of users", without giving a number of people or institutions.

### Why Turnitin's scale matters

The company is not a small tool: it says it serves about 71 million students at more than 16,000 educational institutions in over 180 countries, and it runs inside learning management systems such as Canvas and Moodle through integration keys. That makes it a different attack surface from an ordinary website, because the key connecting it to a university's system may open more than one account's data. That is why the integration-key reset City University announced is the step worth noting most, a purely technical move that shows the university treated it as possible the attacker obtained more than names and email addresses.

### A separate breach at the Chinese University library

In the same announcement on 9 December, the commissioner's office revealed that about 107,000 applicants for library cards at the Chinese University of Hong Kong were affected after one of the university's library web servers was compromised. The university has not yet published details of which fields were involved, and the sources I reviewed gave no further detail.

These are general recommendations from me: anyone who received a notice from their university should assume their name and email are known to whoever holds the data, and should verify any message about a "similarity score" or an "AI report" before clicking a link, because those exact subjects are what scammers use on campuses, and do not open an attachment claiming to be a report on your assignment before checking the sender's address.

### My view

This is my personal opinion. The incident reveals a structural problem in the education sector more than negligence at any single university: many institutions use the same platform, so one tool becomes a collection point for the data of tens of thousands of students and staff, and no institution knows the size of its exposure until the company publishes its disclosure. More seriously, the unauthorised access ran from 1 October to 23 November, about eight weeks, before the company announced what had happened.

The point worth watching is that the reported harm looks limited, names, email addresses and metadata, which lowers the immediate risk. But names and email addresses in a university setting are enough for very convincing phishing, which is why the universities' advice to be wary of "similarity score" messages is the one practical warning worth repeating.
