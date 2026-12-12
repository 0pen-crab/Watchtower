# Watchtower Night Report — 2026-12-12
**Cycle:** Night | **Generated:** 2026-12-12 03:11 UTC
**Sources checked:** 21/21 | **KEV additions (30 days):** 18

---

## 🔴 CRITICAL

### 🔄 .NET Framework 'NemesIIS' RCE
**Product:** Microsoft .NET Framework 3.5, 4.6.2, 4.7, 4.7.1, 4.7.2 | **CVE:** CVE-2026-142748 | **CVSS:** 9.8 | **Threat score:** 10/10 | **Popularity:** 9.0/10 (4/7 newsrooms, 5/5 trending lists)

**What's new since the 2026-12-11 digest:** Rapid7 reports detecting NemesIIS web shells on day zero.

This critical vulnerability (CWE-94) allows remote code execution. It is actively exploited in the wild and listed in CISA KEV as of 2026-12-09. Public PoCs are available and the attack is automatable.

**Why it matters:** Organizations running legacy .NET Framework versions are exposed to total system compromise via remote unauthenticated code execution.

**Signals:** CISA KEV since 2026-12-09 · EPSS 1.00 · SSVC exploitation: active · public PoC · trending: CVE Crowd, Intruder cvemon, Vulmon trends, ZoomEye, securityvulnerability.io trending · registries: CISA KEV 2026-12-09

**Mitigation:**
- Apply Microsoft security updates immediately
- Monitor for unauthorized web shell deployments
- Restrict network access to affected .NET applications

**Covered by:** Rapid7 blog — 2026-12-11 Exploit-Agnostic WebShell Detections: How Rapid7 Caught NemesIIS (CVE-2026-142748) on Day Zero

---

### 🔄 F5 BIG-IP APM RCE
**Product:** F5 BIG-IP APM | **CVE:** CVE-2026-145717 | **CVSS:** 9.8 | **Threat score:** 10/10 | **Popularity:** 7.6/10 (3/7 newsrooms, 3/5 trending lists)

**What's new since the 2026-12-11 digest:** BleepingComputer reports F5 warns the flaw is being exploited in attacks.

The vulnerability occurs in the data plane when a Virtual Desktop Infrastructure (VDI) profile is provisioned. It is actively exploited and listed in CISA KEV as of 2026-12-09. No public PoC is currently available.

**Why it matters:** Administrators using BIG-IP APM for VDI are at risk of full data plane compromise by unauthenticated remote attackers.

**Signals:** CISA KEV since 2026-12-09 · EPSS 0.12 · SSVC exploitation: active · trending: CVE Crowd, Vulmon trends, ZoomEye · registries: CISA KEV 2026-12-09

**Mitigation:**
- Update BIG-IP software to the latest patched version
- Disable VDI profiles if not strictly required
- Monitor TMM logs for unusual request patterns

**Covered by:** BleepingComputer — 2026-12-11 F5 warns of BIG-IP APM, AI security zero-days exploited in attacks

---

### 🔄 Microsoft IIS Remote Code Execution
**Product:** Microsoft IIS (Windows 10 Version 1607, 1809) | **CVE:** CVE-2026-105519 | **CVSS:** 8.1 | **Threat score:** 10/10 | **Popularity:** 7.6/10 (2/7 newsrooms, 4/5 trending lists)

**What's new since the 2026-12-11 digest:** The Hacker News and SecurityWeek report Microsoft released an emergency out-of-band fix for this actively exploited flaw.

This vulnerability is actively exploited and was added to CISA KEV on 2026-12-10. Public PoCs exist, though exploitation is not currently reported as fully automatable. An emergency patch has been issued.

**Why it matters:** Servers running older versions of Windows 10 IIS are vulnerable to remote unauthenticated code execution.

**Signals:** CISA KEV since 2026-12-10 · EPSS 0.09 · SSVC exploitation: active · public PoC · trending: CVE Crowd, Intruder cvemon, Vulmon trends, securityvulnerability.io trending · registries: CISA KEV 2026-12-10

**Mitigation:**
- Install the Microsoft out-of-band emergency patch
- Upgrade to a supported version of Windows Server/10
- Implement strict URL filtering at the WAF level

**Covered by:** The Hacker News — 2026-12-11 Microsoft Issues Emergency Patch for Another Actively Exploited IIS RCE Vulnerability | SecurityWeek — 2026-12-11 Microsoft Ships Out-of-Band Fix for Another Exploited IIS Flaw

---

