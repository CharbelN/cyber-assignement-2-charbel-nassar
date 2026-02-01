# Passive Reconnaissance Report
## Target: megacorpone.com

---

| **Document Information** | |
|--------------------------|-------------------------|
| **Report Date** | February 1, 2026 |
| **Analyst** | [Your Name] |
| **Classification** | Confidential |
| **Engagement Type** | Passive Reconnaissance |
| **Target Organization** | MegaCorp One |
| **Target Domain** | megacorpone.com |

---

# Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Scope and Methodology](#2-scope-and-methodology)
3. [DNS and Infrastructure Findings](#3-dns-and-infrastructure-findings)
4. [Open Source Intelligence (OSINT) Findings](#4-open-source-intelligence-osint-findings)
5. [Threat Exposure Analysis](#5-threat-exposure-analysis)
6. [Risk Assessment and Recommendations](#6-risk-assessment-and-recommendations)
7. [Appendices](#7-appendices)

---

# 1. Executive Summary

## Overview

This report presents the findings of a passive reconnaissance engagement conducted against MegaCorp One (megacorpone.com), a nanotechnology company headquartered in Rachel, Nevada. The assessment was performed using only passive techniques—no active scanning, exploitation, or intrusion attempts were made.

## Critical Findings

The reconnaissance revealed **significant security exposures** that would enable an attacker to map the organization's entire attack surface without triggering security alerts:

| Risk Level | Finding | Impact |
|------------|---------|--------|
| **CRITICAL** | DNS Zone Transfer Allowed | Complete DNS infrastructure exposed |
| **CRITICAL** | Internal Services Publicly Enumerable | VPN, SIEM, Intranet, Admin panels discoverable |
| **HIGH** | Source Code Repository Exposed | Website backup on public GitHub |
| **HIGH** | Known Vulnerabilities Detected | jQuery XSS vulnerabilities (CVE-2020-11022/23) |
| **MEDIUM** | Executive Contact Information Exposed | Email addresses and naming patterns revealed |
| **LOW** | Software Version Disclosure | Apache 2.4.66, OpenSSH 9.2p1 versions visible |

## Key Statistics

- **22 subdomains** discovered via zone transfer
- **19 unique IP addresses** mapped
- **6 email addresses** confirmed
- **3 executive profiles** identified
- **5+ CVEs** detected on primary web server
- **2 public code repositories** found

## Overall Risk Assessment

**HIGH RISK** — The organization's passive information footprint provides attackers with a comprehensive blueprint of the infrastructure, personnel, and potential attack vectors. Immediate remediation is recommended.

---

# 2. Scope and Methodology

## 2.1 Engagement Scope

| Parameter | Details |
|-----------|---------|
| **Target Domain** | megacorpone.com |
| **Assessment Type** | Passive Reconnaissance Only |
| **Date Conducted** | February 1, 2026 |
| **Techniques** | OSINT, DNS Enumeration, Public Data Analysis |

### In-Scope Activities
- DNS record enumeration and zone transfer testing
- Public search engine queries (Google dorking)
- Social media and professional network analysis
- Public code repository discovery
- Passive threat intelligence gathering (Shodan, VirusTotal)
- Breach database lookups

### Out-of-Scope Activities
- Active port scanning
- Vulnerability scanning
- Web application testing
- Social engineering
- Any form of exploitation

## 2.2 Tools and Resources

| Tool | Purpose | Data Obtained |
|------|---------|---------------|
| **DNSDumpster / HackerTarget** | DNS enumeration | Zone transfer, 34 DNS records |
| **Shodan.io** | Service enumeration | Open ports, software versions, CVEs |
| **Google Search** | Content discovery | Indexed pages, documents |
| **GitHub** | Code repository search | 2 public repositories |
| **Website Analysis** | OSINT collection | Employee data, contact info |
| **HaveIBeenPwned** | Breach lookup | No breaches found |

## 2.3 Methodology Framework

The assessment followed the **PTES (Penetration Testing Execution Standard)** intelligence gathering phase and **OWASP Testing Guide** passive reconnaissance techniques:

```
┌─────────────────────────────────────────────────────────────┐
│  Phase 1: DNS Reconnaissance                                │
│  └─> Zone transfers, record enumeration, subdomain mapping  │
├─────────────────────────────────────────────────────────────┤
│  Phase 2: Infrastructure Mapping                            │
│  └─> IP ranges, hosting providers, geographic location      │
├─────────────────────────────────────────────────────────────┤
│  Phase 3: Service Enumeration                               │
│  └─> Shodan queries, technology fingerprinting              │
├─────────────────────────────────────────────────────────────┤
│  Phase 4: OSINT Collection                                  │
│  └─> Employees, emails, social media, code repositories     │
├─────────────────────────────────────────────────────────────┤
│  Phase 5: Threat Analysis                                   │
│  └─> Vulnerability correlation, breach data, risk scoring   │
└─────────────────────────────────────────────────────────────┘
```

---

# 3. DNS and Infrastructure Findings

## 3.1 Critical Finding: Zone Transfer Vulnerability

**Severity: CRITICAL**

The DNS server ns2.megacorpone.com (51.222.39.63) permits zone transfers (AXFR) to any requesting host. This misconfiguration exposed the organization's entire DNS infrastructure.

```
Zone Transfer Query:
dig axfr @ns2.megacorpone.com megacorpone.com

Result: SUCCESS - 34 records transferred
```

**Impact:** An attacker can enumerate all subdomains, internal naming conventions, and IP address mappings without any authentication or rate limiting.

## 3.2 DNS Record Summary

### Primary Domain Records

| Record Type | Value | Purpose |
|-------------|-------|---------|
| A | 149.56.244.87 | Main web server |
| MX (10) | fb.mail.gandi.net | Primary mail (external) |
| MX (20) | spool.mail.gandi.net | Secondary mail (external) |
| MX (50) | mail.megacorpone.com | Internal mail server |
| MX (60) | mail2.megacorpone.com | Backup mail server |
| NS | ns1.megacorpone.com | Primary nameserver |
| NS | ns2.megacorpone.com | Secondary nameserver |
| NS | ns3.megacorpone.com | Tertiary nameserver |
| TXT | "Try Harder" | Easter egg |
| TXT | google-site-verification=... | Google verification |
| SOA | ns1.megacorpone.com admin.megacorpone.com | Authority record |

### Subdomain Enumeration (22 Discovered)

| Subdomain | IP Address | Risk Category |
|-----------|------------|---------------|
| admin.megacorpone.com | 167.114.21.64 | **CRITICAL** - Admin Panel |
| intranet.megacorpone.com | 167.114.21.67 | **CRITICAL** - Internal Portal |
| vpn.megacorpone.com | 167.114.21.76 | **CRITICAL** - VPN Gateway |
| vpn2.megacorpone.com | 167.114.21.77 | **CRITICAL** - Secondary VPN |
| vpndev.megacorpone.com | 167.114.21.78 | **CRITICAL** - VPN Dev |
| vpnprod.megacorpone.com | 167.114.21.79 | **CRITICAL** - VPN Prod |
| siem.megacorpone.com | 167.114.21.71 | **CRITICAL** - Security Monitoring |
| router.megacorpone.com | 167.114.21.70 | **CRITICAL** - Network Device |
| mail.megacorpone.com | 167.114.21.68 | **HIGH** - Mail Server |
| mail2.megacorpone.com | 167.114.21.69 | **HIGH** - Mail Server |
| beta.megacorpone.com | 167.114.21.65 | **HIGH** - Development |
| test.megacorpone.com | 167.114.21.75 | **HIGH** - Test Environment |
| fs1.megacorpone.com | 167.114.21.66 | **HIGH** - File Server |
| snmp.megacorpone.com | 167.114.21.72 | **HIGH** - SNMP Monitoring |
| syslog.megacorpone.com | 167.114.21.73 | **HIGH** - Log Server |
| support.megacorpone.com | 167.114.21.74 | **MEDIUM** - Support Portal |
| ns1.megacorpone.com | 51.79.37.18 | **MEDIUM** - DNS Server |
| ns2.megacorpone.com | 51.222.39.63 | **CRITICAL** - DNS (AXFR) |
| ns3.megacorpone.com | 66.70.207.180 | **MEDIUM** - DNS Server |
| www.megacorpone.com | 149.56.244.87 | **LOW** - Public Website |
| www2.megacorpone.com | 149.56.244.87 | **LOW** - Secondary Site |
| ai.megacorpone.com | 149.56.244.87 | **LOW** - AI Services |

## 3.3 Infrastructure Analysis

### Hosting Provider

| Attribute | Value |
|-----------|-------|
| Provider | OVH Hosting, Inc. |
| ISP | OVH SAS |
| ASN | AS16276 |
| Primary Location | Canada (Vaudreuil-Dorion, Montréal) |

### IP Address Ranges

```
Web Infrastructure:     149.56.244.87 (1 IP)
DNS Infrastructure:     51.79.37.18, 51.222.39.63, 66.70.207.180 (3 IPs)
Internal Services:      167.114.21.64 - 167.114.21.79 (16 IP block)
External Mail:          Gandi.net (third-party)
```

**Observation:** The entire infrastructure is hosted with a single provider (OVH), creating a single point of failure and potential blast radius in case of provider compromise.

---

# 4. Open Source Intelligence (OSINT) Findings

## 4.1 Organizational Information

| Attribute | Value |
|-----------|-------|
| **Company Name** | MegaCorp One |
| **Industry** | Nanotechnology |
| **Tagline** | "Society. Redefined." |
| **Address** | 2 Old Mill St, Rachel, NV 89001, USA |
| **Phone** | (903) 883-MEGA |
| **Website** | http://www.megacorpone.com |

**Business Description:** MegaCorp One specializes in advanced nanotechnology including nanomedicines, cell regeneration, and military applications (smart weapons).

## 4.2 Personnel Discovery

### Executive Team

| Name | Title | Email | Risk |
|------|-------|-------|------|
| **Joe Sheer** | CEO | joe@megacorpone.com | Social media presence (@joe_sheer) |
| **Mike Carlow** | VP of Legal | mcarlow@megacorpone.com | Email pattern exposure |
| **Alan Grofield** | IT and Security Director | agrofield@megacorpone.com | High-value target |

### Email Patterns Discovered

Two email naming conventions identified:
1. `firstname@megacorpone.com` (e.g., joe@)
2. `firstinitial+lastname@megacorpone.com` (e.g., mcarlow@, agrofield@)

### Department Contacts

| Department | Email |
|------------|-------|
| Human Resources | hr@megacorpone.com |
| Sales | sales@megacorpone.com |
| Shipping | shipping@megacorpone.com |

**Impact:** These patterns enable email enumeration attacks and targeted phishing campaigns against executives.

## 4.3 Technology Stack (from Job Postings)

| Position | Technology Revealed |
|----------|---------------------|
| Citrix Administrator | Citrix environment, endpoint security |
| Firewall Administrator | Firepass firewall, networking |

**Intelligence Value:** Job postings reveal internal technology choices, enabling targeted exploit research.

## 4.4 Social Media Presence

| Platform | URL | Status |
|----------|-----|--------|
| GitHub | github.com/megacorpone | Active, 152 followers |
| Twitter/X | twitter.com/joe_sheer | CEO account |
| LinkedIn | linkedin.com/company/18268898 | Company page |
| Facebook | facebook.com/MegaCorp-One-393570024393695 | Company page |

## 4.5 Code Repository Exposure

**Severity: HIGH**

Two public repositories discovered on GitHub:

| Repository | Description | Risk |
|------------|-------------|------|
| `megacorpone.com` | "dev backup for main site" (40 stars, 51 forks) | **HIGH** - Source code exposure |
| `git-test` | "Exploring git as replacement for SVN" | **MEDIUM** - Legacy system info |

**Impact:** The website backup repository may contain:
- Configuration files with credentials
- Internal comments and developer notes
- Historical vulnerabilities
- API keys or tokens

## 4.6 Internal URLs Leaked on Public Website

The following internal service URLs were discovered in the public website's navigation:

```
http://admin.megacorpone.com/admin/index.html
http://intranet.megacorpone.com/pear/
http://mail.megacorpone.com/menu/
http://mail2.megacorpone.com/smtp/relay/
http://siem.megacorpone.com/home/
http://support.megacorpone.com/ticket/requests/index.html
http://syslog.megacorpone.com/logs/sys/view.php
http://test.megacorpone.com/demo/index.php
http://vpn.megacorpone.com/diffie-hellman/
http://beta.megacorpone.com/util/files/news.html
```

**Impact:** These URLs reveal internal application paths, technologies (PEAR, PHP), and potential entry points for authenticated testing.

---

# 5. Threat Exposure Analysis

## 5.1 Service Enumeration (Shodan.io)

### Primary Web Server (149.56.244.87)

| Port | Service | Version |
|------|---------|---------|
| 22/TCP | SSH | OpenSSH 9.2p1 Debian 2+deb12u7 |
| 80/TCP | HTTP | Apache httpd 2.4.66 |
| 443/TCP | HTTPS | Apache httpd 2.4.66 |

### Web Technologies Detected

| Category | Technology |
|----------|------------|
| Web Server | Apache HTTP Server 2.4.66 |
| Operating System | Debian Linux |
| JavaScript Libraries | jQuery 1.11.0, prettyPhoto |
| UI Framework | Bootstrap |
| CDN | Google Hosted Libraries |

### SSL Certificate Information

| Attribute | Value |
|-----------|-------|
| Issuer | Let's Encrypt (E7) |
| Subject | CN=www.megacorpone.com |
| Valid From | December 30, 2025 |
| Valid Until | March 30, 2026 |
| SAN | www.megacorpone.com, ai.megacorpone.com |

### DNS Server (51.79.37.18)

| Port | Service | Version |
|------|---------|---------|
| 22/TCP | SSH | OpenSSH 9.2p1 Debian 2+deb12u3 |
| 53/TCP | DNS | BIND 9.18.24-1-Debian |
| 53/UDP | DNS | BIND 9.18.24-1-Debian |

## 5.2 Vulnerability Analysis

The following CVEs were identified based on detected software versions:

| CVE ID | CVSS | Severity | Affected Component | Description |
|--------|------|----------|-------------------|-------------|
| CVE-2020-11023 | 6.9 | **HIGH** | jQuery 1.11.0 | XSS via `<option>` elements |
| CVE-2020-11022 | 6.9 | **HIGH** | jQuery 1.11.0 | XSS via DOM manipulation |
| CVE-2019-11358 | 6.1 | **MEDIUM** | jQuery 1.11.0 | Object.prototype pollution |
| CVE-2015-9251 | 6.1 | **MEDIUM** | jQuery 1.11.0 | XSS in cross-domain Ajax |
| CVE-2013-4365 | 7.5 | **HIGH** | mod_fcgid | Heap buffer overflow |

**Total: 5 vulnerabilities identified** (3 High, 2 Medium)

## 5.3 Breach Database Results

| Source | Query | Result |
|--------|-------|--------|
| HaveIBeenPwned | megacorpone.com | No breaches found |
| HaveIBeenPwned | joe@megacorpone.com | No breaches found |
| DeHashed | megacorpone.com | Requires authentication |

**Note:** megacorpone.com is a training domain; no real breach data exists.

---

# 6. Risk Assessment and Recommendations

## 6.1 Risk Summary Matrix

| # | Finding | Severity | Likelihood | Impact | Risk Score |
|---|---------|----------|------------|--------|------------|
| 1 | DNS Zone Transfer Allowed | CRITICAL | Confirmed | High | **10/10** |
| 2 | Internal Services Enumerable | CRITICAL | Confirmed | High | **10/10** |
| 3 | VPN Infrastructure Exposed | CRITICAL | Confirmed | High | **9/10** |
| 4 | Public GitHub Repository | HIGH | Confirmed | Medium | **8/10** |
| 5 | jQuery XSS Vulnerabilities | HIGH | Confirmed | Medium | **7/10** |
| 6 | Executive Emails Exposed | MEDIUM | Confirmed | Medium | **6/10** |
| 7 | Job Posting Tech Disclosure | MEDIUM | Confirmed | Low | **5/10** |
| 8 | Software Version Disclosure | LOW | Confirmed | Low | **3/10** |

## 6.2 Recommendations

### Immediate Actions (0-7 Days)

| Priority | Recommendation | Addresses |
|----------|----------------|-----------|
| **P1** | Disable DNS zone transfers on all nameservers | Finding #1 |
| **P1** | Remove internal URLs from public website | Finding #2 |
| **P1** | Make GitHub repository private | Finding #4 |

**DNS Zone Transfer Fix:**
```bash
# In BIND named.conf, add to zone configuration:
zone "megacorpone.com" {
    type master;
    allow-transfer { none; };  # or specify trusted IPs only
};
```

### Short-Term Actions (1-4 Weeks)

| Priority | Recommendation | Addresses |
|----------|----------------|-----------|
| **P2** | Update jQuery to version 3.5.0+ | Finding #5 |
| **P2** | Implement email address obfuscation | Finding #6 |
| **P2** | Review and sanitize job postings | Finding #7 |
| **P2** | Audit GitHub commit history for secrets | Finding #4 |

### Long-Term Actions (1-3 Months)

| Priority | Recommendation | Addresses |
|----------|----------------|-----------|
| **P3** | Configure web server to suppress version headers | Finding #8 |
| **P3** | Implement DNS monitoring for unauthorized queries | Finding #1 |
| **P3** | Conduct security awareness training for executives | Finding #6 |
| **P3** | Diversify hosting infrastructure across providers | Infrastructure |

## 6.3 Attack Surface Reduction

```
Current State:                      Recommended State:
─────────────────────────────────   ─────────────────────────────────
✗ 22 public subdomains              ✓ Minimize to essential services
✗ Zone transfer enabled             ✓ Zone transfer disabled
✗ Internal URLs on public site      ✓ Internal URLs removed
✗ GitHub repo public                ✓ GitHub repo private
✗ Version headers exposed           ✓ Version headers suppressed
✗ Email patterns discoverable       ✓ Emails obfuscated
```

---

# 7. Appendices

## Appendix A: Evidence Files

| File | Location | Description |
|------|----------|-------------|
| dns-records.txt | Evidence/raw-data/ | Complete DNS zone data |
| subdomains.csv | Evidence/raw-data/ | Subdomain inventory |
| subdomains.json | Evidence/raw-data/ | Subdomains with risk ratings |
| shodan-results.txt | Evidence/raw-data/ | Shodan enumeration data |
| ip-analysis.txt | Evidence/raw-data/ | IP address mapping |
| osint-findings.txt | Evidence/raw-data/ | OSINT intelligence |
| employees.json | Evidence/raw-data/ | Personnel data |
| vulnerabilities.json | Evidence/raw-data/ | CVE findings |
| evidence-log.md | Evidence/ | Methodology documentation |

## Appendix B: Tools Reference

| Tool | URL | License |
|------|-----|---------|
| DNSDumpster | https://dnsdumpster.com | Free |
| HackerTarget | https://hackertarget.com | Free/Paid |
| Shodan | https://shodan.io | Free/Paid |
| VirusTotal | https://virustotal.com | Free/Paid |
| HaveIBeenPwned | https://haveibeenpwned.com | Free |
| DeHashed | https://dehashed.com | Paid |

## Appendix C: MITRE ATT&CK Mapping

| Technique ID | Technique Name | Relevance |
|--------------|----------------|-----------|
| T1590 | Gather Victim Network Information | DNS enumeration |
| T1591 | Gather Victim Org Information | OSINT collection |
| T1593 | Search Open Websites/Domains | Google dorking |
| T1594 | Search Victim-Owned Websites | Website analysis |
| T1596 | Search Open Technical Databases | Shodan, VirusTotal |
| T1589 | Gather Victim Identity Information | Employee discovery |

## Appendix D: Glossary

| Term | Definition |
|------|------------|
| **AXFR** | DNS zone transfer protocol |
| **OSINT** | Open Source Intelligence |
| **CVE** | Common Vulnerabilities and Exposures |
| **CVSS** | Common Vulnerability Scoring System |
| **ASN** | Autonomous System Number |
| **MX** | Mail Exchanger DNS record |
| **NS** | Name Server DNS record |
| **SIEM** | Security Information and Event Management |

---

# Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | February 1, 2026 | [Your Name] | Initial release |

---

**DISCLAIMER:** This assessment was conducted using passive reconnaissance techniques only. All information was gathered from publicly available sources. megacorpone.com is a training domain operated by Offensive Security for educational purposes.

---

*End of Report*
