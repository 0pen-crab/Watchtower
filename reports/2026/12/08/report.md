# Watchtower Night Report — 2026-12-08
**Cycle:** Night | **Generated:** 2026-12-08 03:08 UTC
**Sources checked:** 21/21 | **KEV additions (30 days):** 20

---

## 🔴 CRITICAL

### 📰 Microsoft Exchange Server Spoofing Zero-Day
**Product:** Microsoft Exchange Server | **CVE:** CVE-2026-145693, CVE-2026-42897 | **CVSS:** 9.3 | **Threat score:** 10/10 | **Popularity:** 8.1/10 (3/7 newsrooms, 4/5 trending lists)

The flaw is being exploited as a zero-day in the wild. Microsoft has warned of active attacks, and for some versions, no patch is currently available. It involves improper neutralization of input during web page generation.

**Why it matters:** Organizations running Exchange Server are exposed to spoofing attacks that can be used for phishing or credential theft.

**Signals:** CISA KEV since 2026-12-07 · SSVC exploitation: active · trending: CVE Crowd, Intruder cvemon, Vulmon trends, securityvulnerability.io trending · registries: CISA KEV 2026-12-07

**Mitigation:**
- Apply official Microsoft security updates immediately
- Monitor web logs for unusual XSS patterns
- Implement strict Content Security Policies (CSP)

**Covered by:** The Hacker News — 2026-12-07 New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available | BleepingComputer — 2026-12-07 Microsoft warns of Exchange Server zero-day exploited in attacks | SecurityWeek — 2026-12-07 Microsoft Warns of Exploited Exchange Zero-Day

---

### 📰 TeamViewer Client RCE Chain
**Product:** TeamViewer Android SDK and Assist AR | **CVE:** CVE-2026-125690 | **CVSS:** 10 | **Threat score:** 9/10 | **Popularity:** 5.4/10 (2/7 newsrooms, 1/5 trending lists)

The flaw carries a maximum CVSS score of 10.0 and affects Remote, Tensor, and ONE clients. Technical details are currently withheld by the vendor to prevent exploitation while users patch.

**Why it matters:** Any user of the affected TeamViewer clients is vulnerable to complete remote system takeover without authentication.

**Signals:** trending: CVE Crowd

**Mitigation:**
- Update all TeamViewer clients to the latest fixed versions
- Restrict unnecessary remote access ports at the network perimeter

**Covered by:** The Hacker News — 2026-12-07 TeamViewer Warns of Critical CVSS 10.0 Flaw That Could Allow Remote Code Execution | BleepingComputer — 2026-12-07 TeamViewer urges customers to patch max severity RCE chain

---

## 📋 Noted