### 🔄 Microsoft Exchange Server Spoofing
**Product:** Microsoft Exchange Server Subscription Edition RTM | **CVE:** CVE-2026-145693 | **CVSS:** 9.3 | **Threat score:** 10/10 | **Popularity:** 7.0/10 (3/7 newsrooms, 2/5 trending lists)

**What's new since the 2026-12-08 digest:** The Hacker News reports CISA warnings that hackers are exploiting this flaw to target email accounts.

This zero-day vulnerability is actively exploited and listed in CISA KEV as of 2026-12-07. It involves improper neutralization of input during web page generation. No public PoC is available.

**Why it matters:** Exchange administrators are exposed to targeted attacks where hackers can spoof identities to compromise email accounts.

**Signals:** CISA KEV since 2026-12-07 · EPSS 0.24 · SSVC exploitation: active · trending: CVE Crowd, securityvulnerability.io trending · registries: CISA KEV 2026-12-07

**Mitigation:**
- Apply the latest Microsoft Exchange security updates
- Enable multi-factor authentication (MFA) for all accounts
- Audit email logs for suspicious spoofing activity

**Covered by:** The Hacker News — 2026-12-08 CISA Warns of Critical Microsoft Exchange Flaw Hackers Are Exploiting to Target Email Accounts

---

### 📰 Vite RCE via Virtual Modules
**Product:** vitejs vite, vite-plus | **CVE:** CVE-2026-140097 | **CVSS:** 9.1 | **Threat score:** 10/10 | **Popularity:** 6.3/10 (1/7 newsrooms, 3/5 trending lists)

The vulnerability stems from improper escaping of request-derived module identifiers in virtual modules. This allows attackers to inject imports that add external files to the server's allow list. It is actively exploited in the wild, with reports of shellcode deployment via battery chemistry data.

**Why it matters:** Developers running exposed Vite dev servers are at risk of full system compromise by unauthenticated remote attackers.

**Signals:** CISA KEV since 2026-12-11 · EPSS 0.02 · SSVC exploitation: active · trending: CVE Crowd, Intruder cvemon, Vulmon trends · registries: CISA KEV 2026-12-11

**Mitigation:**
- Update Vite to 6.4.7+, 7.3.9+, 8.1.8+, or 8.2.6+
- Update vite-plus to 1.5.1+
- Restrict development server access to localhost or trusted IPs

**Covered by:** The Hacker News — 2026-12-11 Hackers Exploit Critical Vite Flaw to Deploy Havoc via Shellcode Hidden in Battery Chemistry Data

---

### 🔄 Azure API Management Elevation of Privilege
**Product:** Microsoft Azure API Management (APIM) | **CVE:** CVE-2026-139934 | **CVSS:** 9.8 | **Threat score:** 10/10 | **Popularity:** 6.3/10 (3/7 newsrooms, 1/5 trending lists)

**What's new since the 2026-12-06 digest:** Added to CISA KEV on 2026-12-04 and reported as exploited by BleepingComputer.

The vulnerability enables an attacker to bypass authorization checks and gain higher-level access. It is actively exploited in the wild and listed in CISA KEV. Microsoft has released updates to resolve the authorization logic.

**Why it matters:** Organizations using Azure APIM are vulnerable to unauthorized administrative access and data exposure.

**Signals:** CISA KEV since 2026-12-04 · EPSS 0.10 · SSVC exploitation: active · trending: CVE Crowd · registries: CISA KEV 2026-12-04

**Mitigation:**
- Apply the latest Microsoft Azure security updates
- Audit API Management access logs for unauthorized privilege changes

**Covered by:** BleepingComputer — 2026-12-07 CISA warns of Microsoft Azure vulnerability exploited in attacks | SecurityWeek — 2026-12-07 CISA Adds Exploited Azure API Management Vulnerability to KEV

---

### 🔄 Palo Alto Networks PAN-OS SAML Flaw
**Product:** Palo Alto Networks PAN-OS, Cloud NGFW | **CVE:** CVE-2026-0342 | **CVSS:** 8.3 | **Threat score:** 9/10 | **Popularity:** 7.0/10 (3/7 newsrooms, 2/5 trending lists)

**What's new since the 2026-12-11 digest:** SecurityWeek reports that Palo Alto firewalls are being actively targeted via this vulnerability.

The flaw can lead to a denial of service (DoS) causing the firewall to reboot into maintenance mode or allow unauthorized requests to internal services. It is listed in CISA KEV as of 2026-12-10. No public PoC is available.

