# Watchtower Night Report — 2026-12-11
**Cycle:** Night | **Generated:** 2026-12-11 03:13 UTC
**Sources checked:** 21/21 | **KEV additions (30 days):** 17

---

## 🔴 CRITICAL

### 🔄 .NET Framework 'NemesIIS' RCE
**Product:** Microsoft .NET Framework 3.5, 4.6.2, 4.7, 4.7.1, 4.7.2 | **CVE:** CVE-2026-142748 | **CVSS:** 9.8 | **Threat score:** 10/10 | **Popularity:** 9.0/10 (4/7 newsrooms, 5/5 trending lists)

**What's new since the 2026-12-10 digest:** SSVC exploitation updated to active and reports from The Hacker News, BleepingComputer, and SecurityWeek indicate mass exploitation. _(facts: SSVC exploitation none -> active)_

This critical vulnerability (CWE-94) allows remote code execution via code injection. It is now confirmed to be under mass exploitation, impacting over 2,200 hosts according to reports. A patch is available from Microsoft.

**Why it matters:** Organizations running legacy or specific .NET Framework versions are exposed to full system compromise by unauthenticated remote attackers.

**Signals:** CISA KEV since 2026-12-09 · EPSS 0.99 · SSVC exploitation: active · public PoC · trending: CVE Crowd, Intruder cvemon, Vulmon trends, ZoomEye, securityvulnerability.io trending · registries: CISA KEV 2026-12-09

**Mitigation:**
- Apply Microsoft security updates immediately
- Restrict network access to affected .NET applications
- Monitor for unusual child processes spawning from IIS

**Covered by:** The Hacker News — 2026-12-10 Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts | BleepingComputer — 2026-12-10 Critical NemesIIS Microsoft flaw now widely exploited in attacks | SecurityWeek — 2026-12-10 Exploitation of NemesIIS .NET Framework Flaw Surges

---

### 📰 F5 BIG-IP APM RCE
**Product:** F5 BIG-IP APM | **CVE:** CVE-2026-145717 | **CVSS:** 9.8 | **Threat score:** 10/10 | **Popularity:** 7.0/10 (2/7 newsrooms, 3/5 trending lists)

The flaw exists in the data plane of BIG-IP APM when a Virtual Desktop Infrastructure profile is active. It is currently being actively exploited in the wild. F5 has released patches to address the vulnerability.

**Why it matters:** Administrators of F5 BIG-IP using VDI are exposed to unauthenticated remote code execution on the data plane.

**Signals:** CISA KEV since 2026-12-09 · EPSS 0.04 · SSVC exploitation: active · trending: CVE Crowd, Vulmon trends, ZoomEye · registries: CISA KEV 2026-12-09

**Mitigation:**
- Update BIG-IP APM to the latest patched version
- Disable VDI profiles if not strictly required
- Audit TMM logs for unauthorized requests

**Covered by:** The Hacker News — 2026-12-10 F5 Warns of Two Actively Exploited Flaws, Including Critical BIG-IP RCE Vulnerability | SecurityWeek — 2026-12-10 F5 Patches Exploited BIG-IP APM, AI Security Vulnerabilities

---

### 📰 Fortinet FortiManager/Analyzer RCE
**Product:** Fortinet FortiAnalyzer and FortiManager (including Cloud versions) | **CVE:** CVE-2026-147577 | **CVSS:** 9.6 | **Threat score:** 10/10 | **Popularity:** 7.0/10 (3/7 newsrooms, 2/5 trending lists)

The vulnerability affects multiple versions of FortiAnalyzer and FortiManager across on-premises and cloud deployments. It is under active exploitation as confirmed by Fortinet and CISA KEV. Patches have been released for affected versions.

**Why it matters:** Attackers can gain full control over network management infrastructure, potentially leading to wider network compromise.

**Signals:** CISA KEV since 2026-12-10 · EPSS 0.01 · SSVC exploitation: active · trending: CVE Crowd, Intruder cvemon · registries: CISA KEV 2026-12-10

**Mitigation:**
- Upgrade FortiAnalyzer and FortiManager to the latest patched versions
- Restrict management interface access to trusted IP addresses
- Review audit logs for unauthorized administrative logins

**Covered by:** The Hacker News — 2026-12-11 Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation | BleepingComputer — 2026-12-10 Fortinet warns of critical FortiManager flaw exploited in attacks | SecurityWeek — 2026-12-10 Fortinet Warns of Exploited FortiManager Vulnerability

---

