# Watchtower Night Report — 2026-12-10
**Cycle:** Night | **Generated:** 2026-12-10 03:10 UTC
**Sources checked:** 21/21 | **KEV additions (30 days):** 16

---

## 🔴 CRITICAL

### 🔄 .NET Framework 'NemesIIS' RCE
**Product:** Microsoft .NET Framework 3.5, 4.6.2, 4.7, 4.7.1, 4.7.2 | **CVE:** CVE-2026-142748 | **CVSS:** 9.8 | **Threat score:** 10/10 (was 6) | **Popularity:** 8.6/10 (4/7 newsrooms, 4/5 trending lists)

**What's new since the 2026-12-09 digest:** Added to CISA KEV on 2026-12-09 and public PoC appeared. _(facts: added to CISA KEV 2026-12-09; public PoC appeared)_

This critical flaw, nicknamed NemesIIS, enables unauthenticated remote code execution via a single HTTP request. It was added to CISA KEV on December 9 after reports of exploitation attempts began hours after disclosure. A public PoC is now available.

**Why it matters:** Organizations running IIS servers with affected .NET versions are exposed to zero-click, total system compromise.

**Signals:** CISA KEV since 2026-12-09 · EPSS 0.09 · SSVC exploitation: none · public PoC · trending: CVE Crowd, Intruder cvemon, Vulmon trends, securityvulnerability.io trending · registries: CISA KEV 2026-12-09

**Mitigation:**
- Apply Microsoft security updates immediately
- Restrict access to IIS management interfaces
- Monitor for unusual child processes spawning from w3wp.exe

**Covered by:** The Hacker News — 2026-12-09 Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure | BleepingComputer — 2026-12-09 NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks | SecurityWeek — 2026-12-09 Microsoft ‘NemesIIS’ Vulnerability Exploited Within Hours of Disclosure | Rapid7 blog — 2026-12-09 NemesIIS (CVE-2026-142748): Critical Unauthenticated Remote Code Execution In Microsoft .NET Framework

---

### 📰 Ivanti ITSM Remote Code Execution
**Product:** Ivanti IT Service Management (On-Prem and Cloud) | **CVE:** CVE-2026-126124 | **CVSS:** 10 | **Threat score:** 9/10 | **Popularity:** 6.3/10 (3/7 newsrooms, 1/5 trending lists)

This critical vulnerability affects multiple versions of Ivanti ITSM. It is a maximum-severity flaw that requires no authentication to trigger RCE via insecure deserialization.

**Why it matters:** Organizations using Ivanti ITSM for service management are exposed to complete server compromise by remote attackers.

**Signals:** EPSS 0.03 · trending: CVE Crowd

**Mitigation:**
- Update Ivanti ITSM to version 2026.3.1.3 or the Nov 2026 security patches
- Restrict network access to the ITSM management console
- Inspect logs for unusual serialized objects in HTTP requests

**Covered by:** The Hacker News — 2026-12-09 Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login | BleepingComputer — 2026-12-09 Ivanti warns of max-severity ITSM remote code execution flaw | SecurityWeek — 2026-12-09 Hackers Target Ivanti ITSM a Day After Max-Severity Flaw Comes to Light

---

## 🟠 HIGH

### 📰 Windows HTTP.sys 'IIS2Bleed'
**Product:** Microsoft Windows 10 (Version 1809, 21H2) | **CVE:** CVE-2026-145705 | **CVSS:** 7.5 | **Threat score:** 7/10 | **Popularity:** 7.0/10 (2/7 newsrooms, 3/5 trending lists)

Nicknamed IIS2Bleed, this flaw allows attackers to leak memory contents from the kernel. Researchers have demonstrated that this information disclosure can be used to steal ASP.NET keys, leading to unauthenticated RCE.

**Why it matters:** Windows servers using HTTP.sys are vulnerable to memory leaks that can facilitate full server takeover.

**Signals:** EPSS 0.01 · trending: CVE Crowd, Intruder cvemon, Vulmon trends

**Mitigation:**
- Update Windows 10 to a supported version
- Apply the latest security patches for HTTP.sys
- Monitor for abnormal memory access patterns