- **CVE-2026-61500** (rejetto hfs): Remote administrative access and RCE via session forgery using predictable signing keys.
- **CVE-2026-120705** (geoserver geoserver): Unauthenticated XML injection in WFS GetFeatureById operation.
- **CVE-2026-129243** (geoserver geoserver): Bypass of service security rules via prefixed service names.
- **CVE-2026-133323** (Mitel MiCollab): Unauthenticated blind command injection in the AWV component.
- **CVE-2026-80326** (Ping Identity PingIDM): Privilege escalation via improper preservation of permissions during object copying.
- **CVE-2026-133303** (Mitel MiCollab): Unauthenticated XML injection leading to arbitrary command execution in the AWV component.
- **CVE-2026-133311** (Mitel MiCollab): Unauthorized access to sensitive information in the AWV component.
- **CVE-2026-133324** (Mitel MiCollab): Unauthenticated authentication bypass in the AWV component.
- **CVE-2026-125160** (TYPO3 TYPO3 CMS): Information disclosure of server storage paths via raw error messages in the Form Framework.
- **CVE-2026-133275** (Mitel MiCollab): Unauthenticated arbitrary file upload in the AWV component.
- **CVE-2026-87886** (Acronis Backup): Local privilege escalation due to insecure file permissions in various backup plugins.
- **CVE-2026-58868** (Google Android): Remote code execution via heap buffer overflow in FrameDecoder.cpp.
- **CVE-2026-124827** (djangoproject Django): Server-side file-write via RasterField assignment potentially leading to RCE.
- **CVE-2026-134401** (Google Chrome): Remote code execution outside the sandbox via improper input validation in Variations.
- **CVE-2026-129817** (Apache Submarine): Bypass of API authentication rules in all versions (project retired).
- **CVE-2026-59024** (Google Android): Remote code execution via out-of-bounds write in impeg2d_dec_i_mb_params.
- **CVE-2026-58897** (Google Android): Remote escalation of privilege via logic error in permission checks.
- **CVE-2026-137843** (Zimbra ZCS): Authorization vulnerability allowing granting of loginAs mailbox delegation rights.
- **CVE-2026-98232** (Linux Linux): Root access via malicious USB devices due to lack of MODE SENSE length validation in scsi_cdl_enable().
- **CVE-2026-59039** (Google Android): Remote code execution via race condition in IP Multimedia Subsystem.
- **CVE-2026-118331** (Google Chrome): Remote code execution outside the sandbox via use-after-free in FileAPI.
- **CVE-2026-93629** (Zimbra ZCS): Authentication bypass allowing forged iCalendar REQUEST organizer identity.
- **CVE-2026-93627** (Zimbra ZCS): Authentication bypass allowing forged iCalendar CANCEL/REQUEST organizer identity.
- **CVE-2026-93628** (Zimbra ZCS): Authentication bypass allowing forged iCalendar REPLY attendee responses.
- **CVE-2026-49928** (Google Android): Remote code execution via integer overflow leading to out-of-bounds write.
- **CVE-2026-125686** (TeamViewer): Local privilege escalation to SYSTEM via untrusted pointer dereference in the audio driver.
- **CVE-2026-45530** (Google Android): Local escalation of privilege via improper input validation in ParseManifest.
- **CVE-2020-0688** (Microsoft Exchange Server): Remote code execution via memory corruption.
- **CVE-2022-42475** (Fortinet FortiOS/FortiProxy): Remote unauthenticated RCE via heap-based buffer overflow in SSL-VPN.
- **CVE-2026-35616** (Fortinet FortiClientEMS): Unauthenticated RCE via improper access control.

## Index

Every CVE of today's findings; later digests check it so they do not repeat themselves.

| CVE | Finding | Score | First seen |
|---|---|---|---|
| CVE-2026-145693 | Microsoft Exchange Server Spoofing Zero-Day | 10 | 2026-12-08 |
| CVE-2026-42897 | Microsoft Exchange Server Spoofing Zero-Day | 10 | 2026-12-08 |
| CVE-2026-125690 | TeamViewer Client RCE Chain | 9 | 2026-12-08 |

## Source Coverage

| Source | Type | Status | Items |
|---|---|---|---|
| The Hacker News | news | ✅ | 97 |
| BleepingComputer | news | ✅ | 116 |
| SecurityWeek | news | ✅ | 77 |
| Krebs on Security | news | ✅ | 1 |
| Schneier on Security | news | ✅ | 11 |
| Rapid7 blog | news | ✅ | 9 |
| Cloudflare security blog | news | ✅ | 2 |
| CVE Crowd | buzz | ✅ | 23 |
| CVE Crowd | buzz | ✅ | 23 |
| ZoomEye | buzz | ✅ | 5 |
| securityvulnerability.io trending | buzz | ✅ | 18 |
| Intruder cvemon | buzz | ✅ | 9 |
| Vulmon trends | buzz | ✅ | 26 |
| FediSecFeeds | signal | ✅ | 32 |
| 0xMarcio trending public PoCs | signal | ✅ | 48 |
| CISA KEV | feed | ✅ | 20 |
| CERT/CC vulnerability notes | feed | ✅ | 0 |
| GitHub Security Lab advisories | feed | ✅ | 0 |
| Full Disclosure mailing list | feed | ✅ | 14 |
| oss-security mailing list | feed | ✅ | 118 |
| OpenCVE latest | feed | ✅ | 20 |