### 📰 Cisco Secure Email Gateway Root RCE
**Product:** Cisco Secure Email Gateway (AsyncOS) | **CVE:** CVE-2026-131530 | **CVSS:** 6.5 | **Threat score:** 10/10 | **Popularity:** 7.0/10 (3/7 newsrooms, 2/5 trending lists)

The vulnerability is triggered by sending a crafted email containing malicious code in SMTP headers. It is currently being exploited as a zero-day. Cisco has issued warnings and updates to the Anti-Spam engine.

**Why it matters:** Any organization using Cisco Secure Email Gateway is potentially exposed to full root-level compromise via a simple email.

**Signals:** CISA KEV since 2026-12-09 · EPSS 0.02 · SSVC exploitation: active · trending: CVE Crowd, Vulmon trends · registries: CISA KEV 2026-12-09

**Mitigation:**
- Apply the latest Cisco AsyncOS software updates
- Monitor SMTP traffic for anomalous header patterns
- Implement strict egress filtering from the email gateway

**Covered by:** The Hacker News — 2026-12-10 Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access | BleepingComputer — 2026-12-10 Cisco warns of new Secure Email Gateway zero-day exploited in attacks | SecurityWeek — 2026-12-10 Cisco Warns of Another Exploited Secure Email Gateway Vulnerability

---

### 📰 Microsoft IIS Remote Code Execution
**Product:** Microsoft Internet Information Services (IIS) | **CVE:** CVE-2026-105519 | **CVSS:** 8.1 | **Threat score:** 10/10 | **Popularity:** 5.4/10 (0/7 newsrooms, 3/5 trending lists)

The vulnerability enables remote code execution via path equivalence issues. It is currently being actively exploited in the wild and has a public PoC available. Microsoft has released patches for affected Windows 10 versions.

**Why it matters:** Administrators of legacy Windows 10 IIS servers are exposed to total system compromise by unauthenticated remote attackers.

**Signals:** CISA KEV since 2026-12-10 · SSVC exploitation: active · public PoC · trending: CVE Crowd, Intruder cvemon, securityvulnerability.io trending · registries: CISA KEV 2026-12-10

**Mitigation:**
- Apply the latest Microsoft security updates
- Restrict network access to IIS management interfaces

---

### 🔄 JetBrains TeamCity Agent Hijack
**Product:** JetBrains TeamCity | **CVE:** CVE-2026-136858 | **CVSS:** 9.1 | **Threat score:** 9/10 (was 8) | **Popularity:** 7.0/10 (3/7 newsrooms, 2/5 trending lists)

**What's new since the 2026-12-06 digest:** Added to CISA KEV on 2026-12-10 and SSVC exploitation updated to active. _(facts: added to CISA KEV 2026-12-10; SSVC exploitation none -> active)_

The flaw (CWE-639) allows unauthorized registration of build agents, leading to potential supply chain attacks. It is now officially listed in CISA KEV and confirmed as actively exploited. Patches are available in versions 2026.3, 2026.2.3, and 2026.1.7.

**Why it matters:** Attackers can inject malicious code into the software build pipeline, compromising all downstream users of the produced software.

**Signals:** CISA KEV since 2026-12-10 · EPSS 0.02 · SSVC exploitation: active · trending: CVE Crowd, Intruder cvemon · registries: CISA KEV 2026-12-10

**Mitigation:**
- Update TeamCity to version 2026.3 or the latest patched maintenance release
- Restrict agent registration ports to known internal IPs
- Rotate all build agent credentials

**Covered by:** The Hacker News — 2026-12-03 Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication | BleepingComputer — 2026-12-04 Critical JetBrains TeamCity flaw exploited to hijack build agents | SecurityWeek — 2026-12-04 JetBrains TeamCity Vulnerability Exploited One Day After Disclosure

---

### 📰 Palo Alto Networks PAN-OS SAML Flaw
**Product:** Palo Alto Networks PAN-OS (PA-Series, VM-Series, Panorama) | **CVE:** CVE-2026-0342 | **CVSS:** 8.3 | **Threat score:** 9/10 | **Popularity:** 5.4/10 (2/7 newsrooms, 1/5 trending lists)

The flaw enables an attacker to send crafted SAML responses that can trigger a denial of service, causing the firewall to reboot into maintenance mode. It also allows for unauthorized requests from the firewall to internal services. CISA added it to KEV on 2026-12-10 as it is being actively targeted.

**Why it matters:** Organizations using PAN-OS for perimeter security are exposed to firewall outages and internal network pivoting by unauthenticated remote attackers.