**Covered by:** The Hacker News — 2026-12-09 IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers | BleepingComputer — 2026-12-09 Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE

---

## 🟡 MEDIUM

### 📰 Ivanti Virtual Traffic Manager Authentication Bypass
**Product:** Ivanti Virtual Traffic Manager | **CVE:** CVE-2026-141275 | **CVSS:** 9.8 | **Threat score:** 6/10 | **Popularity:** 5.4/10 (2/7 newsrooms, 1/5 trending lists)

The vulnerability exists in versions prior to 22.9R7 due to a failure in the authentication mechanism (CWE-306). It allows an unauthenticated remote attacker to bypass administrator login requirements. Ivanti has released a patch to address the issue.

**Why it matters:** Administrators of Ivanti VTM are exposed to complete system takeover by any remote attacker.

**Signals:** EPSS 0.05 · SSVC exploitation: none · trending: CVE Crowd

**Mitigation:**
- Update Ivanti Virtual Traffic Manager to version 22.9R7 or later
- Restrict administrative interface access to trusted networks

**Covered by:** The Hacker News — 2026-12-09 Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login | SecurityWeek — 2026-12-09 Enterprise Patch Tuesday: Adobe, Fortra, Ivanti, Nvidia Fix Vulnerabilities

---

### 📰 SAP Critical Authorization Bypasses in Kyma and Commerce Cloud
**Product:** SAP BTP Kyma Runtime (API Gateway) and SAP Commerce Cloud (yForms) | **CVE:** CVE-2026-120164, CVE-2026-120171 | **CVSS:** 10 | **Threat score:** 6/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

CVE-2026-120164 involves overlapping routing configurations in the Kyma API Gateway that bypass authorization. CVE-2026-120171 is a configuration issue in Commerce Cloud yForms allowing unintended external access. SAP has released security updates for both products.

**Why it matters:** Organizations using these SAP cloud services are at risk of sensitive data theft and unauthorized record modification.

**Signals:** EPSS 0.01 · SSVC exploitation: none

**Mitigation:**
- Apply the December 2026 SAP security patches
- Review API Gateway routing configurations for overlaps
- Audit external access permissions for yForms deployments

**Covered by:** The Hacker News — 2026-12-09 Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login | BleepingComputer — 2026-12-09 SAP patches max severity flaws in Commerce Cloud, API Gateway | SecurityWeek — 2026-12-08 SAP Patches Critical Flaws on December 2026 Patch Day

---

## 📋 Noted

