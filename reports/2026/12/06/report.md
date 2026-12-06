# Watchtower Night Report — 2026-12-06
**Cycle:** Night | **Generated:** 2026-12-06 03:18 UTC
**Sources checked:** 21/21 | **KEV additions (30 days):** 24

---

## 🔴 CRITICAL

### 📰 Microsoft Azure API Management Elevation of Privilege
**Product:** Microsoft Azure API Management (APIM) | **CVE:** CVE-2026-139934 | **CVSS:** 9.8 | **Threat score:** 10/10 | **Popularity:** 6.3/10 (1/7 newsrooms, 3/5 trending lists)

The vulnerability stems from improper authorization checks within the APIM service. It is currently under active exploitation and was added to CISA KEV on 2026-12-04. Microsoft has released updates to address the flaw.

**Why it matters:** Administrators of Azure API Management are exposed; an attacker can gain unauthorized control over the API management infrastructure.

**Signals:** CISA KEV since 2026-12-04 · EPSS 0.01 · SSVC exploitation: active · trending: CVE Crowd, Intruder cvemon, Vulmon trends · registries: CISA KEV 2026-12-04

**Mitigation:**
- Apply Microsoft security updates immediately
- Review APIM access logs for unauthorized privilege changes

**Covered by:** The Hacker News — 2026-12-05 CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation

---

### 📰 Ping Identity PingIDM Privilege Escalation and RCE
**Product:** Ping Identity PingIDM | **CVE:** CVE-2026-80325, CVE-2026-80326 | **CVSS:** 9.3 | **Threat score:** 10/10 | **Popularity:** 6.3/10 (1/7 newsrooms, 3/5 trending lists)

CVE-2026-80325 allows arbitrary script execution via policy object validation, while CVE-2026-80326 enables field-level access control bypass. Both are under active exploitation and were added to CISA KEV on 2026-12-04. Patches are available, though some require manual configuration updates.

**Why it matters:** Organizations using PingIDM for identity management are at risk of full server takeover by authenticated users.

**Signals:** CISA KEV since 2026-12-04 · EPSS 0.01 · SSVC exploitation: active · trending: CVE Crowd, Intruder cvemon, Vulmon trends · registries: CISA KEV 2026-12-04

**Mitigation:**
- Update to versions 8.1.2, 8.0.3, or 7.5.4
- Perform the required configuration updates for existing installations

**Covered by:** The Hacker News — 2026-12-05 CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation

---

### 📰 Check Point Management Servers Authentication Bypass
**Product:** Check Point Multi-Domain and Quantum Security Management | **CVE:** CVE-2026-16232 | **CVSS:** 9.3 | **Threat score:** 10/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

The vulnerability enables attackers to obtain an application login token to bypass authentication. It is currently listed in CISA KEV and has been linked to an AI-driven attack campaign. Patches are available from the vendor.

**Why it matters:** Administrators of Check Point management servers are exposed; attackers can modify security policies and configurations across the network.

**Signals:** CISA KEV since 2026-07-22 · EPSS 0.80 · SSVC exploitation: active

**Mitigation:**
- Update Management Server to the latest patched version
- Restrict Trusted Clients configuration
- Limit internet access to the Management Server IP

**Covered by:** The Hacker News — 2026-11-25 Hackers Compromise 24 Check Point Management Servers in Suspected AI-Driven Attack Campaign | BleepingComputer — 2026-11-24 Hackers compromise Check Point Servers in 22 organizations | SecurityWeek — 2026-11-24 Check Point Security Management Servers Hacked in AI-Assisted Campaign

---

### 📰 Drupal Core Site Takeover Flaws
**Product:** Drupal Core | **CVE:** CVE-2026-132165, CVE-2026-136716 | **CVSS:** 9.8 | **Threat score:** 10/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

CVE-2026-132165 involves missing authentication for critical functions, while CVE-2026-136716 allows forceful browsing. Both are under active exploitation and have been added to CISA KEV. Security updates SA-CORE-2026-017 and SA-CORE-2026-019 address these issues.

**Why it matters:** Websites running affected Drupal versions are vulnerable to complete compromise and remote code execution by unauthenticated attackers.

**Signals:** CISA KEV since 2026-11-24 · EPSS 0.15 · SSVC exploitation: active · registries: CISA KEV 2026-11-24

