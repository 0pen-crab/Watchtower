# Watchtower Night Report — 2026-12-07
**Cycle:** Night | **Generated:** 2026-12-07 03:04 UTC
**Sources checked:** 21/21 | **KEV additions (30 days):** 22

---

## 🟡 MEDIUM

### 📰 Linux Kernel TCP Segment Coalescing Vulnerability
**Product:** Linux Kernel | **CVE:** CVE-2026-143152 | **CVSS:** 9.8 | **Threat score:** 6/10 | **Popularity:** 5.4/10 (0/7 newsrooms, 3/5 trending lists)

The flaw occurs when multiple FIN segments are coalesced into a single socket buffer, causing the receive path to advance the sequence number incorrectly. This can lead to memory corruption or system instability during TCP out-of-order queue processing. A patch has been released in the upstream kernel to prevent coalescing segments after a FIN.

**Why it matters:** Administrators of Linux-based servers and cloud infrastructure are exposed. An attacker could potentially cause a denial-of-service or achieve remote code execution by sending specially crafted TCP packets.

**Signals:** EPSS 0.01 · trending: Intruder cvemon, Vulmon trends, securityvulnerability.io trending

**Mitigation:**
- Update the Linux kernel to the latest patched version
- Apply vendor-specific security updates for your distribution
- Implement network-level filtering to drop malformed TCP traffic

---

## 📋 Noted

- **CVE-2026-61500** (rejetto hfs): Remote administrative access and RCE via session cookie forgery using a predictable signing key.
- **CVE-2026-120705** (geoserver geoserver): Unauthenticated XML injection in WFS GetFeatureById operation.
- **CVE-2026-129243** (geoserver geoserver): Authentication bypass for restricted service operations via prefixed service names.
- **CVE-2026-133323** (Mitel MiCollab): Unauthenticated blind command injection in the AWV component.
- **CVE-2026-131914** (Idunno AntiCsrf): Unauthenticated remote code execution via deserialization of untrusted data in ASP.NET.
- **CVE-2026-133303** (Mitel MiCollab): Unauthenticated XML injection in the AWV component leading to arbitrary command execution.
- **CVE-2026-133311** (Mitel MiCollab): Unauthorized access to sensitive information in the AWV component via improper authentication.
- **CVE-2026-133324** (Mitel MiCollab): Unauthenticated authentication bypass in the AWV component.
- **CVE-2026-125160** (TYPO3 TYPO3 CMS): Information disclosure of server storage paths via raw error messages in the Form Framework.
- **CVE-2026-133275** (Mitel MiCollab): Unauthenticated arbitrary file upload in the AWV component due to insufficient validation.
- **CVE-2026-87886** (Acronis Backup): Local privilege escalation due to insecure file permissions in various backup plugins.
- **CVE-2026-58868** (Google Android): Remote code execution via heap buffer overflow in FrameDecoder.cpp.
- **CVE-2026-124827** (djangoproject Django): Server-side file-write via RasterField assignment potentially leading to RCE.
- **CVE-2026-124286** (Erlang OTP): TLS 1.2 handshake flaw allowing on-path attackers to impersonate servers.
- **CVE-2026-59024** (Google Android): Remote code execution via out-of-bounds write in impeg2d_dec_i_mb_params.
- **CVE-2026-58897** (Google Android): Remote escalation of privilege via logic error leading to permission bypass.
- **CVE-2026-59039** (Google Android): Remote code execution via race condition in the IP Multimedia Subsystem.
- **CVE-2026-98232** (Linux Linux): Kernel stack buffer overflow in scsi_cdl_enable() via malicious USB devices.
- **CVE-2026-118331** (Google Chrome): Use-after-free in FileAPI allowing remote code execution outside the sandbox.
- **CVE-2026-93629** (Zimbra Collaboration Suite): Authentication bypass allowing forged iCalendar REQUEST organizer identities.
- **CVE-2026-93627** (Zimbra Collaboration Suite): Authentication bypass allowing unauthorized cancellation or modification of calendar meetings.
- **CVE-2026-93628** (Zimbra Collaboration Suite): Authentication bypass allowing forged iCalendar REPLY attendee responses.
- **CVE-2026-49928** (Google Android): Remote code execution via integer overflow leading to out-of-bounds write.
- **CVE-2026-45530** (Google Android): Local escalation of privilege via permission bypass in ParseManifest.
- **CVE-2026-145767** (Edimax BR-6288ACL): Remote command injection via the submit-url argument in formAccept.
- **CVE-2020-0688** (Microsoft Exchange Server): Remote code execution via memory corruption in Exchange software.
- **CVE-2026-21589** (Atlassian Data Center products): Unauthenticated arbitrary file access to specific files in the web application root.
- **CVE-2026-73570** (Zimbra Collaboration): Unauthenticated remote code execution via improper sanitization of SNMP notifications.
- **CVE-2026-76504** (Cisco Catalyst SD-WAN Manager): Unauthenticated admin access via URI encoding bypass in API session authentication.
- **CVE-2026-133968** (Project-MONIA MONAI Label): Directory traversal leading to remote code execution via the image parameter.

## Index

Every CVE of today's findings; later digests check it so they do not repeat themselves.

| CVE | Finding | Score | First seen |
|---|---|---|---|
| CVE-2026-143152 | Linux Kernel TCP Segment Coalescing Vulnerability | 6 | 2026-12-07 |

## Source Coverage

| Source | Type | Status | Items |
|---|---|---|---|
| The Hacker News | news | ✅ | 97 |
| BleepingComputer | news | ✅ | 109 |
| SecurityWeek | news | ✅ | 77 |
| Krebs on Security | news | ✅ | 1 |
| Schneier on Security | news | ✅ | 11 |
| Rapid7 blog | news | ✅ | 9 |
| Cloudflare security blog | news | ✅ | 2 |
| CVE Crowd | buzz | ✅ | 11 |
| CVE Crowd | buzz | ✅ | 11 |
| ZoomEye | buzz | ✅ | 5 |
| securityvulnerability.io trending | buzz | ✅ | 18 |
| Intruder cvemon | buzz | ✅ | 8 |
| Vulmon trends | buzz | ✅ | 26 |
| FediSecFeeds | signal | ✅ | 67 |
| 0xMarcio trending public PoCs | signal | ✅ | 48 |
| CISA KEV | feed | ✅ | 22 |
| CERT/CC vulnerability notes | feed | ✅ | 0 |
| GitHub Security Lab advisories | feed | ✅ | 0 |
| Full Disclosure mailing list | feed | ✅ | 14 |
| oss-security mailing list | feed | ✅ | 114 |
| OpenCVE latest | feed | ✅ | 21 |
