---
title: "Seventeen hours from a build tool flaw to customer databases: what happened inside ScyllaDB Cloud"
date: "2026-12-24"
category: "Tech News"
slug: "seventeen-hours-from-build-tool-flaw-to"
summary: "Between 16 and 19 December 2026 an attacker entered the development, CI/CD and production environments of the ScyllaDB Cloud platform, reached the stored database passwords for customer clusters and read data from several of them. The published tally: eleven customers affected, exfiltration observed on a small set of clusters, and no evidence that customer data was tampered with."
cover: "/assets/covers/seventeen-hours-from-build-tool-flaw-to.webp"
tags: ["Tech News"]
---
The way in was not a flaw in the database itself but in an internal monitoring service. According to NebuSec, the firm that investigated, the attacker exploited a server-side request forgery (SSRF) bug in an internet-accessible endpoint of a build-monitoring service, used it to obtain a Jenkins administrator token, and from that token extracted every credential stored in Jenkins.

Before that, the attacker tried the easier route: sign-in attempts against third-party services the company uses, including its CRM, its customer support platform and its SSO provider. Those failed, which pushed the intrusion toward the internal service, the kind of component that is usually less guarded because it is assumed to be inside.

From the Jenkins token the attacker moved laterally, cloned private GitHub repositories, and reached the production control plane within 17 hours of the start. There were the stored database passwords for customer clusters, the key that opens the data itself.

Because ScyllaDB clusters accept connections only from approved network addresses, reading them was not immediate. The attacker added firewall rules admitting only its own servers to each targeted cluster separately. The security control worked exactly as designed; the attacker was standing inside the design.

The incident was discovered on 18 December, when the company noticed the new firewall rules in a customer's cloud account. It disabled the production key the attacker had used, blocked its addresses, and removed the access, the network rules and the credentials taken from Jenkins.

On 19 December the attacker came back, using credentials that had been removed from Jenkins but never revoked elsewhere. That detail is the most important lesson in the case: removing a credential from the system it was stolen from is not revoking it. ScyllaDB ran a second round of containment, rotating control plane secrets, service secrets, SSH passwords, platform user credentials, database credentials, CRM and support-platform credentials, and the virtual machines running database nodes.

On 20 December it redeployed a fixed version of the build-monitor host, no longer exposed to the internet, and said only Scylla Cloud was affected and no release files were tampered with. On 21 December NebuSec confirmed that the backdoor IAM user the attacker created had been neutralised, with its only access key inactive and deny-all policies attached.

What the attacker reached goes well beyond customer data: credentials, private source code, customer passwords and secrets, production keys, Terraform state files, customer business data and CI pipeline tokens. That kind of haul means the incident does not end with rotating one password; it ends with reviewing everything that token could touch.

The second lesson is that internal is not a security property. The monitoring service was never meant for the public, but one of its endpoints was reachable, and that was enough. Most of the large intrusions of recent years did not begin at the front door everyone guards; they began at a small tool installed to watch something else.

The third lesson concerns customers. The company's advice was specific: rotate credentials for every database, review how those credentials were used since 16 December, remove unknown IP addresses from allowlists, and delete any permission, role or user the customer did not create.

The case leaves a better question than whether a provider was breached: what could the breach reach? A cloud database provider holds no civil records and no card numbers, but it holds what opens its customers' data, which is passwords, keys and state files. That is the real price of any platform run on someone else's behalf.

Read more: Morocco separates two laws: securing systems is one thing, the legitimacy of collecting data is another · Omaha and Douglas County: one network for two governments, and a ransom demanded after nine days of silence · Egypt switches on its data protection law: your right answered in 6 working days, at a price that can reach 20,000 pounds