**Mitigation:**
- Update Drupal core to versions 10.6.23+, 11.3.23+, or 11.4.14+
- Review access control security levels
- Audit site logs for unauthorized administrative access

**Covered by:** The Hacker News — 2026-11-26 Drupal Warns of New Highly Critical Site Takeover Vulnerability Under Active Exploitation | BleepingComputer — 2026-11-27 Drupal warns of new site takeover flaw exploited in attacks | SecurityWeek — 2026-11-26 Drupal Installer Patch Left a Gap Attackers Are Already Exploiting

---

### 📰 Acronis Backup Plugin Information Disclosure
**Product:** Acronis Backup for Plesk and cPanel & WHM | **CVE:** CVE-2026-87887 | **CVSS:** 7.5 | **Threat score:** 9/10 | **Popularity:** 7.0/10 (3/7 newsrooms, 2/5 trending lists)

The flaw affects specific builds of Acronis Backup for Plesk and cPanel & WHM. It is being actively exploited in the wild and was added to CISA KEV on 2026-12-03. Updates are available to resolve the authorization issue.

**Why it matters:** Users of cPanel and Plesk with the Acronis plugin installed may have sensitive backup data exposed to attackers.

**Signals:** CISA KEV since 2026-12-03 · EPSS 0.02 · SSVC exploitation: active · trending: CVE Crowd, Vulmon trends · registries: CISA KEV 2026-12-03

**Mitigation:**
- Update cPanel & WHM plugin to build 1.9.3.1031 or later
- Update Plesk extension to build 1.8.12.659 or later

**Covered by:** The Hacker News — 2026-12-04 Hackers Target Acronis Backup Plugin for cPanel and WHM in Active Exploitation Campaign | BleepingComputer — 2026-12-04 Hackers exploit new Acronis Backup vulnerability in the wild | SecurityWeek — 2026-12-04 Another Acronis Backup Plugin Zero-Day Exploited in Attacks

---

### 🔄 VMware vCenter Authentication Bypass
**Product:** VMware Telco Cloud Infrastructure and Platform, vCenter | **CVE:** CVE-2026-123890 | **CVSS:** 9.8 | **Threat score:** 9/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

**What's new since the 2026-11-20 digest:** Added to CISA KEV on 2026-11-20 and SSVC exploitation updated to active. _(facts: added to CISA KEV 2026-11-20; SSVC exploitation none -> active)_

The vulnerability enables an attacker to bypass authentication and potentially reach root privileges. It is now confirmed as actively exploited and listed in CISA KEV. Patches are available for affected versions including 8.0 and 9.x.

**Why it matters:** Organizations using VMware vCenter or Telco Cloud platforms are at risk of total infrastructure compromise.

**Signals:** CISA KEV since 2026-11-20 · EPSS 0.05 · SSVC exploitation: active

**Mitigation:**
- Apply the latest vCenter updates (e.g., 8.0 U3m, 9.1.1.0200)
- Restrict network access to the VMware Directory Service
- Monitor for unusual administrative logins

**Covered by:** The Hacker News — 2026-11-23 ⚡ Weekly Recap: VMware 0-Day, Java4Shell, NGINX2Root, Ruby2Shell, and a Whole Lot of Shell Trouble | SecurityWeek — 2026-11-24 VMware Updates Patch Critical ESX, vCenter Vulnerabilities | Rapid7 blog — 2026-11-24 Rapid7 Analysis: VMware vCenter SRP Authentication Bypass to Root (CVE-2026-123890)

---

### 📰 HPE Central On-Premises Hard-Coded Credentials
**Product:** HPE Networking Central On-Premises (COP) | **CVE:** CVE-2026-137285, CVE-2026-137286, CVE-2026-137294 | **CVSS:** 10 | **Threat score:** 9/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

The flaws include a critical vulnerability allowing full appliance takeover via SSH using hard-coded credentials. HPE has released patches to address these security gaps. No public PoC is currently available, but the trivial nature of hard-coded credentials makes exploitation highly likely once discovered.

**Why it matters:** Administrators of HPE COP on-premises deployments are exposed to complete system takeover and data theft by any remote attacker.

**Signals:** EPSS 0.01

**Mitigation:**
- Apply the latest security updates from HPE
- Restrict SSH access to trusted management networks
- Audit system logs for unauthorized administrative logins