**Why it matters:** Organizations using SAML for firewall authentication are vulnerable to service outages and internal network pivoting.

**Signals:** CISA KEV since 2026-12-10 · EPSS 0.02 · SSVC exploitation: active · trending: CVE Crowd, Vulmon trends · registries: CISA KEV 2026-12-10

**Mitigation:**
- Update PAN-OS to the latest patched version
- Review SAML configuration and trust settings
- Monitor for repeated firewall reboots or maintenance mode entries

**Covered by:** SecurityWeek — 2026-12-11 Palo Alto Firewalls Targeted via Newly Patched SAML Vulnerability

---

## 🟠 HIGH

### 🔄 Windows HTTP.sys 'IIS2Bleed'
**Product:** Windows HTTP.sys (Windows 10 Version 1809, 21H2) | **CVE:** CVE-2026-145705 | **CVSS:** 7.5 | **Threat score:** 8/10 | **Popularity:** 7.0/10 (2/7 newsrooms, 3/5 trending lists)

**What's new since the 2026-12-11 digest:** The Hacker News reports that hackers have begun probing for this flaw.

This vulnerability enables remote information disclosure. While not yet in CISA KEV, public PoCs exist and the attack is automatable. It is currently being probed by threat actors.

**Why it matters:** Windows servers using HTTP.sys may leak sensitive memory contents to unauthenticated remote attackers.

**Signals:** EPSS 0.13 · SSVC exploitation: none · public PoC · trending: CVE Crowd, Intruder cvemon, Vulmon trends

**Mitigation:**
- Apply the latest Windows cumulative updates
- Use a WAF to detect and block abnormal HTTP request patterns
- Disable unnecessary HTTP services on exposed hosts

**Covered by:** The Hacker News — 2026-12-11 Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers

---

## 🟡 MEDIUM

### 📰 Apache HTTP Server mod_ssl UAF
**Product:** Apache HTTP Server | **CVE:** CVE-2026-130807 | **CVSS:** 9.8 | **Threat score:** 6/10 | **Popularity:** 6.3/10 (1/7 newsrooms, 3/5 trending lists)

The flaw occurs during connection shutdown on HTTP/2 connections when a TLS protocol error is sent while requests are in progress. It affects versions 2.4.17 through 2.4.71. A patch has been released to address the memory corruption.

**Why it matters:** Administrators of Apache servers using mod_ssl and HTTP/2 are exposed to denial-of-service or arbitrary code execution.

**Signals:** EPSS 0.01 · SSVC exploitation: none · trending: CVE Crowd, Vulmon trends, securityvulnerability.io trending

**Mitigation:**
- Update Apache HTTP Server to version 2.4.72 or later
- Disable HTTP/2 if not required

**Covered by:** The Hacker News — 2026-12-10 Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups

---

## 📋 Noted