**Signals:** CISA KEV since 2026-12-10 · EPSS 0.00 · SSVC exploitation: active · trending: CVE Crowd · registries: CISA KEV 2026-12-10

**Mitigation:**
- Apply the latest PAN-OS security updates
- Review SAML authentication logs for anomalous responses
- Restrict access to the management interface

**Covered by:** The Hacker News — 2026-12-10 Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls | BleepingComputer — 2026-12-10 New Palo Alto Networks PAN-OS flaw actively targeted in attacks

---

### 📰 Linux Kernel bpf Use-After-Free
**Product:** Linux Kernel | **CVE:** CVE-2026-52910 | **CVSS:** 7.8 | **Threat score:** 9/10 | **Popularity:** 5.4/10 (2/7 newsrooms, 1/5 trending lists)

The issue occurs when a cBPF program is freed immediately while another thread is sending UDP packets to the group. It was added to CISA KEV on 2026-12-09. Reports indicate this flaw has been targeted in LLM-assisted attacks.

**Why it matters:** Systems running affected Linux kernels are vulnerable to local privilege escalation or system crashes, with active exploitation reported.

**Signals:** CISA KEV since 2026-12-09 · EPSS 0.00 · SSVC exploitation: active · trending: CVE Crowd · registries: CISA KEV 2026-12-09

**Mitigation:**
- Update the Linux kernel to the latest stable version
- Disable unprivileged bpf if not required

**Covered by:** The Hacker News — 2026-12-07 AI-Assisted Hacker Breaches Apereo CAS Servers, Steals About 9,000 MFA Secrets | SecurityWeek — 2026-12-10 Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV

---

### 🔄 Ivanti ITSM Remote Code Execution
**Product:** Ivanti IT Service Management (On-Prem) | **CVE:** CVE-2026-126124 | **CVSS:** 10 | **Threat score:** 9/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

**What's new since the 2026-12-10 digest:** The Hacker News reports attackers are targeting the flaw just one day after the patch was released.

This critical flaw exists in multiple versions of Ivanti ITSM, including On-Prem installations. While no public PoC is listed, the vulnerability is highly automatable and carries a CVSS 10. Patches were released in November 2026.

**Why it matters:** Organizations using Ivanti ITSM are at risk of full server takeover by unauthenticated remote actors.

**Signals:** EPSS 0.04 · SSVC exploitation: none

**Mitigation:**
- Update to version 2026.3.1.3 or the latest November 2026 security patches
- Monitor logs for unusual deserialization patterns

**Covered by:** The Hacker News — 2026-12-10 Attackers Target Ivanti ITSM Just One Day After Patch Released for CVSS 10.0 RCE Flaw

---

## 🟠 HIGH

### 🔄 Windows HTTP.sys 'IIS2Bleed'
**Product:** Microsoft Windows 10 (1809, 21H2) | **CVE:** CVE-2026-145705 | **CVSS:** 7.5 | **Threat score:** 8/10 (was 7) | **Popularity:** 7.0/10 (2/7 newsrooms, 3/5 trending lists)

**What's new since the 2026-12-10 digest:** Public PoC appeared and reports indicate the flaw can be used for unauthenticated RCE. _(facts: public PoC appeared)_

Originally reported as an information disclosure flaw, new research shows it can be used to steal ASP.NET keys. This escalation allows attackers to achieve unauthenticated remote code execution (RCE) on IIS servers. A public PoC is now available.

**Why it matters:** IIS server administrators are at risk of full system compromise via unauthenticated remote attacks.

**Signals:** EPSS 0.11 · SSVC exploitation: none · public PoC · trending: CVE Crowd, Intruder cvemon, Vulmon trends

**Mitigation:**
- Apply Microsoft security updates for Windows 10
- Disable unnecessary IIS services

**Covered by:** The Hacker News — 2026-12-09 IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers | BleepingComputer — 2026-12-09 Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE

---

### 📰 F5 AI Guardrails SSRF
**Product:** F5 AI Guardrails and Red Team | **CVE:** CVE-2026-144435 | **CVSS:** 6.5 | **Threat score:** 7/10 | **Popularity:** 6.3/10 (2/7 newsrooms, 2/5 trending lists)

The vulnerability allows high-level administrators to send HTTP requests to internal services via the web interface. F5 has confirmed active exploitation of this flaw. It was added to CISA KEV on 2026-12-09.

**Why it matters:** Attackers with compromised admin credentials can pivot from the AI Guardrails interface to probe and attack other internal network resources.

**Signals:** CISA KEV since 2026-12-09 · EPSS 0.02 · SSVC exploitation: active · trending: CVE Crowd, Vulmon trends · registries: CISA KEV 2026-12-09