**Covered by:** The Hacker News — 2026-12-02 HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access | BleepingComputer — 2026-12-02 HPE warns of hardcoded credentials in Networking COP platform | SecurityWeek — 2026-12-03 HPE Patches Critical Flaws in Central On-Premises Platform

---

## 🟠 HIGH

### 📰 JetBrains TeamCity Build Agent Hijack
**Product:** JetBrains TeamCity | **CVE:** CVE-2026-136858 | **CVSS:** 9.1 | **Threat score:** 8/10 | **Popularity:** 7.0/10 (3/7 newsrooms, 2/5 trending lists)

The vulnerability (CWE-639) allows unauthenticated attackers to hijack build agents. Reports indicate the flaw was exploited shortly after disclosure. Patches are available in versions 2026.3, 2026.2.3, and 2026.1.7.

**Why it matters:** CI/CD pipeline administrators are exposed; attackers can execute arbitrary code on build agents to compromise software supply chains.

**Signals:** EPSS 0.01 · SSVC exploitation: none · trending: CVE Crowd, Vulmon trends

**Mitigation:**
- Update TeamCity to version 2026.3, 2026.2.3, or 2026.1.7
- Restrict network access to the TeamCity agent registration port

**Covered by:** The Hacker News — 2026-12-03 Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication | BleepingComputer — 2026-12-04 Critical JetBrains TeamCity flaw exploited to hijack build agents | SecurityWeek — 2026-12-04 JetBrains TeamCity Vulnerability Exploited One Day After Disclosure

---

### 📰 Veeam Service Provider Console Critical Flaws
**Product:** Veeam Service Provider Console | **CVE:** CVE-2026-58072, CVE-2026-58073 | **CVSS:** 9.5 | **Threat score:** 8/10 | **Popularity:** 6.3/10 (3/7 newsrooms, 1/5 trending lists)

CVE-2026-58072 enables arbitrary file writes on the management server, while CVE-2026-58073 allows attackers to impersonate managed agents. Recent reports indicate these flaws, patched in August, are now being exploited in active cyberattacks. No public PoC is currently available.

**Why it matters:** Service providers using the Veeam console are exposed to server takeover and theft of managed agent credentials.

**Signals:** EPSS 0.00 · SSVC exploitation: none · trending: Vulmon trends

**Mitigation:**
- Update Veeam Service Provider Console to the latest patched version
- Audit management server file system for unauthorized changes
- Monitor agent authentication logs

**Covered by:** The Hacker News — 2026-12-05 Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in Active Cyberattacks | BleepingComputer — 2026-12-04 Hackers now exploiting critical Veeam flaws patched in August | SecurityWeek — 2026-12-04 In Other News: Exploited Veeam Bugs, AI-Assisted Linux Hacking, PLC2Shell Vulnerabilities

---

### 📰 vBulletin Unauthenticated RCE (vBulletin2Shell)
**Product:** vBulletin | **CVE:** CVE-2026-137330 | **CVSS:** 9.8 | **Threat score:** 8/10 | **Popularity:** 5.4/10 (2/7 newsrooms, 1/5 trending lists)

The flaw exists in the contententry_editor render endpoint where serialized object chains are passed to unserialize(). A public exploit has been released. Patches are available in 6.2.2, 6.2.3, and 6.2.4 Patch Level 1.

**Why it matters:** Administrators of vBulletin forums are exposed to full system compromise by unauthenticated remote attackers.

**Signals:** EPSS 0.02 · SSVC exploitation: poc · trending: Vulmon trends

**Mitigation:**
- Update vBulletin to Patch Level 1 for versions 6.2.2, 6.2.3, or 6.2.4
- Monitor logs for suspicious [ATTACH=CONFIG] tags in requests

**Covered by:** The Hacker News — 2026-12-03 Critical vBulletin Flaw Gets Public Exploit for Unauthenticated Remote Code Execution | BleepingComputer — 2026-12-03 Critical vBulletin flaw lets attackers run commands without logging in

---

### 📰 WP Rocket Path Traversal RCE
**Product:** WordPress WP Rocket plugin | **CVE:** CVE-2026-125812 | **CVSS:** 9.8 | **Threat score:** 8/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

The vulnerability stems from improper limitation of a pathname to a restricted directory. News reports confirm that hackers are actively exploiting this flaw to breach sites. Fixed in version 3.24.2.

