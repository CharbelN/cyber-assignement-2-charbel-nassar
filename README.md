# Cybersecurity Assignment 2 - Passive Reconnaissance
## Author: Charbel Nassar
## Date: February 1, 2026

---

<p align="center">
  <img src="https://img.shields.io/badge/Target-megacorpone.com-blue?style=for-the-badge" alt="Target"/>
  <img src="https://img.shields.io/badge/Type-Passive%20Recon-green?style=for-the-badge" alt="Type"/>
  <img src="https://img.shields.io/badge/Risk%20Level-HIGH-red?style=for-the-badge" alt="Risk"/>
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Assignment Objectives](#-assignment-objectives)
- [Project Structure](#-project-structure)
- [Part I: Passive Reconnaissance](#-part-i-passive-reconnaissance)
- [Part II: Manual vs Automated Comparison](#-part-ii-manual-vs-automated-comparison)
- [Key Findings Summary](#-key-findings-summary)
- [Tools Used](#-tools-used)
- [How to Navigate This Repository](#-how-to-navigate-this-repository)
- [References](#-references)

---

## 🎯 Overview

This repository contains a comprehensive **passive reconnaissance** engagement conducted against **megacorpone.com**, a training domain operated by Offensive Security. The assignment demonstrates professional OSINT techniques, documented methodology, and comparative analysis of manual vs. LLM-automated reconnaissance approaches.

> ⚠️ **Disclaimer:** megacorpone.com is a fictitious company and legitimate training domain. All techniques used were passive only—no active scanning or exploitation was performed.

---

## 📚 Assignment Objectives

### Part I: Passive Reconnaissance
- Conduct comprehensive passive recon on megacorpone.com
- Enumerate servers, DNS records, and subdomains
- Perform Google dorking for exposed content
- Discover users on social media platforms
- Find email addresses and naming patterns
- Use tools: DNSDumpster, VirusTotal, HaveIBeenPwned, Shodan.io, DeHashed
- **Deliverable:** 5-page professional report

### Part II: LLM Automation Comparison
- Compare manual reconnaissance with LLM-assisted tools
- Evaluate BBOT, Hexstrike-AI, and ChatGPT integration
- Analyze efficiency, accuracy, and coverage differences
- **Deliverable:** Comparative analysis report

---

## 📁 Project Structure

```
cyber-assignement-2-charbel-nassar/
│
├── README.md                           # This file
│
├── Report/
│   └── Passive-Reconnaissance-Report-MegaCorpOne.md
│       └── 5-page professional report with:
│           - Executive Summary
│           - Scope & Methodology  
│           - DNS & Infrastructure Findings
│           - OSINT Findings
│           - Threat Exposure Analysis
│           - Risk Assessment & Recommendations
│
├── Part1-PassiveRecon/
│   └── recon-summary.md                # Summary of reconnaissance findings
│
├── Part2-Comparison/
│   └── Manual-vs-Automated-Comparison.md
│       └── Comparative analysis with:
│           - Tools Overview
│           - Methodology Comparison
│           - Time & Efficiency Analysis
│           - Advantages/Disadvantages
│           - Recommendations
│
└── Evidence/
    ├── evidence-log.md                 # Methodology & reproducibility documentation
    ├── screenshots/                    # Visual evidence (manual capture)
    └── raw-data/
        ├── dns-records.txt             # Complete DNS zone transfer data
        ├── subdomains.csv              # 22 subdomains in CSV format
        ├── subdomains.json             # Subdomains with risk classifications
        ├── shodan-results.txt          # Port/service enumeration
        ├── ip-analysis.txt             # IP range mapping
        ├── osint-findings.txt          # Company & employee intelligence
        ├── employees.json              # Executive contacts (structured)
        └── vulnerabilities.json        # CVE findings with CVSS scores
```

---

## 🔍 Part I: Passive Reconnaissance

### Target Information

| Attribute | Value |
|-----------|-------|
| **Company** | MegaCorp One |
| **Domain** | megacorpone.com |
| **Industry** | Nanotechnology |
| **Location** | Rachel, NV 89001, USA |
| **Hosting** | OVH (Canada) |

### Critical Findings

| Severity | Finding | Impact |
|----------|---------|--------|
| 🔴 **CRITICAL** | DNS Zone Transfer Allowed | Full DNS infrastructure exposed via ns2 |
| 🔴 **CRITICAL** | Internal Services Enumerable | VPN, SIEM, Intranet, Admin panels discovered |
| 🟠 **HIGH** | GitHub Repository Exposed | Website source code backup public |
| 🟠 **HIGH** | jQuery Vulnerabilities | CVE-2020-11022, CVE-2020-11023 (XSS) |
| 🟡 **MEDIUM** | Executive Emails Exposed | Enables targeted phishing |
| 🟢 **LOW** | Version Disclosure | Apache 2.4.66, OpenSSH 9.2p1 |

### Statistics

| Metric | Count |
|--------|-------|
| Subdomains Discovered | 22 |
| Unique IP Addresses | 19 |
| Email Addresses | 6 |
| Executive Profiles | 3 |
| CVEs Identified | 5+ |
| GitHub Repositories | 2 |

### Subdomains Discovered

```
admin.megacorpone.com     → 167.114.21.64  [CRITICAL - Admin Panel]
intranet.megacorpone.com  → 167.114.21.67  [CRITICAL - Internal Portal]
vpn.megacorpone.com       → 167.114.21.76  [CRITICAL - VPN Gateway]
siem.megacorpone.com      → 167.114.21.71  [CRITICAL - Security Monitoring]
mail.megacorpone.com      → 167.114.21.68  [HIGH - Mail Server]
beta.megacorpone.com      → 167.114.21.65  [HIGH - Development]
test.megacorpone.com      → 167.114.21.75  [HIGH - Test Environment]
... and 15 more
```

### Personnel Identified

| Name | Title | Email |
|------|-------|-------|
| Joe Sheer | CEO | joe@megacorpone.com |
| Mike Carlow | VP of Legal | mcarlow@megacorpone.com |
| Alan Grofield | IT & Security Director | agrofield@megacorpone.com |

---

## ⚖️ Part II: Manual vs Automated Comparison

### Time Efficiency

| Phase | Manual | Automated | Savings |
|-------|--------|-----------|---------|
| DNS Recon | 20 min | 2 min | 90% |
| Service Enum | 30 min | 5 min | 83% |
| OSINT | 45 min | 10 min | 78% |
| Reporting | 60 min | 15 min | 75% |
| **TOTAL** | **~3.5 hrs** | **~47 min** | **78%** |

### Comparison Matrix

| Aspect | Manual | Automated | Winner |
|--------|--------|-----------|--------|
| **Speed** | ★★☆☆☆ | ★★★★★ | Automated |
| **Accuracy** | ★★★★★ | ★★★☆☆ | Manual |
| **Coverage** | ★★★☆☆ | ★★★★★ | Automated |
| **Context** | ★★★★★ | ★★☆☆☆ | Manual |
| **Scalability** | ★☆☆☆☆ | ★★★★★ | Automated |
| **Learning Value** | ★★★★★ | ★★☆☆☆ | Manual |

### Recommendation

> **Hybrid Approach:** Use automated tools (BBOT) for initial baseline scans, then perform manual deep-dives on critical findings. Leverage LLMs for analysis correlation and report generation.

---

## 🛠️ Tools Used

### Reconnaissance Tools

| Tool | Purpose | URL |
|------|---------|-----|
| **DNSDumpster** | DNS enumeration | https://dnsdumpster.com |
| **HackerTarget** | Zone transfer testing | https://hackertarget.com |
| **Shodan.io** | Service enumeration | https://shodan.io |
| **VirusTotal** | Threat intelligence | https://virustotal.com |
| **HaveIBeenPwned** | Breach lookup | https://haveibeenpwned.com |
| **GitHub** | Code repository OSINT | https://github.com |

### Automated Tools (Evaluated)

| Tool | Purpose | URL |
|------|---------|-----|
| **BBOT** | Recursive OSINT scanner | https://github.com/blacklanternsecurity/bbot |
| **Hexstrike-AI** | AI-powered recon | https://github.com/0x4m4/hexstrike-ai |

### Analysis Tools

| Tool | Purpose |
|------|---------|
| **ChatGPT/Claude** | Data correlation & report generation |
| **VS Code** | Documentation & evidence management |

---

## 📖 How to Navigate This Repository

### To Review the Main Deliverables:

1. **Part I Report (5 pages):**
   ```
   Report/Passive-Reconnaissance-Report-MegaCorpOne.md
   ```

2. **Part II Comparison:**
   ```
   Part2-Comparison/Manual-vs-Automated-Comparison.md
   ```

### To Review Evidence:

1. **Methodology & Queries Used:**
   ```
   Evidence/evidence-log.md
   ```

2. **Raw Data Files:**
   ```
   Evidence/raw-data/
   ```

### To Reproduce the Assessment:

1. DNS Zone Transfer Test:
   ```bash
   dig axfr @ns2.megacorpone.com megacorpone.com
   ```

2. Shodan Query:
   ```
   https://www.shodan.io/host/149.56.244.87
   ```

3. BBOT Scan (Linux/WSL):
   ```bash
   bbot -t megacorpone.com -p subdomain-enum -rf passive
   ```

---

## 📊 Risk Assessment Summary

### Overall Risk: 🔴 HIGH

The passive reconnaissance revealed that an attacker could:

1. **Map entire infrastructure** via DNS zone transfer
2. **Identify critical systems** (VPN, SIEM, Admin panels)
3. **Target executives** with discovered email patterns
4. **Exploit known vulnerabilities** (jQuery XSS)
5. **Access source code** via public GitHub repository

### Recommended Remediations

| Priority | Action | Timeline |
|----------|--------|----------|
| **P1** | Disable DNS zone transfers | Immediate |
| **P1** | Remove internal URLs from public site | Immediate |
| **P1** | Make GitHub repository private | Immediate |
| **P2** | Update jQuery to 3.5.0+ | 1-2 weeks |
| **P2** | Implement email obfuscation | 1-2 weeks |
| **P3** | Suppress server version headers | 1 month |

---

## 📚 References

### Documentation
- [PTES - Penetration Testing Execution Standard](http://www.pentest-standard.org/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [MITRE ATT&CK - Reconnaissance](https://attack.mitre.org/tactics/TA0043/)

### Tools Documentation
- [BBOT Documentation](https://www.blacklanternsecurity.com/bbot/)
- [Shodan API](https://developer.shodan.io/)
- [DNSDumpster API](https://dnsdumpster.com/developer/)

### Training Domain
- [Offensive Security - megacorpone.com](https://www.offensive-security.com/)

---

## 📝 License

This project is for educational purposes only. All reconnaissance was conducted against a legitimate training domain (megacorpone.com) designed for penetration testing practice.

---

## ✅ Assignment Checklist

- [x] Project folder structure created
- [x] DNSDumpster recon completed + evidence saved
- [x] VirusTotal analysis completed + evidence saved
- [x] Shodan.io search completed + evidence saved
- [x] HaveIBeenPwned/DeHashed checks completed
- [x] Google dorking completed + evidence saved
- [x] 5-page professional report (Part I) written
- [x] BBOT automated scan documented
- [x] Manual vs Automated comparison (Part II) written
- [x] README documentation complete

---

<p align="center">
  <b>Cybersecurity Assignment 2 - Charbel Nassar - February 2026</b>
</p>
