---
title: "A properly signed Python library carried malware: the signature proved the release was real, not that it was safe"
date: "2026-12-12"
category: "Vulnerabilities"
slug: "a-properly-signed-python-library"
summary: "On 9 December a new version of pyxcp, a Python library automotive engineers use to calibrate vehicle control units, was uploaded to PyPI. Version 0.31.1 carried a valid attestation from the repository, meaning it came through the project's own trusted publishing path, and nothing in it looked suspicious."
cover: "/assets/covers/a-properly-signed-python-library.webp"
tags: ["Tech News", "Vulnerabilities"]
---
On 9 December a new version of pyxcp, a Python library automotive engineers use to calibrate vehicle control units, was uploaded to PyPI. Version 0.31.1 carried a valid attestation from the repository, meaning it came through the project's own trusted publishing path, and nothing in it looked suspicious. Five minutes after it was uploaded, Endor Labs identified it as malicious, according to the company's analysis and a report by Corgea.

According to the analysis, an attacker took over a maintainer account and used the approved publishing workflow to release a package the registry treated as legitimate. The malicious release affected some Linux environments. Identify the systems that used it before deciding which credentials to rotate.

According to the reported analysis, build environments were key targets because they hold credentials that can reach code repositories and cloud infrastructure.

The project used trusted publishing through GitHub, which reduces the need for long-lived credentials. According to the analysis, the approval controls on the release workflow were insufficient.

Researchers also identified credentials exposed in build logs. Teams should review who can read those logs and rotate any credentials that may have been exposed.

The security paradox here is the heart of the matter. A digital signature, a provenance certificate and hash verification all answer one question: did this package come from the project's official path? They do not answer the other question: does whoever holds that path mean well? When a maintainer account is compromised, or the publishing path is configured loosely, the answer to the first question becomes yes while the package is malicious. That is not a flaw in signing; it is the boundary of what signing can tell you.

That redefines who is actually exposed. Not the ordinary user who installs the library on a laptop to learn, but the engineer or team running it inside a build pipeline, and the machine holding cloud keys, package registry access and publishing credentials. The risk does not stop at that machine: stolen data opens doors into repositories and cloud platforms, and can reach the source code of a whole product.

The decision a technical team should take from this is concrete. First, pin versions and hashes, and review any update to a library running inside the build pipeline before approving it rather than accepting it automatically. Second, close the publishing path itself: a protected environment, human approval, and a condition that prevents publishing on any passing push. Third, rotate every key that sat on a machine which imported the malicious version, and assume it was exposed. Fourth, treat build logs as sensitive data, because what is printed there may be a key.

The timeline deserves a pause. According to Endor Labs, preparation took a week, while the distance between the first commit carrying the malicious code and the moment of detection was 56 minutes. What stopped the damage was therefore not a preventive control in the project but a third party watching the repository at that moment. Had that party not been watching, the malicious version would have stayed available for days and been imported by everyone who updated in that window. Fast detection has become the most important control in software supply chains, and at the same time the one most small teams do not have.

The deeper lesson is that software supply chain security is no longer a question of whether a library is trustworthy, but of who holds its publishing key today. Small and mid-sized projects run by one or two people are the weakest link, because a single maintainer account there is worth all the controls of the organisation that uses it.