**Mitigation:**
- Update F5 AI Guardrails software to the patched version
- Implement strict access controls for administrative interfaces

**Covered by:** The Hacker News — 2026-12-10 F5 Warns of Two Actively Exploited Flaws, Including Critical BIG-IP RCE Vulnerability | SecurityWeek — 2026-12-10 F5 Patches Exploited BIG-IP APM, AI Security Vulnerabilities

---

## 🟡 MEDIUM

### 📰 Apache HTTP Server mod_http2 RCE
**Product:** Apache HTTP Server | **CVE:** CVE-2026-137827 | **CVSS:** 9.8 | **Threat score:** 6/10 | **Popularity:** 5.4/10 (1/7 newsrooms, 2/5 trending lists)

The flaw affects versions 2.4.17 through 2.4.71 when HTTP/2 is enabled and reverse DNS lookups are configured. Concurrent requests to resources requiring these lookups can crash child processes or allow RCE. A patch is available in the latest releases.

**Why it matters:** Servers using HTTP/2 with 'HostnameLookups On' or 'Require host' are vulnerable to remote crashes or code execution.

**Signals:** SSVC exploitation: none · trending: CVE Crowd, Vulmon trends

**Mitigation:**
- Update Apache HTTP Server to the latest version
- Disable reverse DNS lookups if not required
- Disable mod_http2 if HTTP/2 is not necessary

**Covered by:** The Hacker News — 2026-12-10 Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups

---

### 📰 GNU C Library (glibc) Privilege Escalation
**Product:** GNU C Library (glibc) | **CVE:** CVE-2026-136270 | **CVSS:** 7.8 | **Threat score:** 4/10 | **Popularity:** 5.4/10 (1/7 newsrooms, 2/5 trending lists)

This 26-year-old flaw affects glibc versions 2.2 through 2.44. An attacker must have local access to influence the environment and execute standard setuid programs. It primarily impacts Linux distributions like Ubuntu and Debian.

**Why it matters:** Local users on affected Linux systems can potentially gain root or elevated privileges.

**Signals:** EPSS 0.00 · trending: CVE Crowd, Vulmon trends

**Mitigation:**
- Update glibc to version 2.45 or later
- Restrict access to setuid binaries where possible

**Covered by:** The Hacker News — 2026-12-09 26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian

---

## 📋 Noted

- **CVE-2021-34473** (Microsoft Exchange Server): Remote code execution vulnerability currently being targeted in active attacks.
- **CVE-2021-26855** (Microsoft Exchange Server): Remote code execution vulnerability currently being targeted in active attacks.
- **CVE-2020-0688** (Microsoft Exchange Server): Memory corruption vulnerability allowing remote code execution.
- **CVE-2026-61500** (Rejetto HFS): Session forgery via predictable signing keys allows administrative access and RCE.
- **CVE-2026-80325** (Ping Identity PingIDM): Incorrect permission assignment allows authenticated users to execute arbitrary scripts.
- **CVE-2026-23871** (WhatsApp for Android): Incomplete validation of ad-reply URLs can reveal a target's IP address.
- **CVE-2026-125160** (TYPO3 CMS): Information disclosure in Form Framework reveals server storage paths.
- **CVE-2026-87886** (Acronis Backup): Insecure file permissions allow local privilege escalation.
- **CVE-2026-58868** (Android): Memory safety flaws allowing remote code execution and denial of service.
- **CVE-2026-142393** (Ivanti Virtual Traffic Manager): OS command injection allows authenticated admins to achieve RCE.
- **CVE-2026-93646** (Zimbra Collaboration Suite): Authorization bypass in OnlyOffice integration allows arbitrary script execution.
- **CVE-2026-133164** (WatchGuard Fireware OS): Pre-authentication heap overflow in iked allows remote code execution.
- **CVE-2026-142511** (WatchGuard System Manager): Missing authentication in agent interface allows retrieval of sensitive configuration.
- **CVE-2026-124275** (Kubernetes): Data race in JSONPath evaluator allows authenticated RCE via CustomResourceDefinition.
- **CVE-2026-93887** (WatchGuard Fireware OS): Pre-authentication heap overflow in IKEv2 EAP-MSCHAPv2 allows remote code execution.
- **CVE-2026-129183** (WatchGuard Fireware OS): Stack buffer overflow in Management Server connection allows remote code execution.
- **CVE-2026-59024** (Google Android): Out-of-bounds write in video decoder allows remote code execution without user interaction.
- **CVE-2026-58897** (Google Android): Logic error allows remote escalation of privilege without user interaction.
- **CVE-2026-0343** (Palo Alto Networks PAN-OS): Authenticated administrator can execute arbitrary code with root privileges.
- **CVE-2026-59039** (Google Android): Race condition in IP Multimedia Subsystem allows remote code execution.
- **CVE-2026-120506** (orjson): Out-of-bounds write in compact serializer can lead to code execution.
- **CVE-2026-129093** (WatchGuard System Manager): Improper authentication allows unauthenticated modification of logging and service settings.
- **CVE-2026-93629** (Zimbra Collaboration Suite): Authentication bypass allows unauthenticated senders to insert forged calendar invitations.
- **CVE-2026-93627** (Zimbra Collaboration Suite): Authentication bypass allows unauthenticated senders to modify or cancel existing meetings.
- **CVE-2026-93628** (Zimbra Collaboration Suite): Authentication bypass allows unauthenticated senders to forge attendee responses.
- **CVE-2026-49928** (Google Android): Integer overflow allows remote code execution without user interaction.
- **CVE-2026-45530** (Google Android): Improper input validation allows local escalation of privilege.
- **CVE-2026-130807** (Apache HTTP Server): Use-after-free in mod_ssl allows unauthenticated RCE via HTTP/2 connections.
- **CVE-2026-21589** (Atlassian Data Center Products): Arbitrary file access allows unauthenticated attackers to read specific web application files.
- **CVE-2026-73570** (Zimbra Collaboration): Improper sanitization of SNMP notifications allows unauthenticated remote code execution.