- **CVE-2021-34473** (Microsoft Exchange Server): Remote code execution vulnerability currently exploited in the wild.
- **CVE-2021-26855** (Microsoft Exchange Server): Remote code execution vulnerability currently exploited in the wild.
- **CVE-2020-0688** (Microsoft Exchange Server): Memory corruption vulnerability allowing remote code execution.
- **CVE-2026-56164** (Microsoft SharePoint Server): Missing authentication allows unauthorized users to elevate privileges over a network.
- **CVE-2026-61500** (rejetto hfs): Predictable signing keys allow session forgery and remote code execution.
- **CVE-2026-80326** (Ping Identity PingIDM): Improper preservation of permissions allows lower privileged users to bypass access controls.
- **CVE-2026-23871** (WhatsApp for Android): Incomplete validation of ad-reply URLs can reveal a target's IP address.
- **CVE-2026-125160** (TYPO3 CMS): Information disclosure in the form framework reveals server storage paths.
- **CVE-2026-87886** (Acronis Backup): Insecure file permissions allow local privilege escalation.
- **CVE-2026-58868** (Google Android): Heap buffer overflow in FrameDecoder allows remote code execution without user interaction.
- **CVE-2026-142393** (Ivanti Virtual Traffic Manager): OS command injection allows authenticated admins to achieve remote code execution.
- **CVE-2026-93646** (Zimbra Collaboration Suite): Authorization bypass in OnlyOffice integration allows remote code execution.
- **CVE-2026-133164** (WatchGuard Fireware OS): Pre-authentication heap overflow in iked allows remote code execution.
- **CVE-2026-142511** (WatchGuard System Manager): Missing authentication in the agent interface allows remote configuration modification.
- **CVE-2026-124275** (Kubernetes): Data race in JSONPath evaluator allows authenticated users to execute arbitrary code.
- **CVE-2026-93887** (WatchGuard Fireware OS): Pre-authentication heap overflow in IKEv2 EAP-MSCHAPv2 allows remote code execution.
- **CVE-2026-111182** (orjson): Non-cryptographic hash collisions allow JSON key substitution.
- **CVE-2026-129183** (WatchGuard Fireware OS): Stack buffer overflow in Management Server connection allows remote code execution.
- **CVE-2026-59024** (Google Android): Out-of-bounds write in impeg2d allows remote code execution without user interaction.
- **CVE-2026-58897** (Google Android): Logic error allows remote escalation of privilege without user interaction.
- **CVE-2026-59039** (Google Android): Race condition in IP Multimedia Subsystem allows remote code execution without user interaction.
- **CVE-2026-111186** (orjson): Heap buffer overflow when serializing mixed arrays can lead to crashes or data disclosure.
- **CVE-2026-120506** (orjson): Out-of-bounds write in the compact serializer allows remote code execution.
- **CVE-2026-111189** (orjson): Use-after-free read when decoding released memoryviews can disclose data.
- **CVE-2026-143204** (Linux Kernel): Buggy transitions between ehash and lhash2 in TCP can lead to privilege escalation.
- **CVE-2026-143466** (Linux Kernel): Vulnerabilities in IPV6_ADDRFORM can lead to privilege escalation.
- **CVE-2026-129093** (WatchGuard System Manager): Authentication bypass allows unauthenticated users to perform privileged actions.
- **CVE-2026-93629** (Zimbra Collaboration Suite): Authentication bypass allows unauthenticated senders to forge calendar invitations.
- **CVE-2026-93627** (Zimbra Collaboration Suite): Authentication bypass allows unauthenticated senders to modify or cancel meetings.
- **CVE-2026-93628** (Zimbra Collaboration Suite): Authentication bypass allows unauthenticated senders to forge attendee responses.

## Index

Every CVE of today's findings; later digests check it so they do not repeat themselves.

| CVE | Finding | Score | First seen |
|---|---|---|---|
| CVE-2026-142748 | .NET Framework 'NemesIIS' RCE | 10 | 2026-12-09 |
| CVE-2026-145717 | F5 BIG-IP APM RCE | 10 | 2026-12-11 |
| CVE-2026-105519 | Microsoft IIS Remote Code Execution | 10 | 2026-12-11 |
| CVE-2026-145693 | Microsoft Exchange Server Spoofing | 10 | 2026-12-08 |
| CVE-2026-140097 | Vite RCE via Virtual Modules | 10 | 2026-12-12 |
| CVE-2026-139934 | Azure API Management Elevation of Privilege | 10 | 2026-12-06 |
| CVE-2026-0342 | Palo Alto Networks PAN-OS SAML Flaw | 9 | 2026-12-11 |
| CVE-2026-145705 | Windows HTTP.sys 'IIS2Bleed' | 8 | 2026-12-10 |
| CVE-2026-130807 | Apache HTTP Server mod_ssl UAF | 6 | 2026-12-12 |

## Source Coverage

| Source | Type | Status | Items |
|---|---|---|---|
| The Hacker News | news | ✅ | 109 |
| BleepingComputer | news | ✅ | 130 |
| SecurityWeek | news | ✅ | 91 |
| Krebs on Security | news | ✅ | 3 |
| Rapid7 blog | news | ✅ | 13 |
| Schneier on Security | news | ✅ | 14 |
| Cloudflare security blog | news | ✅ | 5 |
| CVE Crowd | buzz | ✅ | 40 |
| CVE Crowd | buzz | ✅ | 40 |
| Vulmon trends | buzz | ✅ | 26 |
| Intruder cvemon | buzz | ✅ | 7 |
| securityvulnerability.io trending | buzz | ✅ | 18 |
| ZoomEye | buzz | ✅ | 5 |
| FediSecFeeds | signal | ✅ | 25 |
| 0xMarcio trending public PoCs | signal | ✅ | 51 |
| CISA KEV | feed | ✅ | 18 |
| oss-security mailing list | feed | ✅ | 122 |
| CERT/CC vulnerability notes | feed | ✅ | 1 |
| OpenCVE latest | feed | ✅ | 21 |
| Full Disclosure mailing list | feed | ✅ | 15 |
| GitHub Security Lab advisories | feed | ✅ | 0 |