- **CVE-2021-34473** (Microsoft Exchange Server): Remote code execution vulnerability currently being exploited in the wild.
- **CVE-2021-26855** (Microsoft Exchange Server): Remote code execution vulnerability currently being exploited in the wild.
- **CVE-2020-0688** (Microsoft Exchange Server): Memory corruption vulnerability allowing remote code execution.
- **CVE-2026-61500** (Rejetto HFS): Session forgery via predictable signing key allowing administrative access and RCE.
- **CVE-2026-80325** (Ping Identity PingIDM): Incorrect permission assignment allowing authenticated users to execute arbitrary scripts.
- **CVE-2026-133323** (Mitel MiCollab): Unauthenticated blind command injection in the AWV component.
- **CVE-2026-133303** (Mitel MiCollab): Unauthenticated XML injection allowing arbitrary command execution.
- **CVE-2026-133311** (Mitel MiCollab): Improper authentication allowing unauthorized access to sensitive information.
- **CVE-2026-133324** (Mitel MiCollab): Authentication bypass allowing unauthorized actions within the application.
- **CVE-2026-133275** (Mitel MiCollab): Insufficient file type validation allowing unauthenticated arbitrary file upload.
- **CVE-2026-125160** (TYPO3 CMS): Information disclosure of storage paths via raw error messages in the Form Framework.
- **CVE-2026-23871** (WhatsApp for Android): Incomplete validation of ad-reply URLs allowing IP address disclosure.
- **CVE-2026-87886** (Acronis Backup): Local privilege escalation due to insecure file permissions in various plugins.
- **CVE-2026-52910** (Linux Kernel): Use-after-free vulnerability in bpf reuseport cBPF programs.
- **CVE-2026-58868** (Google Android): Heap buffer overflow in FrameDecoder allowing remote code execution.
- **CVE-2026-142393** (Ivanti Virtual Traffic Manager): OS command injection allowing authenticated admins to achieve RCE.
- **CVE-2026-133164** (WatchGuard Fireware OS): Pre-authentication heap overflow in iked allowing remote code execution.
- **CVE-2026-142511** (WatchGuard System Manager): Missing authentication in agent interface allowing configuration modification.
- **CVE-2026-145650** (pnpm): Path traversal via manifest version string allowing arbitrary file overwrite.
- **CVE-2026-124275** (Kubernetes): Data race in JSONPath evaluator allowing authenticated RCE via CustomResourceDefinition.
- **CVE-2026-93887** (WatchGuard Fireware OS): Pre-authentication heap overflow in IKEv2 EAP-MSCHAPv2 allowing RCE.
- **CVE-2026-129183** (WatchGuard Fireware OS): Stack buffer overflow in Management Server connection allowing RCE.
- **CVE-2026-59024** (Google Android): Out-of-bounds write due to logic error allowing remote code execution.
- **CVE-2026-58897** (Google Android): Permission bypass allowing remote escalation of privilege.
- **CVE-2026-59039** (Google Android): Race condition in IP Multimedia Subsystem allowing remote code execution.
- **CVE-2026-129093** (WatchGuard System Manager): Improper authentication allowing unauthenticated privileged actions on the server.
- **CVE-2026-93629** (Zimbra Collaboration Suite): Authentication bypass allowing forged iCalendar invitations.
- **CVE-2026-93627** (Zimbra Collaboration Suite): Authentication bypass allowing unauthorized modification of calendar meetings.
- **CVE-2026-93628** (Zimbra Collaboration Suite): Authentication bypass allowing forged attendee responses to meetings.
- **CVE-2026-49928** (Google Android): Integer overflow leading to out-of-bounds write and remote code execution.

## Index

Every CVE of today's findings; later digests check it so they do not repeat themselves.

| CVE | Finding | Score | First seen |
|---|---|---|---|
| CVE-2026-142748 | .NET Framework 'NemesIIS' RCE | 10 | 2026-12-09 |
| CVE-2026-126124 | Ivanti ITSM Remote Code Execution | 9 | 2026-12-10 |
| CVE-2026-145705 | Windows HTTP.sys 'IIS2Bleed' | 7 | 2026-12-10 |
| CVE-2026-141275 | Ivanti Virtual Traffic Manager Authentication Bypass | 6 | 2026-12-10 |
| CVE-2026-120164 | SAP Critical Authorization Bypasses in Kyma and Commerce Cloud | 6 | 2026-12-10 |
| CVE-2026-120171 | SAP Critical Authorization Bypasses in Kyma and Commerce Cloud | 6 | 2026-12-10 |

## Source Coverage

| Source | Type | Status | Items |
|---|---|---|---|
| The Hacker News | news | ✅ | 100 |
| BleepingComputer | news | ✅ | 121 |
| SecurityWeek | news | ✅ | 80 |
| Krebs on Security | news | ✅ | 2 |
| Schneier on Security | news | ✅ | 12 |
| Rapid7 blog | news | ✅ | 6 |
| Cloudflare security blog | news | ✅ | 3 |
| CVE Crowd | buzz | ✅ | 31 |
| CVE Crowd | buzz | ✅ | 31 |
| ZoomEye | buzz | ✅ | 5 |
| securityvulnerability.io trending | buzz | ✅ | 18 |
| Intruder cvemon | buzz | ✅ | 7 |
| Vulmon trends | buzz | ✅ | 26 |
| FediSecFeeds | signal | ✅ | 35 |
| 0xMarcio trending public PoCs | signal | ✅ | 51 |
| CISA KEV | feed | ✅ | 16 |
| CERT/CC vulnerability notes | feed | ✅ | 1 |
| GitHub Security Lab advisories | feed | ✅ | 0 |
| Full Disclosure mailing list | feed | ✅ | 15 |
| oss-security mailing list | feed | ✅ | 91 |
| OpenCVE latest | feed | ✅ | 20 |