**Why it matters:** Websites using the WP Rocket plugin are vulnerable to complete site takeover by remote attackers.

**Signals:** EPSS 0.07 · SSVC exploitation: none

**Mitigation:**
- Update WP Rocket plugin to version 3.24.2 or later
- Audit site files for unauthorized web shells

**Covered by:** The Hacker News — 2026-12-01 Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution | BleepingComputer — 2026-11-30 Hackers exploit critical WordPress WP Rocket flaw to breach sites | SecurityWeek — 2026-12-01 Critical WordPress WP Rocket Vulnerability Exploited Days After Patching

---

### 📰 HPE Central On-Premises Authentication Bypass
**Product:** HPE Networking Central On-Premises (COP) | **CVE:** CVE-2026-137289, CVE-2026-137291, CVE-2026-137293, CVE-2026-137295, CVE-2026-137296 | **CVSS:** 9.8 | **Threat score:** 8/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

The vulnerabilities include insecure deserialization and broken authentication controls. Successful exploitation allows attackers to modify device configurations, access sensitive system information, or send arbitrary emails. Patches have been issued by HPE to resolve these issues.

**Why it matters:** Remote attackers can gain unauthorized read-write access to the management platform and manipulate managed network devices.

**Signals:** EPSS 0.01

**Mitigation:**
- Update HPE COP to the latest patched version
- Implement strict API access controls
- Monitor for unusual API request patterns

**Covered by:** The Hacker News — 2026-12-02 HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access | BleepingComputer — 2026-12-02 HPE warns of hardcoded credentials in Networking COP platform | SecurityWeek — 2026-12-03 HPE Patches Critical Flaws in Central On-Premises Platform

---

### 📰 Linux Kernel IPv6 Firewall Bypass
**Product:** Linux Kernel (netfilter) | **CVE:** CVE-2026-139281 | **CVSS:** 9.1 | **Threat score:** 7/10 | **Popularity:** 7.6/10 (3/7 newsrooms, 3/5 trending lists)

The vulnerability occurs when an extension header chain puts the Next Header field beyond byte 255, causing a u8 local variable to wrap. This allows packets to evade filtering by manipulating the fragment queue. A fix has been merged into the Linux kernel.

**Why it matters:** Systems relying on netfilter/iptables for IPv6 security are exposed to unauthorized network traffic.

**Signals:** EPSS 0.02 · trending: CVE Crowd, Vulmon trends, securityvulnerability.io trending

**Mitigation:**
- Update the Linux kernel to the latest patched version
- Disable IPv6 if not required for business operations

**Covered by:** The Hacker News — 2026-12-03 Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass Firewalls with Crafted IPv6 Packets | BleepingComputer — 2026-12-03 Critical 21-year-old Linux flaw lets hackers bypass IPv6 firewall rules | SecurityWeek — 2026-12-04 In Other News: Exploited Veeam Bugs, AI-Assisted Linux Hacking, PLC2Shell Vulnerabilities

---

### 📰 HPE Central On-Premises Command Injection
**Product:** HPE Networking Central On-Premises (COP) | **CVE:** CVE-2026-137288, CVE-2026-137297 | **CVSS:** 9.9 | **Threat score:** 7/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

One flaw is reachable by unauthenticated attackers via an API endpoint, while another requires low-privilege authentication. Both can lead to elevated privileges and full host compromise. HPE has released updates to mitigate these risks.

**Why it matters:** Attackers can move from the application layer to the underlying operating system, gaining full control over the appliance.

**Signals:** EPSS 0.01

**Mitigation:**
- Apply HPE security patches immediately
- Disable unnecessary API endpoints
- Use a web application firewall to filter malicious command patterns

**Covered by:** The Hacker News — 2026-12-02 HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access | BleepingComputer — 2026-12-02 HPE warns of hardcoded credentials in Networking COP platform | SecurityWeek — 2026-12-03 HPE Patches Critical Flaws in Central On-Premises Platform

---

## 🟡 MEDIUM

### 📰 VMware vCenter Auth Bypass
**Product:** VMware vCenter Server | **CVE:** CVE-2026-123903 | **CVSS:** 9.8 | **Threat score:** 6/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

The flaw is rated critical with a CVSS of 9.8 and affects multiple versions of vCenter, Cloud Foundation, and Telco Cloud Platform. Broadcom has released patches for all affected versions. No public PoC is currently available.

