---
title: "One small key is enough: how a difference in letter case became a door into every AI agent in the company"
date: "2026-12-19"
category: "Tech News"
slug: "one-small-key-is-enough-how-difference"
summary: "On 18 December, BerriAI, the company behind LiteLLM, published a critical advisory scored 9.9 for one of the most serious flaws in an entirely new layer: the gateway through which every AI request in a company passes."
cover: "/assets/covers/one-small-key-is-enough-how-difference.webp"
tags: ["Tech News"]
---
On 18 December, BerriAI, the company behind LiteLLM, published a critical advisory scored 9.9 for one of the most serious flaws in an entirely new layer: the gateway through which every AI request in a company passes. The flaw is tracked as GHSA-6g5v-v6mm-qqfv, has no CVE assigned yet, and is classified as an interpretation conflict, according to the advisory itself and an analysis published the same day by the Vero security team.

The explanation deserves to be read as a lesson in software engineering rather than as news. The gateway reads the request body twice: once at authentication, to apply the key's restrictions and run the body checks, and again inside the handler that executes the request. The two reads did not agree on how to treat the content-type header. When that header is written in mixed case, the authentication step reads the body as empty, and the handler reads it as ordinary JSON. The result is that the check blocking dangerous fields ran against an empty body, and the handler then used fields the check never saw.

The fields that were meant to be blocked are the heart of the problem. The block covered two: the address the request is sent to, and the user configuration loaded at execution time. Whoever can pass an address redirects the gateway's authenticated call, with the provider's key attached, to their own server. Whoever can pass user configuration can ask the gateway to read an environment variable and send it as an authentication token. The researchers chose to read the gateway's master key, then the cloud storage key, then the database connection string with its password.

What makes this dangerous is not the flaw but the gateway's position. It sits between a company's employees and the model providers, holds everyone's keys, and enforces budgets and permissions from one place. According to Vero's analysis, the tool has more than 65,000 stars on GitHub and about 110 million downloads a month. The product that manages access to AI in the company has itself become the asset that must be protected, a shift most organisations have not absorbed yet.

The key the chain started from was not an administrative one. According to the advisory, any valid virtual key works, including one limited to a single model. That point should be stated plainly: a company hands these keys to every developer, every application and every deployment pipeline, so it holds dozens or hundreds, and the attacker needs one. The researchers said GitGuardian counted more than 1.2 million leaked AI-service credentials in a single year, up 81 percent.

What the attacker does after obtaining the master key is the part about agents rather than the gateway. According to the analysis, an administrator-level attacker can install a "guardrail" that rewrites tool calls in transit, ask a coding agent to run a command, and have it run on the developer's machine. The chain does not end at a stolen key but at the ability to turn the agent itself into an executor, and the agent is the thing we granted authority to act on a machine.

A fix exists, and its numbers are published: affected versions are below 1.108.33, from 1.109.0 to before 1.112.9, from 1.113.0 to before 1.113.7, and version 1.114.0. Patched versions are 1.108.33, 1.112.9, 1.113.7, 1.114.1 and later. The company said it kept the fix in a private registry during a two-week embargo, and that anyone running enterprise images from that registry was already protected before public disclosure.

The workaround deserves attention because it is unusually clear: a reverse proxy or application firewall in front of the gateway should reject any request whose content type is not written entirely in lowercase. A one-line rule protects until the update lands. This is the kind of measure worth remembering rather than reading once, because the whole problem was a difference in letter case.

One detail in the advisory deserves a warning: setting `general_settings.parse_request_body_like_route` to false restores the old way of reading the body at authentication, which reintroduces the flaw. An organisation could fix the problem with an update and then bring it back with an old setting left in a configuration file. The rule is that settings which restore old behaviour are deferred vulnerabilities.

The decision a security manager at an organisation running an AI gateway needs comes down to five steps. First, update to a patched release and verify the number rather than the date of the last release. Second, if updating today is impossible, the rejection rule at the reverse proxy. Third, rotate the master key, the provider keys and any secret in the gateway's environment, because the flaw itself says those values were readable. Fourth, review who holds a virtual key and reduce the number, because every extra key is an extra probability. Fifth, hunt for tampering with tool calls, a trace that usually does not appear in the gateway's own logs.

The group that thinks it is outside the count is the organisation that runs no central gateway and hands provider keys directly to teams. Its risk is different, not smaller: nothing in the middle enforces policy or detects anomalies, and every team holds a complete key. A central gateway holding all the keys is not necessarily weaker, but it concentrates the risk in one point that must be guarded as one point.

What remains unknown should be said: whether the flaw was exploited in the wild, how many organisations were affected, and whether a CVE will be assigned later. The advisory does not say, and the analysis does not say. What is established is that a difference in the case of a single header turned a model-limited key into an administrator on the gateway, that the road from there to a developer's machine is short, that a fix exists and is published, and that many organisations do not yet know they run this gateway at all.

Read more: An "internal" API with no password: how the internal tag became a substitute for a security control · A SAML flaw inside a Palo Alto firewall: when the device guarding the network becomes the way into it · Barracuda closes a flaw in its mail gateway: the patch stops entry, not the intruder
