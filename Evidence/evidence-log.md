# Evidence Collection Log
## Target: megacorpone.com
## Date: February 1, 2026
## Analyst: [Your Name]

---

# Methodology & Reproducibility Documentation

This document records all queries, tools, and timestamps used during the passive reconnaissance engagement to ensure findings are reproducible and evidence is properly documented.

---

## 1. DNS Enumeration

### Tool: HackerTarget API (DNSDumpster backend)
**Timestamp:** February 1, 2026 ~14:49 UTC

#### Queries Executed:

```bash
# DNS Lookup
curl "https://api.hackertarget.com/dnslookup/?q=megacorpone.com"

# Host/Subdomain Search
curl "https://api.hackertarget.com/hostsearch/?q=megacorpone.com"

# Zone Transfer Test
curl "https://api.hackertarget.com/zonetransfer/?q=megacorpone.com"
```

#### Key Finding:
- Zone transfer (AXFR) succeeded on ns2.megacorpone.com (51.222.39.63)
- 34 DNS records retrieved
- All 22 subdomains enumerated

#### Evidence File: 
- `Evidence/raw-data/dns-records.txt`
- `Evidence/raw-data/subdomains.csv`

---

## 2. Shodan.io Reconnaissance

### Tool: Shodan.io (Web Interface)
**Timestamp:** February 1, 2026

#### Queries Executed:

```
# Domain search
https://www.shodan.io/domain/megacorpone.com

# IP-specific searches
https://www.shodan.io/host/149.56.244.87
https://www.shodan.io/host/51.79.37.18
https://www.shodan.io/host/167.114.21.64
```

#### Key Findings:
- Main web server (149.56.244.87): Ports 22, 80, 443 open
- Apache 2.4.66 (Debian), OpenSSH 9.2p1
- jQuery 1.11.0 vulnerabilities detected
- Let's Encrypt SSL certificate valid until Mar 30, 2026
- All infrastructure hosted on OVH (AS16276)

#### Evidence File:
- `Evidence/raw-data/shodan-results.txt`
- `Evidence/raw-data/ip-analysis.txt`

---

## 3. Website OSINT Analysis

### Tool: Direct Website Analysis
**Timestamp:** February 1, 2026

#### URLs Analyzed:

```
https://www.megacorpone.com/
https://www.megacorpone.com/contact.html
https://www.megacorpone.com/jobs.html
```

#### Data Extracted:
- Executive team names and email addresses
- Department contact emails
- Physical address and phone number
- Job postings revealing technology stack
- Internal service URLs exposed in navigation
- Social media profile links

#### Evidence File:
- `Evidence/raw-data/osint-findings.txt`

---

## 4. Social Media & GitHub Enumeration

### Tool: GitHub, Twitter/X, LinkedIn, Facebook
**Timestamp:** February 1, 2026

#### Profiles Discovered:

| Platform | URL | Status |
|----------|-----|--------|
| GitHub | https://github.com/megacorpone | Active, 2 public repos |
| Twitter | https://twitter.com/joe_sheer | CEO account found |
| LinkedIn | https://www.linkedin.com/company/18268898/ | Company page |
| Facebook | https://www.facebook.com/MegaCorp-One-393570024393695/ | Company page |

#### GitHub Repositories:
1. `megacorpone/megacorpone.com` - "dev backup for main site" (40 stars, 51 forks)
2. `megacorpone/git-test` - "Exploring git as a replacement for our old SVN repositories"

#### Evidence File:
- `Evidence/raw-data/osint-findings.txt`

---

## 5. Breach Data Lookup

### Tools: HaveIBeenPwned, DeHashed
**Timestamp:** February 1, 2026

#### Queries Executed:

```
# Domain search
megacorpone.com

# Email searches
joe@megacorpone.com
mcarlow@megacorpone.com
agrofield@megacorpone.com
```

#### Results:
- HaveIBeenPwned: No breaches found for domain (expected - training domain)
- DeHashed: Requires authentication for detailed results

#### Note:
megacorpone.com is a fictitious training domain by Offensive Security, 
so no real breach data exists.

---

## 6. Google Dorking

### Tool: Google Search Engine
**Timestamp:** February 1, 2026

#### Dorks Executed:

| Dork Query | Purpose | Results |
|------------|---------|---------|
| `site:megacorpone.com` | Index enumeration | Multiple pages indexed |
| `site:megacorpone.com filetype:pdf` | Document discovery | Limited results |
| `"@megacorpone.com"` | Email discovery | Contacts found |
| `site:linkedin.com "megacorpone"` | Employee discovery | Company profile |
| `site:github.com "megacorpone"` | Code repositories | 2 repos found |

#### Note:
As a training domain, Google indexing is limited compared to real targets.

---

# Evidence Inventory

| File | Description | Size |
|------|-------------|------|
| `dns-records.txt` | Complete DNS zone data | Full |
| `subdomains.csv` | 22 subdomains with IPs | Full |
| `shodan-results.txt` | Port/service enumeration | Full |
| `ip-analysis.txt` | IP range mapping | Full |
| `osint-findings.txt` | Company/employee intel | Full |
| `evidence-log.md` | This methodology document | Full |

---

# Screenshots Required (Manual Task)

The following screenshots should be captured manually and saved to `Evidence/screenshots/`:

- [ ] `01-dnsdumpster-results.png` - DNSDumpster domain map
- [ ] `02-shodan-domain.png` - Shodan domain overview
- [ ] `03-shodan-149.56.244.87.png` - Main server details
- [ ] `04-shodan-vulnerabilities.png` - CVE listing
- [ ] `05-website-contact.png` - Contact page with emails
- [ ] `06-website-jobs.png` - Job postings page
- [ ] `07-github-profile.png` - GitHub organization
- [ ] `08-github-repos.png` - Repository listing
- [ ] `09-ssl-certificate.png` - SSL certificate details
- [ ] `10-google-dork-site.png` - Google site: search results

---

# Verification Checksums

To verify data integrity, generate checksums:

```powershell
# Run in Evidence/raw-data/ folder
Get-FileHash -Algorithm SHA256 *.txt, *.csv | Format-Table -AutoSize
```

---

# Legal Disclaimer

All reconnaissance activities were conducted passively against megacorpone.com,
a training domain owned by Offensive Security specifically designed for 
penetration testing practice. No active scanning, exploitation, or unauthorized
access was attempted.

**Techniques Used:** DNS queries, public web searches, OSINT analysis
**Techniques NOT Used:** Port scanning, vulnerability scanning, exploitation
