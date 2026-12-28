---
title: "Four trojanized 2FA apps in the Microsoft Store hid backdoors and infected about 220 victims"
date: "2026-12-06"
category: "Vulnerabilities"
slug: "four-trojanized-2fa-apps-in-microsoft"
summary: "Unit 42 researchers at Palo Alto Networks found that four trojanized apps published in the Microsoft Store between September and November 2026 hid backdoors, according to SecurityOnline. Researchers tracked 220 live victims before Microsoft removed all four apps."
cover: "/assets/covers/four-trojanized-2fa-apps-in-microsoft.webp"
tags: ["Tech News", "Vulnerabilities"]
---
### The apps and the two waves

The apps are 2FA Code Engine, Velora Auth, Vespera Auth and Ascalora. The first three posed as local two-factor authentication tools, while Ascalora posed as an image tool. The campaign ran in two waves: from September 22 to October 15 a Win32 package named 2FA Code Engine used a signed third-party installer, and after it was pulled the crew moved to three Electron apps.

### How they worked

The wave-two apps worked as promised, showing real authentication codes or image tools as cover, while hiding malicious code inside a 182 MB Electron shell to slow down scanning. Victims arrived through ads or links when searching for "authenticator" and landed on genuine Store pages.

According to the table the site published, capabilities included sandbox escape through the runFullTrust capability, antivirus checks, a Defender exclusion for the C: drive, a Telegram command-and-control lookup and reserve implants.

My take: a Microsoft signature on a file does not guarantee the app is clean. If you installed any of these four, treat the device as compromised, change passwords from a clean device, and do not rely on an authenticator app from a publisher you do not know.