## Index

Every CVE of today's findings; later digests check it so they do not repeat themselves.

| CVE | Finding | Score | First seen |
|---|---|---|---|
| CVE-2026-142748 | .NET Framework 'NemesIIS' RCE | 10 | 2026-12-09 |
| CVE-2026-145717 | F5 BIG-IP APM RCE | 10 | 2026-12-11 |
| CVE-2026-147577 | Fortinet FortiManager/Analyzer RCE | 10 | 2026-12-11 |
| CVE-2026-131530 | Cisco Secure Email Gateway Root RCE | 10 | 2026-12-11 |
| CVE-2026-105519 | Microsoft IIS Remote Code Execution | 10 | 2026-12-11 |
| CVE-2026-136858 | JetBrains TeamCity Agent Hijack | 9 | 2026-12-06 |
| CVE-2026-0342 | Palo Alto Networks PAN-OS SAML Flaw | 9 | 2026-12-11 |
| CVE-2026-52910 | Linux Kernel bpf Use-After-Free | 9 | 2026-12-11 |
| CVE-2026-126124 | Ivanti ITSM Remote Code Execution | 9 | 2026-12-10 |
| CVE-2026-145705 | Windows HTTP.sys 'IIS2Bleed' | 8 | 2026-12-10 |
| CVE-2026-144435 | F5 AI Guardrails SSRF | 7 | 2026-12-11 |
| CVE-2026-137827 | Apache HTTP Server mod_http2 RCE | 6 | 2026-12-11 |
| CVE-2026-136270 | GNU C Library (glibc) Privilege Escalation | 4 | 2026-12-11 |

## Source Coverage

| Source | Type | Status | Items |
|---|---|---|---|
| The Hacker News | news | ✅ | 105 |
| BleepingComputer | news | ✅ | 130 |
| SecurityWeek | news | ✅ | 85 |
| Krebs on Security | news | ✅ | 2 |
| Rapid7 blog | news | ✅ | 10 |
| Schneier on Security | news | ✅ | 12 |
| Cloudflare security blog | news | ✅ | 4 |
| CVE Crowd | buzz | ✅ | 44 |
| CVE Crowd | buzz | ✅ | 44 |
| Vulmon trends | buzz | ✅ | 26 |
| Intruder cvemon | buzz | ✅ | 8 |
| securityvulnerability.io trending | buzz | ✅ | 18 |
| ZoomEye | buzz | ✅ | 5 |
| FediSecFeeds | signal | ✅ | 25 |
| 0xMarcio trending public PoCs | signal | ✅ | 51 |
| CISA KEV | feed | ✅ | 17 |
| oss-security mailing list | feed | ✅ | 96 |
| CERT/CC vulnerability notes | feed | ✅ | 1 |
| OpenCVE latest | feed | ✅ | 20 |
| Full Disclosure mailing list | feed | ✅ | 15 |
| GitHub Security Lab advisories | feed | ✅ | 0 |