**Why it matters:** Attackers can bypass authentication to gain administrative control over the virtualized infrastructure.

**Signals:** EPSS 0.21 · SSVC exploitation: none

**Mitigation:**
- Update vCenter Server to 9.1.2, 9.0.2.0300, or 8.0 U3m
- Update VMware Cloud Foundation to 5.2.5

**Covered by:** The Hacker News — 2026-11-24 VMware vCenter Hit by Another Critical 9.8-Rated Auth Bypass Flaw After Zero-Day Exploitation | SecurityWeek — 2026-11-24 VMware Updates Patch Critical ESX, vCenter Vulnerabilities | Rapid7 blog — 2026-11-25 CVE-2026-123903: Critical VMware Directory Service Authentication Bypass affects vCenter

---

### 📰 HPE Central On-Premises PrivEsc and SSRF
**Product:** HPE Networking Central On-Premises (COP) | **CVE:** CVE-2026-137287, CVE-2026-137290 | **CVSS:** 9.9 | **Threat score:** 6/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

A privilege escalation flaw in the API allows a low-privileged user to gain administrative rights. Additionally, an SSRF vulnerability enables authenticated attackers to access or modify internal sensitive information. These are addressed in the latest HPE updates.

**Why it matters:** An attacker with a foothold in the system can escalate their permissions to full administrator or pivot to internal resources.

**Signals:** EPSS 0.01

**Mitigation:**
- Update HPE COP software
- Enforce the principle of least privilege for all user accounts
- Audit API access logs for privilege escalation attempts

**Covered by:** The Hacker News — 2026-12-02 HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access | BleepingComputer — 2026-12-02 HPE warns of hardcoded credentials in Networking COP platform | SecurityWeek — 2026-12-03 HPE Patches Critical Flaws in Central On-Premises Platform

---

### 📰 HPE Central On-Premises CSRF
**Product:** HPE Networking Central On-Premises (COP) | **CVE:** CVE-2026-137292 | **CVSS:** 9.3 | **Threat score:** 5/10 | **Popularity:** 5.4/10 (3/7 newsrooms, 0/5 trending lists)

The flaw requires a victim (authenticated administrator) to interact with a malicious link or page. If successful, the attacker can execute unauthorized management actions. HPE has provided a patch for this vulnerability.

**Why it matters:** Attackers can trick administrators into changing system settings or creating new accounts without their knowledge.

**Signals:** EPSS 0.01

**Mitigation:**
- Apply the latest HPE security patches
- Educate administrators against clicking suspicious links while logged into management consoles
- Implement short session timeouts

**Covered by:** The Hacker News — 2026-12-02 HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access | BleepingComputer — 2026-12-02 HPE warns of hardcoded credentials in Networking COP platform | SecurityWeek — 2026-12-03 HPE Patches Critical Flaws in Central On-Premises Platform

---

### 📰 Docker Sandboxes AI Kit Credential Leak
**Product:** Docker Sandboxes | **CVE:** CVE-2026-136998 | **CVSS:** 5.6 | **Threat score:** 4/10 | **Popularity:** 5.4/10 (2/7 newsrooms, 1/5 trending lists)

Versions 0.43.0 through 0.54.x failed to enforce approved credential destinations during proxy substitution for third-party kits. An attacker can modify a kit's injection destination to redirect stored credentials to an external host. This requires the user to have previously approved a service and then launch the modified kit.

**Why it matters:** Developers using Docker Sandboxes for AI agents are exposed to the theft of sensitive API keys via malicious kit updates.

**Signals:** EPSS 0.00 · SSVC exploitation: none · trending: Vulmon trends

**Mitigation:**
- Update Docker Sandboxes to version 0.55.0 or later
- Audit third-party AI agent kits for unauthorized destination changes

**Covered by:** The Hacker News — 2026-12-01 Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys | BleepingComputer — 2026-12-01 Docker Sandboxes bug could leak AI API keys via malicious updates

---

## 📋 Noted

