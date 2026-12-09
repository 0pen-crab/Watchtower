# Watchtower Night Report — 2026-12-09
**Cycle:** Night | **Generated:** 2026-12-09 03:10 UTC
**Sources checked:** 21/21 | **KEV additions (30 days):** 10

---

## 🟡 MEDIUM

### 📰 Linux Kernel TCP Port Hijacking
**Product:** Linux Kernel | **CVE:** CVE-2026-143532 | **CVSS:** 7.8 | **Threat score:** 6/10 | **Popularity:** 5.4/10 (1/7 newsrooms, 2/5 trending lists)

The issue occurs when the port is in the FASTREUSEPORT_STRICT state, causing the kernel to skip certain bind conflict checks. This could potentially lead to port hijacking. A fix has been merged into the kernel.

**Why it matters:** Systems using SO_REUSEPORT for high-performance networking may be vulnerable to local socket conflicts or hijacking.

**Signals:** EPSS 0.00 · trending: CVE Crowd, Vulmon trends · registries: oss-security mailing list

**Mitigation:**
- Update the Linux kernel to the latest stable version
- Monitor for unusual socket binding behavior

**Covered by:** The Hacker News — 2026-12-08 Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw

---

### 📰 .NET Framework Remote Code Execution
**Product:** .NET Framework (3.5, 4.6.2, 4.7, 4.7.1, 4.7.2) | **CVE:** CVE-2026-142748 | **CVSS:** 9.8 | **Threat score:** 6/10 | **Popularity:** 5.4/10 (0/7 newsrooms, 3/5 trending lists)

This is a code injection vulnerability that allows remote execution. No public PoC is currently available, and it is not listed in KEV. Microsoft has issued a security advisory.

**Why it matters:** Servers running legacy .NET Framework versions are at risk of complete system compromise via remote code execution.

**Signals:** SSVC exploitation: none · trending: CVE Crowd, Intruder cvemon, securityvulnerability.io trending

**Mitigation:**
- Update .NET Framework to the latest patched versions
- Implement network segmentation to limit access to affected services

---

## 📋 Noted

- **CVE-2021-34473** (Microsoft Exchange Server): Remote code execution vulnerability currently being exploited in the wild.
- **CVE-2021-26855** (Microsoft Exchange Server): Remote code execution vulnerability currently being exploited in the wild.
- **CVE-2020-0688** (Microsoft Exchange Server): Memory corruption vulnerability allowing remote code execution.
- **CVE-2026-61500** (Rejetto HFS): Session forgery via predictable signing keys leading to administrative access and RCE.
- **CVE-2026-120705** (GeoServer): Unauthenticated XML injection in WFS GetFeatureById.
- **CVE-2026-129243** (GeoServer): Service security rule bypass via prefixed service names.
- **CVE-2026-133323** (Mitel MiCollab): Unauthenticated blind command injection in the AWV component.
- **CVE-2026-133303** (Mitel MiCollab): Unauthenticated XML injection allowing arbitrary command execution.
- **CVE-2026-133311** (Mitel MiCollab): Unauthorized access to sensitive information via improper authentication.
- **CVE-2026-133324** (Mitel MiCollab): Unauthenticated authentication bypass in the AWV component.
- **CVE-2026-125160** (TYPO3 CMS): Information disclosure of storage paths via raw error messages in the Form Framework.
- **CVE-2026-133275** (Mitel MiCollab): Unauthenticated arbitrary file upload due to insufficient validation.
- **CVE-2026-87886** (Acronis Backup): Local privilege escalation due to insecure file permissions in various plugins.
- **CVE-2026-58868** (Google Android): Heap buffer overflow in FrameDecoder allowing remote code execution.
- **CVE-2026-124827** (Django): Server-side file-write via RasterField assignment potentially leading to RCE.
- **CVE-2026-135202** (WP connect Plugins): Supply chain attack involving backdoored WordPress plugins.
- **CVE-2026-118148** (Microsoft Windows): Active Directory Domain Services elevation of privilege vulnerability.
- **CVE-2026-59024** (Google Android): Out-of-bounds write in video decoder allowing remote code execution.
- **CVE-2026-58897** (Google Android): Permission bypass allowing remote escalation of privilege.
- **CVE-2026-120164** (SAP Kyma API Gateway): Authorization bypass allowing unauthenticated access to protected functionality.
- **CVE-2026-129558** (Hitachi JP1/IT Desktop Management 2): Stack-based buffer overflow vulnerability.
- **CVE-2026-59039** (Google Android): Memory corruption in IP Multimedia Subsystem allowing remote code execution.
- **CVE-2026-118331** (Google Chrome): Use-after-free in FileAPI allowing remote code execution outside the sandbox.
- **CVE-2026-120171** (SAP Commerce Cloud (yForms)): Missing authorization check allowing unauthenticated external access to components.
- **CVE-2026-93629** (Zimbra Collaboration Suite): Authentication bypass allowing forged iCalendar REQUEST organizer identity.
- **CVE-2026-93627** (Zimbra Collaboration Suite): Authentication bypass allowing forged iCalendar CANCEL/REQUEST organizer identity.
- **CVE-2026-93628** (Zimbra Collaboration Suite): Authentication bypass allowing forged iCalendar REPLY attendee responses.
- **CVE-2026-49928** (Google Android): Integer overflow leading to out-of-bounds write and remote code execution.
- **CVE-2026-125686** (TeamViewer): Local privilege escalation via untrusted pointer dereference in the audio driver.
- **CVE-2026-45530** (Google Android): Permission bypass in apex_manifest allowing local escalation of privilege.

## Index

Every CVE of today's findings; later digests check it so they do not repeat themselves.

| CVE | Finding | Score | First seen |
|---|---|---|---|
| CVE-2026-143532 | Linux Kernel TCP Port Hijacking | 6 | 2026-12-09 |
| CVE-2026-142748 | .NET Framework Remote Code Execution | 6 | 2026-12-09 |

## Source Coverage

| Source | Type | Status | Items |
|---|---|---|---|
| The Hacker News | news | ✅ | 97 |
| BleepingComputer | news | ✅ | 120 |
| SecurityWeek | news | ✅ | 79 |
| Krebs on Security | news | ✅ | 1 |
| Schneier on Security | news | ✅ | 11 |
| Rapid7 blog | news | ✅ | 8 |
| Cloudflare security blog | news | ✅ | 2 |
| CVE Crowd | buzz | ✅ | 16 |
| CVE Crowd | buzz | ✅ | 16 |
| ZoomEye | buzz | ✅ | 5 |
| securityvulnerability.io trending | buzz | ✅ | 18 |
| Intruder cvemon | buzz | ✅ | 9 |
| Vulmon trends | buzz | ✅ | 26 |
| FediSecFeeds | signal | ✅ | 25 |
| 0xMarcio trending public PoCs | signal | ✅ | 51 |
| CISA KEV | feed | ✅ | 10 |
| CERT/CC vulnerability notes | feed | ✅ | 1 |
| GitHub Security Lab advisories | feed | ✅ | 0 |
| Full Disclosure mailing list | feed | ✅ | 15 |
| oss-security mailing list | feed | ✅ | 94 |
| OpenCVE latest | feed | ✅ | 20 |