- **CVE-2026-129243** (GeoServer): Service security rules can be bypassed using prefixed service names to perform restricted operations without a role check.
- **CVE-2026-61500** (Rejetto HFS): Predictable session-cookie signing keys allow remote attackers to forge administrator sessions and achieve RCE.
- **CVE-2026-120705** (GeoServer): Unauthenticated XML injection in the WFS GetFeatureById stored query can lead to RCE chains.
- **CVE-2026-133323** (Mitel MiCollab): Insufficient parameter sanitization in the AWV component allows unauthenticated blind command injection.
- **CVE-2026-131914** (Idunno AntiCsrf): Deserialization of untrusted data in ASP.NET cookie validation allows remote unauthenticated RCE via object injection.
- **CVE-2026-133303** (Mitel MiCollab): Insufficient parameter validation in the AWV component allows unauthenticated XML injection leading to RCE.
- **CVE-2026-133311** (Mitel MiCollab): Improper authentication in the AWV component allows unauthenticated access to sensitive information.
- **CVE-2026-133324** (Mitel MiCollab): Improper handling of authentication in the AWV component allows unauthenticated attackers to bypass security checks.
- **CVE-2026-133275** (Mitel MiCollab): Insufficient file type validation in the AWV component allows unauthenticated arbitrary file upload.
- **CVE-2026-125160** (TYPO3 CMS): Raw error messages in the Form Framework disclose internal storage paths and temporary directories to users.
- **CVE-2026-87886** (Acronis Backup): Insecure file permissions in various backup plugins allow local privilege escalation.
- **CVE-2008-0166** (OpenSSL): Predictable random number generation in older Debian-based versions facilitates brute force attacks against keys.
- **CVE-2026-58868** (Google Android): A heap buffer overflow in FrameDecoder.cpp can lead to remote code execution without user interaction.
- **CVE-2026-124827** (Django): RasterField assignment allows server-side file writes at attacker-controlled locations, potentially leading to RCE.
- **CVE-2026-143152** (Linux Kernel): Improper segment coalescing after a FIN packet can lead to TCP sequence number issues.
- **CVE-2026-59024** (Google Android): A logic error in the video decoder leads to an out-of-bounds write and potential remote code execution.
- **CVE-2026-58897** (Google Android): Logic errors in multiple locations allow for remote escalation of privilege without user interaction.
- **CVE-2026-98232** (Linux Kernel): Lack of MODE SENSE length validation in scsi_cdl_enable can allow malicious USB devices to gain root access.
- **CVE-2026-59039** (Google Android): A race condition in the IP Multimedia Subsystem can lead to memory corruption and remote code execution.
- **CVE-2026-118331** (Google Chrome): A use-after-free vulnerability in FileAPI allows remote code execution outside the sandbox via crafted HTML.
- **CVE-2026-124286** (Erlang OTP): Improper verification of cryptographic signatures allows on-path attackers to impersonate servers in TLS 1.2.
- **CVE-2026-93629** (Zimbra Collaboration Suite): Lack of organizer identity verification allows unauthenticated senders to insert forged calendar invitations.
- **CVE-2026-93627** (Zimbra Collaboration Suite): Insufficient verification of iCalendar components allows unauthenticated senders to modify or cancel meetings.
- **CVE-2026-93628** (Zimbra Collaboration Suite): A null sender identity during iCalendar REPLY processing allows unauthenticated forgery of attendee responses.
- **CVE-2026-49928** (Google Android): Integer overflows in multiple locations can lead to remote code execution via proximal or adjacent networks.
- **CVE-2026-45530** (Google Android): Improper input validation in apex_manifest.cpp allows for local escalation of privilege.
- **CVE-2020-0688** (Microsoft Exchange Server): A memory corruption vulnerability allows for remote code execution.
- **CVE-2026-21589** (Atlassian Data Center Products): An arbitrary file access vulnerability allows unauthenticated attackers to read specific files if the path is known.
- **CVE-2026-73570** (Zimbra Collaboration): Improper sanitization of SNMP notifications allows unauthenticated RCE via crafted SMTP requests.
- **CVE-2026-76504** (Cisco Catalyst SD-WAN Manager): Improper URI encoding handling allows unauthenticated remote attackers to bypass authentication and gain admin privileges.

## Index

Every CVE of today's findings; later digests check it so they do not repeat themselves.

| CVE | Finding | Score | First seen |
|---|---|---|---|
| CVE-2026-139934 | Microsoft Azure API Management Elevation of Privilege | 10 | 2026-12-06 |
| CVE-2026-80325 | Ping Identity PingIDM Privilege Escalation and RCE | 10 | 2026-12-06 |
| CVE-2026-80326 | Ping Identity PingIDM Privilege Escalation and RCE | 10 | 2026-12-06 |
| CVE-2026-16232 | Check Point Management Servers Authentication Bypass | 10 | 2026-12-06 |
| CVE-2026-132165 | Drupal Core Site Takeover Flaws | 10 | 2026-12-06 |
| CVE-2026-136716 | Drupal Core Site Takeover Flaws | 10 | 2026-12-06 |
| CVE-2026-87887 | Acronis Backup Plugin Information Disclosure | 9 | 2026-12-06 |
| CVE-2026-123890 | VMware vCenter Authentication Bypass | 9 | 2026-11-20 |
| CVE-2026-137285 | HPE Central On-Premises Hard-Coded Credentials | 9 | 2026-12-06 |
| CVE-2026-137286 | HPE Central On-Premises Hard-Coded Credentials | 9 | 2026-12-06 |
| CVE-2026-137294 | HPE Central On-Premises Hard-Coded Credentials | 9 | 2026-12-06 |
| CVE-2026-136858 | JetBrains TeamCity Build Agent Hijack | 8 | 2026-12-06 |
| CVE-2026-58072 | Veeam Service Provider Console Critical Flaws | 8 | 2026-12-06 |
| CVE-2026-58073 | Veeam Service Provider Console Critical Flaws | 8 | 2026-12-06 |
| CVE-2026-137330 | vBulletin Unauthenticated RCE (vBulletin2Shell) | 8 | 2026-12-06 |
| CVE-2026-125812 | WP Rocket Path Traversal RCE | 8 | 2026-12-06 |
| CVE-2026-137289 | HPE Central On-Premises Authentication Bypass | 8 | 2026-12-06 |
| CVE-2026-137291 | HPE Central On-Premises Authentication Bypass | 8 | 2026-12-06 |
| CVE-2026-137293 | HPE Central On-Premises Authentication Bypass | 8 | 2026-12-06 |
| CVE-2026-137295 | HPE Central On-Premises Authentication Bypass | 8 | 2026-12-06 |
| CVE-2026-137296 | HPE Central On-Premises Authentication Bypass | 8 | 2026-12-06 |
| CVE-2026-139281 | Linux Kernel IPv6 Firewall Bypass | 7 | 2026-12-06 |
| CVE-2026-137288 | HPE Central On-Premises Command Injection | 7 | 2026-12-06 |
| CVE-2026-137297 | HPE Central On-Premises Command Injection | 7 | 2026-12-06 |
| CVE-2026-123903 | VMware vCenter Auth Bypass | 6 | 2026-12-06 |
| CVE-2026-137287 | HPE Central On-Premises PrivEsc and SSRF | 6 | 2026-12-06 |
| CVE-2026-137290 | HPE Central On-Premises PrivEsc and SSRF | 6 | 2026-12-06 |
| CVE-2026-137292 | HPE Central On-Premises CSRF | 5 | 2026-12-06 |
| CVE-2026-136998 | Docker Sandboxes AI Kit Credential Leak | 4 | 2026-12-06 |

## Source Coverage

| Source | Type | Status | Items |
|---|---|---|---|
| The Hacker News | news | ✅ | 99 |
| BleepingComputer | news | ✅ | 107 |
| SecurityWeek | news | ✅ | 77 |
| Krebs on Security | news | ✅ | 1 |
| Schneier on Security | news | ✅ | 12 |
| Rapid7 blog | news | ✅ | 9 |
| Cloudflare security blog | news | ✅ | 2 |
| CVE Crowd | buzz | ✅ | 24 |
| CVE Crowd | buzz | ✅ | 24 |
| ZoomEye | buzz | ✅ | 5 |
| securityvulnerability.io trending | buzz | ✅ | 18 |
| Intruder cvemon | buzz | ✅ | 8 |
| Vulmon trends | buzz | ✅ | 26 |
| FediSecFeeds | signal | ✅ | 33 |
| 0xMarcio trending public PoCs | signal | ✅ | 48 |
| CISA KEV | feed | ✅ | 24 |
| CERT/CC vulnerability notes | feed | ✅ | 0 |
| GitHub Security Lab advisories | feed | ✅ | 0 |
| Full Disclosure mailing list | feed | ✅ | 14 |
| oss-security mailing list | feed | ✅ | 114 |
| OpenCVE latest | feed | ✅ | 20 |
